# RAG AI Agent in Python

Event-driven RAG system for document question answering built with FastAPI and vector search.

A Retrieval-Augmented Generation (RAG) pipeline that allows users to ingest a PDF and ask questions about its content using semantic search and an LLM.

## Tech Stack

- FastAPI
- Inngest
- OpenAI
- Qdrant
- Docker

## How it Works

1. PDF is loaded and split into chunks
2. OpenAI generates embeddings
3. Embeddings are stored in Qdrant
4. User question is embedded and searched
5. Retrieved context is sent to an LLM to generate an answer

## Run the Project

Start Qdrant:

```bash
docker run -d -p 6333:6333 qdrant/qdrant

Run the API:
uv run uvicorn main:app

Start Ingest:
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest


Start uvicorn:
uv run streamlit run .\streamlit_app.py
