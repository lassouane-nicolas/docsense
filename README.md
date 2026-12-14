# DocSense

A learning project for semantic search and source-cited question answering (RAG) over public PDF documents.

**Status:** Work in progress (early development). Nothing is implemented yet.

## MVP features (planned)

- **Ingestion (planned):** import PDFs, split them into chunks and store their embeddings.
- **Semantic search (planned):** find the passages closest in meaning to a question.
- **Question answering (planned):** generate an answer that cites the source document and page.

## Tech stack (planned)

Python, FastAPI, PostgreSQL with pgvector, and an LLM API.

## Architecture

Diagrams (layers, data flow, ingestion classes and sequence) are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Author

Nicolas Lassouane - [github.com/lassouane-nicolas](https://github.com/lassouane-nicolas)
