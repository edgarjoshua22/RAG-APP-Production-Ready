# Production RAG Pipeline

![RAG pipeline demo](docs/demo/rag-pipeline-demo.gif)

[Watch the 21-second demo (MP4)](docs/demo/rag-pipeline-demo.mp4) · demo uses sample documents

Turns PDFs into a searchable knowledge base for AI answers. Ingestion runs as durable steps, so a failure in one step retries that step without redoing the rest.

## How it works

1. A `rag/ingest_pdf` event arrives with a PDF path.
2. **load-and-chunk:** the PDF is read with LlamaIndex and split into 1,000-token chunks with 200 tokens of overlap.
3. **embed-and-upsert:** each chunk is embedded with Gemini (3,072 dimensions) and stored in a Qdrant collection, with its source.
4. **search:** a question is embedded and matched by cosine similarity; the top 5 chunks come back with their sources.

Both ingest steps are Inngest steps: checkpointed, retried on failure, and visible in the Inngest dev server.

## Stack

Python 3.13 · FastAPI · Inngest · Google Gemini embeddings · Qdrant · LlamaIndex · uv

## Run it locally

```bash
uv sync
docker run -p 6333:6333 qdrant/qdrant          # vector database
cp .env.example .env                           # add GEMINI_API_KEY
uv run uvicorn main:app --reload
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest
```

Then send a `rag/ingest_pdf` event from the Inngest dev UI with `{"pdf_path": "path/to/file.pdf"}`.

## Files

| File | What it does |
|---|---|
| `main.py` | FastAPI app and the Inngest ingest function |
| `data_loader.py` | PDF loading, chunking and Gemini embeddings |
| `vector_db.py` | Qdrant collection setup, upsert and search |
| `custom_types.py` | Pydantic types passed between steps |
