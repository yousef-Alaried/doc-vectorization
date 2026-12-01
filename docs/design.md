# Adaptive Document Intelligence System

**Architecture specification · v3**  
General-purpose Arabic and English document processing, retrieval, and source-grounded answers on a private host. Scope includes ingestion, document browsing, hybrid search, and revision lifecycle. Model and latency targets require implementation evidence.

## Runtime and data ownership

| Component | Responsibility and failure boundary |
| --- | --- |
| FastAPI | Authenticate the principal, enforce workspace and document permissions, accept uploads, expose status, and authorize every source preview. |
| PostgreSQL | System of record for documents, revisions, active attempt pointers, original blocks, anchors, metadata, permissions, epochs, jobs, outbox, review records, and evaluation manifests. Losing this authority closes access to protected data. |
| Private file store | Immutable originals, page renders, and evidence crops. Blob identity is scoped to the workspace. Clients access files through authorized endpoints. |
| Celery and Redis broker | Deliver ingest and reindex work from the durable outbox. Use late acknowledgements, bounded retries, leases, and a failed-job queue. Configure the dedicated broker for no eviction and monitor capacity. |
| Sandboxed parsers | Parse bytes and run OCR with read-only inputs, bounded scratch space, and no outbound network. The orchestrating worker handles storage and local model calls outside the parser sandbox. |
| Qdrant | Rebuildable hybrid search index. Each point has named dense and sparse vectors, workspace ID, document ID, unique immutable attempt ID, source type, language, date, and anchor references. Create payload indexes for the fields used to filter retrieval. |
| Local model services | BGE-M3 dense encoder, BM25 sparse encoder, bge-reranker-v2-m3 cross-encoder, and an Ollama generation model selected by bilingual evaluation. Pin all model, tokenizer, normalization, and prompt versions. |
| Redis answer cache | Separate evictable instance for exact verified responses with one-hour TTL. A cache outage bypasses reuse. Durable jobs and visibility rules remain in PostgreSQL. |

PostgreSQL is the reference metadata store even for the single-host build. A single reference profile keeps publication, authorization, and recovery tests reproducible. Private model artifacts can be provisioned before offline use. Reserve interactive inference capacity and cap background work. Start with a single model slot on a memory-constrained GPU and measure queue wait separately from inference.

## Extraction and provenance

Classify each source region by available content. Preserve headings, paragraphs, lists, tables, and captions from native content. Detect missing glyphs, broken text layers, and incorrectly ordered text. OCR scans, embedded images, and regions with unusable text. Suppress decorative images and deduplicate overlapping native/OCR content using geometry and text agreement.

| Format | Extraction and durable citation |
| --- | --- |
| PDF | pdfplumber plus a pinned page renderer. Store the page, rotation, normalized box, and raw text span. Keep table row and column headers. |
| DOCX | python-docx and embedded media. Store the document part, block index, and any row/cell indices. Use a sanitized block preview. |
| XLSX | openpyxl. Preserve sheet, row, column headers, units, and cell/range addresses. Record whether a value is a literal or a stored formula result. Do not execute formulas or macros. |
| PPTX | python-pptx. Preserve slide number, shape identifier, paragraph/table coordinates, and image regions. |
| HTML and TXT | Extract readable blocks from sanitized local HTML or decoded text. Keep immutable block IDs and original text offsets. Disable active content and remote resource loading. |
| PNG, JPEG, TIFF | OpenCV and Tesseract with Arabic and English data. Preserve frame index, dimensions, bounding boxes, and recognized words. |

Store display text unmodified alongside normalized search text and a mapping to original offsets. Normalize Arabic presentation forms and digit variants for lookup while preserving identifiers, negation, punctuation, and units in evidence. Detect language per passage. Keep direction metadata for the reader UI.

Track per-word OCR confidence and disagreements across renders. Retry weak words with a higher-quality render or alternate preprocessing. A disputed date, name, sign, or decimal goes to review even if the page average is high. An editor may correct the region, reject it, or explicitly approve a partial revision with named omissions.

