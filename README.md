Overview

This module implements the search() method for PostgresMemoryStore using an EmbeddingService to enable semantic similarity search over stored memory entries.

It leverages PostgreSQL with the pgvector extension to perform efficient vector-based similarity search using cosine distance.
Features

Semantic search using embeddings

PostgreSQL vector similarity (pgvector)

Configurable top-k results

Cosine similarity scoring

Error handling and input validation

Optimized for large-scale memory retrieval
Architecture
User Query
   ↓
EmbeddingService
   ↓
Query Embedding Vector
   ↓
PostgreSQL (pgvector similarity search)
   ↓
Top-k Similar Memories
Database Setup
Enable pgvector
CREATE EXTENSION IF NOT EXISTS vector;
Table Schema
CREATE TABLE memories (
    id UUID PRIMARY KEY,
    content TEXT NOT NULL,
    embedding VECTOR(1536),
    created_at TIMESTAMP DEFAULT NOW()
);

