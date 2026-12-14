# DocSense - MVP Spec

## Problem
Finding a specific piece of information in a stack of PDFs takes a long time: keyword search misses rephrasings.

## User
Someone who often needs to consult public documents (e.g. occupational health guides).

## MVP features
1. Ingestion: import PDFs, split them into chunks and store their embeddings.
2. Semantic search: find the passages closest in meaning to a question.
3. Question answering: generate an answer that cites the document and page.

## Out of scope
User accounts, polished interface, formats other than PDF, real-time updates.