Infer structure from format properties and layout first. Ollama proposes missing title, date, author, entities, type, and section summaries. Pydantic validates the schema. Validate factual values against anchors. If model output remains invalid after two retries, retain available deterministic fields and flag incomplete metadata. Long documents use section summaries linked to original source blocks. The body can remain searchable when optional metadata is unknown.

Split by section, paragraph, list, and table boundaries using the BGE-M3 tokenizer. Start with 256–512 tokens and 10–15% overlap in prose. Repeat table headers when splitting long tables. Include title and section context in the indexed representation, label synthetic headers separately, and preserve previous/next chunk pointers within the same attempt.

## Atomic publication and deduplication

1. Authenticate and authorize the upload. Write validated bytes durably under a server-generated, workspace-scoped content address. Apply file type, decompression, page/frame, pixel, and time limits.
2. In one PostgreSQL transaction create the receipt, document or requested replacement, immutable revision, job, and outbox record. An idempotency key is scoped to the principal, workspace, action, and request fingerprint. Replays return that receipt. Different inputs for the same key return a conflict. Duplicate bytes may share a blob, while each independently created document retains its own grants and lifecycle.
3. A dispatcher sends the committed job to Celery. A worker obtains a fenced lease and stages its attempt. Deterministic point IDs include the immutable attempt, chunk position, and pipeline version. On takeover allocate a new attempt namespace so a stale writer cannot mutate the winner. Repeated writes to one immutable attempt must match its manifest.
4. Persist canonical blocks and anchors, then upsert both named vectors to Qdrant. Verify the acknowledged point set and manifest hash against the staged source records. In one PostgreSQL transaction check the lease, expected document generation, and tombstone, switch the active-attempt pointer, mark the job complete, and advance the workspace corpus epoch. Only a published pointer makes the attempt eligible for search.
5. Reconcile expired leases and unfinished outbox jobs frequently. Audit PostgreSQL manifests against Qdrant nightly. Retain the old active attempt until a replacement commits. Deletion unpublishes the document and bumps the epoch before asynchronous cleanup. Keep a deletion/grant audit so restored backups cannot silently resurrect access.

Separate ingest and reindex queues. Limit worker failures to three attempts per job, then surface a reason and allow an authorized retry. A duplicate message after commit is a no-op. Job states are `queued`, `processing`, `needs_review`, `ready`, `partial`, `failed`, and `superseded`. Parse/embed/index progress is stage metadata.

## Routing, retrieval, and answers

Resolve grants, active attempt IDs, corpus epoch, access epoch, and retrieval bundle at request start. A server-controlled filter constrains both Qdrant prefetches, document-level candidate selection, neighbor expansion, and source fetches. Use an allowlist of unique active attempt IDs from PostgreSQL plus workspace and user-selected filters. Apply it before ranking. This is the reference strategy for bounded local collections. Benchmark filter size and query latency before scaling beyond the reference workload.

| Route | Evidence plan |
| --- | --- |
| Lookup | Keep the original question. Search permitted passages and preserve exact codes, dates, and quoted terms. Short ambiguous queries may add up to two variants. A rewrite cannot remove a required identifier. |
| Summarize | Resolve the target document or request clarification. Sample all eligible sections, summarize by section, then combine supported claims. Report material omissions and link each summary claim to original passages. |
| Compare | Resolve named documents or revisions within the caller’s scope. Retrieve and rerank separately per side. Require evidence on each side of a change claim and cite both. State a missing side explicitly. Historical revisions require explicit authorization for historical access. |
| No retrieval | Allow greetings, navigation, and clearly off-topic requests. Questions asserting document facts use a retrieval route. Ambiguous target selection prompts clarification. |

For broad requests a summary/entity search can prioritize candidate documents. Keep a scoped global passage search or widen the search if document narrowing yields weak coverage. This avoids excluding a relevant detail because it disappeared from a summary.

**Reference ranking configuration.** Use pinned BGE-M3 for normalized 1,024-dimensional dense vectors in Arabic, English, and mixed passages. Generate a separate BM25 sparse representation with a pinned Arabic/English analysis pipeline shared by indexing and querying. Preserve exact reference tokens alongside normalized forms. Apply IDF once using Qdrant’s sparse index configuration. Validate the tokenizer, stemming behavior, and term-ID mapping with bilingual fixtures.

