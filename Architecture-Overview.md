# Architecture Overview

## High-Level Design

The system follows a Retrieval-Augmented Generation (RAG) architecture.

### Core Components
1. **Ingestion Service**
   - Parses documents (PDF, Markdown, Email)
   - Normalizes and chunks text

2. **Embedding Service**
   - Converts chunks into vector embeddings
   - Abstracted to support multiple providers

3. **Vector Store**
   - Stores embeddings and metadata
   - Supports semantic search

4. **Chat API**
   - Accepts user queries
   - Retrieves relevant context
   - Generates responses via an LLM

## Data Flow
Document → Chunking → Embedding → Vector Store → Retrieval → LLM Response
