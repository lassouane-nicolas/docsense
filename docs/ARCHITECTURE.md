# Architecture

Diagrams are written in [Mermaid](https://mermaid.js.org/): GitHub and VS Code (with a Mermaid extension) render them directly.

Dashed boxes are planned, not implemented yet.

## 1. Layers

Each layer only depends on the layers below it. The core never imports `pypdf`, FastAPI or the LLM SDK, so any of them can be swapped.

```mermaid
flowchart TB
    subgraph access["Access (entry points)"]
        cli["ingest.py<br/>command line"]
        api["api/<br/>FastAPI"]:::planned
    end

    subgraph core["Core (logic)"]
        chunking["chunking"]:::planned
        embeddings["embeddings<br/>sentence-transformers"]:::planned
        retrieval["retrieval"]:::planned
        answer["answer generation"]:::planned
    end

    subgraph adapters["Adapters (outside world)"]
        pdf["sources/pdf.py<br/>pypdf"]
        apisrc["sources/api source"]:::planned
        store["vector store<br/>PostgreSQL + pgvector"]:::planned
        llm["llm.py<br/>Gemini"]:::planned
    end

    models["models.py<br/>Page, later Chunk"]

    access --> core
    access --> adapters
    core --> adapters
    core --> models
    adapters --> models

    classDef planned stroke-dasharray: 5 5,color:#888
```

## 2. Data flow (full pipeline)

What happens to the text, from the PDF file to a cited answer.

```mermaid
flowchart LR
    raw[("data/raw/*.pdf")] --> read["read pages"]
    read -- "Page(source, page_number, text)" --> chunk["split into chunks"]:::planned
    chunk -- "Chunk + source + page" --> embed["compute embeddings"]:::planned
    embed --> db[("pgvector")]:::planned
    q(["user question"]):::planned --> search["semantic search"]:::planned
    db --> search
    search -- "closest chunks" --> gen["LLM answer"]:::planned
    gen --> ans(["answer citing<br/>document + page"]):::planned

    classDef planned stroke-dasharray: 5 5,color:#888
```

`source` and `page_number` travel with the text at every step: that is what makes the final citation possible.

## 3. Step 1: PDF ingestion (classes)

```mermaid
classDiagram
    class Page {
        <<dataclass, frozen>>
        +source: str
        +page_number: int
        +text: str
    }

    class DocumentSource {
        <<Protocol>>
        +iter_pages() Iterator~Page~
    }

    class PdfDirectorySource {
        +directory: Path
        +iter_pages() Iterator~Page~
    }

    class pdf_module {
        <<module sources/pdf.py>>
        +read_pdf(path: Path) Iterator~Page~
    }

    class ingest {
        <<module ingest.py>>
        +main() None
    }

    DocumentSource <|.. PdfDirectorySource : implements
    PdfDirectorySource ..> pdf_module : calls read_pdf
    pdf_module ..> Page : creates
    ingest ..> DocumentSource : uses
    DocumentSource ..> Page : yields
```

A future API source only has to implement `iter_pages()` and yield `Page` objects: `ingest.py` and everything after it stay unchanged.

## 4. Step 1: one ingestion run (sequence)

```mermaid
sequenceDiagram
    participant User
    participant ingest as ingest.main()
    participant src as PdfDirectorySource
    participant reader as read_pdf()
    participant pypdf

    User->>ingest: python -m docsense.ingest
    ingest->>src: iter_pages()
    loop each *.pdf, sorted by name
        src->>reader: read_pdf(path)
        reader->>pypdf: PdfReader(path), decrypt("") if encrypted
        loop each page
            reader->>pypdf: page.extract_text()
            reader-->>src: yield Page(file name, index + 1, text)
            src-->>ingest: yield Page
        end
    end
    ingest-->>User: summary per file (pages, characters, empty pages)
```
