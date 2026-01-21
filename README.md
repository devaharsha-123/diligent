# Diligent – Personal AI Assistant (Jarvis Prototype)

## Overview
This project is a prototype of a personal AI assistant designed for an enterprise SaaS environment.
The system is architected to support a self-hosted Large Language Model (LLM) and vector-based
knowledge retrieval.

Due to time constraints of the written exercise, a rule-based implementation is used to
demonstrate end-to-end functionality, API design, and retrieval flow.

## Intended Architecture
- LLM: Self-hosted model (e.g., LLaMA)
- Knowledge Retrieval: Vector database (e.g., Pinecone / FAISS)
- Backend: Flask API
- Frontend: Chat-style client
- Storage: Embedded knowledge base with semantic retrieval

## Current Implementation
- Backend API using Flask
- Knowledge base with structured retrieval logic
- Frontend client to simulate conversational interaction
- Modular design to easily integrate LLMs and vector databases

## How It Would Scale
- Replace rule engine with LLM inference
- Store embeddings in a vector database
- Use semantic similarity for context-aware responses
