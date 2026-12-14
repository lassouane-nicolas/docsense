# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

DocSense is a learning project: semantic search and source-cited Q&A (RAG) over public PDF documents. Nothing is implemented yet, so there are no build, lint or test commands. The MVP scope is in `docs/SPEC.md`.

Planned stack: Python, FastAPI, PostgreSQL + pgvector, an LLM API.

Planned pipeline: PDF ingestion (chunking + embeddings stored in pgvector) → semantic retrieval → answer generation citing document and page.

## Tech decisions

- Corpus: public occupational health guides (INRS), stored in `data/raw/`.
- Embeddings: computed locally with sentence-transformers.
- Answer generation: Google Gemini API (free tier). The API key is in `.env`.
- All LLM calls live in a single module, so the provider can be swapped.
- Out of scope for the MVP: external APIs (e.g. Judilibre), user accounts, polished UI, non-PDF formats, real-time updates.

## Rules

- Explain the concept before writing code.
- Never implement chunking, retrieval or prompt building unless explicitly asked. These are the core learning parts of the project.
- Code, comments, identifiers and the README are in English.
- After each step, remind me to update LEARNING.md. Never fill it for me.
