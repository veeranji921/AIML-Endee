# Endee-Based RAG Semantic Search Project

## Project Overview
This project demonstrates a Retrieval-Augmented Generation (RAG) and Semantic Search system using vector embeddings. The system retrieves semantically relevant documents based on user queries and generates context-aware responses.

## Problem Statement
Traditional keyword-based search fails to capture semantic meaning. This project solves that by using vector embeddings and similarity search to retrieve relevant information.

## System Design
1. Documents are converted into vector embeddings using Sentence Transformers.
2. Endee is used as the backend AI system component.
3. Semantic similarity is computed using cosine similarity.
4. Retrieved documents are used to generate context-aware responses (RAG).

## Role of Endee
Endee is integrated as the backend abstraction layer in the AI pipeline. The project demonstrates how vector embeddings and retrieval logic can be organized within an Endee-based system architecture.

## Tech Stack
- Python
- Endee
- Sentence Transformers
- Scikit-learn

## Setup Instructions
```bash
pip install -r requirements.txt
python src/app.py