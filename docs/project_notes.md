# Project Notes

## Core Design

CareerLens Agent wraps a RAG pipeline with a lightweight agent workflow:

1. The planner classifies the user request into job matching, resume diagnosis, mock interview, or general analysis.
2. The tool router selects long-term memory search, hybrid retrieval, job matching, resume diagnosis, or mock interview tools.
3. The retrieval layer combines Milvus dense retrieval and BM25 sparse retrieval, then applies RRF fusion.
4. The reflection step checks whether retrieved evidence is sufficient and whether tool calls succeeded.
5. Long-term memory records stable preparation preferences and reusable candidate notes.

## Retrieval Strategy

- Dense retrieval: Embedding-based semantic search with Milvus Lite.
- Sparse retrieval: BM25 keyword matching for exact terms such as model names, skills, and project keywords.
- Fusion: Reciprocal Rank Fusion combines dense and sparse rankings to reduce missed recall.

## Evaluation

The evaluation module contains job-search-oriented questions and checks:

- Retrieval hit rate
- Mean reciprocal rank
- Answer faithfulness
- Answer relevancy

These metrics help compare retrieval quality and generated-answer consistency after prompt or retrieval-strategy changes.
