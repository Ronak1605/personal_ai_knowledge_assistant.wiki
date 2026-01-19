# Data Ingestion Pipeline High Level Overvieww

## Supported Inputs
- PDF files
- Markdown notes
- Plain text
- Email exports

## Pipeline Steps
1. File validation
2. Text extraction
3. Chunking with overlap
4. Metadata enrichment
5. Embedding generation
6. Vector store insertion

## Design Considerations
- Chunk size tradeoffs
- Error handling for corrupted files
- Extensibility for new data sources
