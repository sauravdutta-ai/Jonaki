# জোনাকী (Jonaki) — RAG-Based Assamese AI Tutor

Jonaki is a Retrieval-Augmented Generation (RAG) assistant for **Class 3 and 4 Environmental Science (পৰিৱেশ)** for Assamese-medium students. It answers only from ingested textbook content and cites the source page.

## Tech Stack

| Component | Implementation |
|---|---|
| LLM (chat) | Sarvam-30B via the SarvamAI SDK |
| OCR | Sarvam-Vision document intelligence (`as-IN`, markdown output) |
| Embeddings (query-time) | Local `sentence-transformers` — `BAAI/bge-m3` |
| Reranker | Local `sentence-transformers` CrossEncoder — `BAAI/bge-reranker-v2-m3` |
| Vector DB | ChromaDB (persistent, cosine similarity), collection `jonaki_assamese` |
| Chat memory | SQLite via Chainlit's `SQLAlchemyDataLayer` (`jonaki_history.db`) |
| Feedback logging | Custom SQLite `feedback` table (thumbs up/down capture for RLHF) |
| UI / orchestration | Chainlit |

> Note: the SDK also exposes a Sarvam embeddings method (`sarvam-2b`), but the live app currently embeds and reranks locally with `sentence-transformers` rather than calling that endpoint.

### Retrieval flow
1. Query is embedded locally (`BAAI/bge-m3`) and matched against ChromaDB.
2. Retrieved chunks are reranked with a CrossEncoder before being passed to the LLM.
3. Sarvam-30B generates a response grounded in the reranked chunks.
4. Responses cite `source_file` / `page_number` metadata attached to each chunk.

### Session handling
- On startup, `chainlit_app.py` auto-creates the SQLite schema (`users`, `threads`, `steps`, `elements`, `feedbacks`) if missing.
- `@cl.on_chat_resume` restores prior conversation turns into memory when a student reopens a past thread.
- Authentication is a mock login for demo purposes (see `chainlit_app.py`).

## Project Structure

```text
Major Project/
├── .chainlit/            # Chainlit config and translations
├── public/                # Frontend assets (theme CSS/JS)
├── chroma_db/              # Local persistent vector store (gitignored)
├── data/                   # pdfs/, split_pdfs/, cleaned_text/ (gitignored)
├── textbook_chunks/         # Chunked JSONL for ingestion (gitignored)
├── scripts/                 # One-time / offline data pipeline
│   ├── split_pdf.py          # Splits source PDFs into page-range chunks
│   ├── batch_ocr.py           # Runs Sarvam-Vision OCR on split PDFs → markdown
│   ├── clean_markdown.py       # Strips images/empty links from OCR output
│   ├── chunk_text.py            # Splits cleaned markdown into metadata-tagged JSONL
│   ├── ingest_to_chroma.py       # Embeds chunks locally, writes to ChromaDB
│   ├── cloud_ingestion.py         # Alternate ingestion path for Google Colab; zips chroma_db for download
│   ├── reset_chroma.py             # Clears the Chroma collection for re-ingestion
│   └── test_provider.py             # Sanity check for SarvamClient
├── src/                      # Live application
│   ├── chainlit_app.py         # Main app: routing, retrieval, generation, auth, resume
│   ├── chroma_client.py          # ChromaDB client/collection helpers
│   ├── provider_clients.py        # Sarvam LLM/OCR client + local embedding/reranker clients
│   ├── ingest_to_chroma.py         # App-side ingestion helper (JSONL → Chroma)
│   └── rl_logger.py                 # Logs thumbs up/down feedback to SQLite
├── .env                        # Secrets — not committed
├── requirements.txt
└── chainlit.md                  # Student-facing welcome screen
```

## Setup

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root (never commit this):

```text
SARVAM_API_KEY=your_actual_api_key_here
```

## Data Pipeline (offline, run once per textbook update)

```bash
python scripts/split_pdf.py
python scripts/batch_ocr.py
python scripts/clean_markdown.py
python scripts/chunk_text.py
python scripts/ingest_to_chroma.py
```

Alternatively, `scripts/cloud_ingestion.py` can run the embedding + ChromaDB ingestion step in Google Colab and export a `chroma_db.zip` to download locally — useful if local hardware can't run the embedding model.

To wipe and rebuild the vector store from scratch:

```bash
python scripts/reset_chroma.py
```

## Running the App

```bash
chainlit run src/chainlit_app.py
```

## Requirements

See `requirements.txt`: `llama-index`, `chromadb`, `chainlit`, `requests`, `pymupdf`, `python-dotenv`, `sarvamai`, `sentence-transformers`.
