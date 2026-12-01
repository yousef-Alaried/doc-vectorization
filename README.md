[README.md](https://github.com/user-attachments/files/35698395/README.md)
# Adaptive Document Intelligence System

Local processing and search for Arabic and English document collections. Readers can browse a document’s outline, find a passage, summarize a manual, or compare two reports. Each factual answer links back to the material that supports it.

**Architecture specification · v3.** The package includes the design and an offline interactive walkthrough. The performance and quality figures in the specification are release targets.

[Explore the architecture](Document-Intelligence-Explorer.html) · [Read the technical specification](docs/design.md) · [View the processing and search flow](docs/flow.svg)

![Document processing, retrieval, model and storage boundaries](docs/architecture.svg)

## A question worth testing

A reader has two editions of a technical manual. One is an English PDF with a scanned appendix. The other is an Arabic Word document. They ask **«ما الذي تغيّر في إجراءات الصيانة بين الإصدارين؟»** — *What changed in the maintenance procedures between the two editions?*

The comparison route gathers evidence from each edition. An answer about a changed interval needs a citation for the old interval and one for the new interval. A reader can open the scanned appendix at the relevant region and the Word document at the corresponding paragraph. If the scan is illegible, the response identifies the missing evidence. This example describes expected behavior.

## Design decisions

| Decision | What it buys the reader |
| --- | --- |
| Choose native extraction or OCR per region | Selectable paragraphs and captions embedded as images can both appear in the reading order of one page. |
| Keep original text, search text, and source anchors | Arabic normalization improves matching while citations retain the original wording, digits, and units. |
| Route lookup, summary, and comparison separately | A lookup can use a few passages. A summary needs section coverage. A comparison needs evidence from every named source. |
| Use Qdrant for dense and sparse retrieval | Both branches apply the same source filters. BGE-M3 supplies multilingual dense vectors. BM25 supplies lexical matches. A multilingual reranker orders the fused candidates. |
| Check claims before releasing factual text | Readers can verify a claim at its source. Conflicting or missing evidence produces an attributed disagreement or an explicit gap. |
| Publish one verified attempt per revision | An interrupted replacement leaves the previous version searchable. Permission changes invalidate cached answers. |

The design covers PDF, DOCX, XLSX, PPTX, HTML, TXT, PNG, JPEG, and TIFF. The [technical specification](docs/design.md) defines an anchor for each format, the API contract, failure behavior, and bilingual release tests.