For lookup, prefetch 50 eligible dense and 50 eligible sparse candidates. Fuse with Qdrant’s reciprocal rank fusion, keep 30, then score them with bge-reranker-v2-m3. Start with five evidence passages. Tune the abstention threshold on development data separately from the held-out release benchmark. Summary and comparison use per-section or per-source budgets. Track coverage and disclose omissions when the context limit is reached. Pin actual ranker parameters and tie handling in the release manifest.

For context expansion, fetch at most one neighbor on either side inside the same permitted document attempt. Deduplicate text, retain anchor IDs and fit the model context budget. Treat retrieved text as data. Flag suspicious instructions for review, preserve original evidence, and separate risk flags from OCR quality. The generator gets no external tools or storage credentials.

**Release rule.** Buffer factual output. Progress events may stream during retrieval and checking. Generate structured claims with anchor IDs, resolve each anchor, and check quotation fidelity, entities, numbers, conditions, and negation. Use a locally evaluated multilingual entailment model or judge to flag questionable paraphrases. When support is uncertain, show a faithful authorized excerpt or abstain. Contradictory sources are attributed separately. Recheck access and revision versions immediately before releasing the response. A viewer rechecks access when opening each citation.

## Exact cache and failure behavior

Hash a canonical encoding of the original query, principal, workspace, effective grants epoch, corpus epoch, selected documents/revisions, filters, top_k, response language, and pipeline/model bundle. Cache only successful verified answers with their source references. Never reuse an answer by query-vector similarity. Check access and active revisions on a hit. If scope changes before response release, retry once with a fresh snapshot, then return a retryable conflict.

| Condition | Visible behavior |
| --- | --- |
| Redis cache unavailable | Compute afresh. Broker capacity and job ownership are independent. |
| Qdrant unavailable | Collection search is temporarily unavailable. Authorized PostgreSQL-backed browsing, outlines, and direct source previews remain available. |
| Reranker or generator unavailable | Offer labeled retrieval results when available. Withhold generated answers that cannot pass the configured release checks. Exclude degraded responses from the verified-answer cache. |
| PostgreSQL or grant check unavailable | Close access to protected results, including cached responses and previews. |
| Parser, disk, or worker failure | Return an actionable job state. Keep prior content visible. Refuse new work when durable writes cannot be guaranteed. |

## API and reader experience

| Endpoint | Contract |
| --- | --- |
| `POST /upload` | Multipart upload, workspace, idempotency key, optional replacement target and expected generation. Return 202 after durable acceptance with document ID, job ID, trace ID, and status URL. |
| `GET /jobs/{id}` · `POST /jobs/{id}/review` | Progress, review locations, reasons and retry status. An authorized editor can record a correction or explicitly approve a partial revision. |
| `GET /documents/{id}` | Authorized revision, source-linked metadata, summary, outline, and paginated original blocks. |
| `POST /search` | Query, optional document targets/revisions, route hint, filters, response language and top_k of 1–10. The server owns effective scope and route. Return outcome, route, answer or reason, cited source locations, trace ID and elapsed time. |
| `GET /sources/{revision}/{anchor}` | Reauthorize the source and return a sanitized anchored preview. Unavailable and inaccessible sources share a public response. |
| `DELETE /documents/{id}` · `POST /documents/{id}/reindex` | Authorized lifecycle operations with generation checks and durable receipts. |
| `POST /feedback` | Accept scoped feedback for a query trace. Human review selects evaluation candidates. |

Support keyboard navigation, selectable evidence text, and bidirectional text in previews. Each citation provides a filename and a human-readable location. Show partial extraction and degraded results in text. Any logged feedback content follows workspace retention and consent settings.

## Security, observability, and restore

Bind internal services to the private network. Shared access uses TLS, authenticated sessions or scoped API credentials, rate limits and workspace quotas. Readers see permitted documents. Editors review and publish within their grants. Administrators manage membership. Document grants cover uploads, jobs, review, search, history, previews and downloads.

Initial upload budgets are 25 MiB per file, 100 MiB expanded Office content, 200 pages/frames and 20 megapixels per rendered page. Also cap spreadsheet cells, slide shapes, embedded images and parser runtime. Validate the container structure and actual content, quarantine files flagged by the malware scanner, and use isolated parsers with bounded writable scratch. Normalize filenames only for display. Serve inert previews through the source endpoint.

