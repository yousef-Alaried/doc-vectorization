                ┌──────────────────────┐
                │     Frontend UI      │
                │ (Upload / Dashboard) │
                └─────────┬────────────┘
                          │
                          ▼
                ┌──────────────────────┐
                │     FastAPI API      │
                │  /upload /process    │
                └─────────┬────────────┘
                          │
                          ▼
        ┌────────────────────────────────────┐
        │  Document Processing Engine        │
        │ (THIS is your core system)         │
        └─────────┬────────────┬────────────┘
                  │            │
                  ▼            ▼
        ┌──────────────┐   ┌──────────────┐
        │ Text Extract │   │ Image Extract│
        │ python-docx  │   │ OCR Pipeline │
        └──────┬───────┘   └──────┬───────┘
               │                  │
               └──────┬───────────┘
                      ▼
              ┌───────────────┐
              │  Text Merger  │
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ NLP / LLM     │
              │ (Ollama)      │
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ Chunking      │
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ Embeddings    │
              │ (local model) │
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ Vector DB     │
              │ (FAISS)       │
              └──────┬────────┘
                     ▼
              ┌───────────────┐
              │ Search / RAG  │
              └───────────────┘








              [1] Upload File
      │
      ▼
[2] File Type Detection
      │
      ├── .docx → python-docx
      ├── .pdf  → check text layer
      └── image → OCR

      ▼
[3] Extract Text
      │
      ├── Direct text (clean)
      └── OCR text (noisy)

      ▼
[4] Extract Images (from docx/pdf)
      │
      ▼
[5] OCR on Images ONLY
      │
      ▼
[6] Merge All Text Sources
      │
      ▼
[7] Clean & Normalize
      │
      ▼
[8] Structure Extraction
      │
      ├── Rules (regex)
      └── LLM (Ollama)

      ▼
[9] Validation (Pydantic)
      │
      ▼
[10] Chunking
      │
      ▼
[11] Embedding Selection
      │
      ├── English → MiniLM
      ├── Arabic+English → multilingual-e5
      └── general → nomic (Ollama)

      ▼
[12] Vectorization
      │
      ▼
[13] Store in Vector DB (FAISS)
      │
      ▼
[14] Search / AI Retrieval
=================================================================



                ┌────────────────────┐
                │  Input Document    │
                └─────────┬──────────┘
                          ▼
                ┌────────────────────┐
                │ Detect File Type   │
                └─────────┬──────────┘
                          ▼
        ┌────────────────────────────────┐
        │ Does file have text layer?     │
        └─────────┬──────────┬───────────┘
                  │ YES      │ NO
                  ▼          ▼
        ┌──────────────┐   ┌──────────────┐
        │ Direct Text  │   │ OCR Pipeline │
        └──────┬───────┘   └──────┬───────┘
               ▼                  ▼
        ┌────────────────────────────┐
        │ Merge + Clean Text         │
        └────────────┬───────────────┘
                     ▼
        ┌────────────────────────────┐
        │ Language Detection         │
        └────────────┬───────────────┘
                     ▼
        ┌────────────────────────────┐
        │ Choose Embedding Model     │
        └────────────┬───────────────┘
                     ▼
        ┌────────────────────────────┐
        │ Vectorization              │
        └────────────────────────────┘
        ================================================
        🧰 Tools You Will Use (Final Stack)
Extraction
python-docx
pypdf
pytesseract + OpenCV
NLP / LLM
Ollama
Embeddings
sentence-transformers
or Ollama (nomic-embed-text)
Vector DB
FAISS
Backend
FastAPI
🧠 Final Understanding (important)

What you designed is:

Adaptive Document Intelligence System

It:

chooses the right extraction method
processes mixed content
understands meaning
stores knowledge for AI retrieval