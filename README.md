# Production RAG Pipeline — Claude + Pinecone + BigQuery

A production-grade AI infrastructure project combining vision AI, vector embeddings, and retrieval-augmented generation for intelligent document Q&A and analytics reporting.

## Stack

| Layer | Technology |
|---|---|
| Ingestion | Claude Haiku + Vision AI |
| Embeddings | Pinecone (vector store) |
| Q&A | Claude Sonnet (RAG) |
| Analytics | BigQuery + GA4 pipeline |
| Dashboards | Power BI |

## Architecture

```
Raw Documents / Images
        ↓
Claude Haiku (vision parsing + structured extraction)
        ↓
Pinecone (vector embeddings + semantic indexing)
        ↓
Claude Sonnet (RAG-powered Q&A over indexed knowledge)
        ↓
BigQuery + GA4 (usage analytics pipeline)
        ↓
Power BI Dashboards (reporting layer)
```

## What it does

- **Document ingestion**: Claude Haiku processes raw documents and images, extracting structured content via vision AI
- **Semantic search**: Content is embedded and stored in Pinecone for fast, context-aware retrieval
- **RAG Q&A**: Claude Sonnet answers natural language queries by retrieving relevant chunks from Pinecone and generating grounded responses
- **Analytics layer**: Query logs and usage events flow into BigQuery via a GA4 pipeline for tracking and reporting
- **Dashboards**: Power BI surfaces usage trends, query volume, and response quality metrics

## Use case

Built for a client needing intelligent Q&A over a large internal knowledge base, with full observability into how users interact with the system. Replaces manual document search with a conversational interface backed by production-grade retrieval infrastructure.

## Built by

[Siddhant Khariwal](https://github.com/siddhantkhariwal) — Data Scientist & Full-Stack Developer  
[@siddhant_builds](https://twitter.com/siddhant_builds)