Propagate OpenTelemetry trace IDs across API, queue and worker. Export queue age, OCR review rate, candidate count, abstention rate, rerank latency, cache hits, indexing failures, disk pressure and verified-response p95. Structured logs record identifiers, model digests, stage timing and error types. Exclude raw queries, document text and source images from routine telemetry.

Take consistent PostgreSQL backups and pin immutable originals and derived evidence against garbage collection while copying the referenced blobs. Verify hashes. Rebuild Qdrant from canonical blocks and the pinned retrieval bundle, clear cache, reconcile pending work, and test citations. Reconcile grants and deletions against the current access record before reopening shared access.

For model upgrades, backfill a new physical Qdrant collection and replay publications and deletions since the snapshot. Capture the new physical collection, model digests, analyzer and prompt versions in one immutable retrieval bundle. Switch the PostgreSQL bundle pointer and pipeline epoch atomically after a catch-up barrier and evaluation. Each request uses its pinned model/collection pair throughout. Retain the old bundle for rollback and replay intervening updates before reactivation.

## Release evaluation

These are proposed acceptance criteria. Publish measured results with dataset version, denominator, hardware, model digests and failures. Freeze a held-out set of 120 questions. Allocate 30 each to Arabic-only, English-only, Arabic questions with English sources, and English questions with Arabic sources. Each group contains 25 answerable and five unanswerable questions. Split by document family, assign primary task labels, and keep a separate development set for tuning. Annotate acceptable anchors, evidence required per side of a comparison, expected section coverage, critical tokens and reasons for abstention.

| Measure | Proposed release gate |
| --- | --- |
| Retrieval | At least 23 of 25 answerable questions in each language group have a relevant source in the first five passages. Report hit@5, recall@5 against all labeled passages, MRR and latency. Compare sparse-only, dense-only, hybrid, and hybrid with reranking under identical scope and candidate budgets. |
| Answer and citation | At least 22 of 25 answerable cases per group have a correct cited answer. Every returned citation opens the correct authorized revision and source region. Score missing comparison sides and unreported summary omissions separately. |
| Grounding and abstention | Two bilingual reviewers adjudicate disagreements. Target 95% supported summary claims, zero contradicted claims, and appropriate review or abstention on at least 19 of 20 unanswerable cases. Count unnecessary abstention as a miss on answerable cases. |
| Extraction | Use 30 separately annotated documents spanning all supported formats. Recover at least 90% of labeled headings and 95% of adjacent block order. Include Arabic text layers, scans, mixed pages, Office media and tables. Report critical-token errors and field accuracy, including invented metadata. |
| Latency | On the reference 12th-generation i7 laptop, 40 GB RAM, RTX 3060 Laptop GPU with 6 GB VRAM, test 10,000 passages, two concurrent readers and 200 warm uncached lookup requests. Target p95 under one second for candidate retrieval and ten seconds for the full verified lookup. Report rerank time, model swap, cold start, ingestion, summary/compare latency, RAM/VRAM and failures separately. |
| Isolation and cache | Zero unauthorized candidates or disclosures. Exercise duplicate bytes across workspaces, revocation during generation, stale cache entries, deletes, untrusted content, source browsing and neighbor expansion. |
| Recovery | Interrupt before vector writes, after writes and immediately before publication. Redeliver a job, race replacements with deletion, lose broker/cache independently, and restore on an empty host. Check active pointers, manifests, source anchors and current grant state. |
| Release decision | Record absolute gates plus changes against the previous release by language, task and route. Investigate regressions. Promotion requires a signed-off evaluation manifest, successful restore drill and passing isolation and recovery cases. |

A/B testing BGE-M3 against another multilingual encoder is an evaluation experiment. The reference architecture and diagrams use BGE-M3. Generator and entailment model selection remain benchmark decisions.

## Technical references

- [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3)
- [Multilingual BGE reranker model card](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- [Qdrant hybrid queries](https://qdrant.tech/documentation/search/hybrid-queries/)
- [OWASP file upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
