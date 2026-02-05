# Corporate Document Assistant RAG

This project implements a Retrieval-Augmented Generation (RAG) system using MCP. It enables an AI agent to answer questions based on private corporate documents (e.g., an employee handbook) by retrieving relevant information from a vector database.

The system consists of:
1. **RAG Server**: Ingests documents, splits them into chunks, stores embeddings in a ChromaDB vector store, and exposes tools to query this knowledge base.
2. **MCP Client**: An agent that uses the server's tools to retrieve context and answer user queries accurately.

## System Architecture
![RAG Architecture](Architecture.png)
