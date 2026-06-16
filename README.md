# Semantic Knowledge Retrieval Engine

A Retrieval-Augmented Generation (RAG) system that extracts information from PDF documents, creates semantic embeddings using Gemini, stores them in FAISS vector database, retrieves relevant context, and generates accurate answers using Google Gemini.

## Features
- PDF text extraction
- Text chunking
- Semantic embeddings
- FAISS vector search
- Context-aware question answering
- Gemini-powered response generation

## Tech Stack
- Python
- LangChain
- Google Gemini
- FAISS
- PyPDF
- dotenv

## Workflow

PDF → Text Extraction → Chunking → Embeddings → FAISS Vector Store → Similarity Search → Gemini → Answer

## Example Query

What is the probation period?

## Example Response

The probation period for new entrants in the organization is six months.
