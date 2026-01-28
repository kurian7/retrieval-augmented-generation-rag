# Retrieval-Augmented Generation (RAG) using Wikipedia + FAISS

Implementation inspired by: “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks” (NeurIPS 2020).

## What this repo contains
- `notebooks/baseline_test.ipynb`: baseline QA without retrieval
- `notebooks/build_index.ipynb`: builds Wikipedia corpus, chunking, embeddings, FAISS index
- `notebooks/rag_test.ipynb`: retrieval + generation pipeline and evaluation
- `notebooks/baseline_answers.csv`: baseline outputs used for comparison

## Pipeline
1. Collect Wikipedia pages (curated topics)
2. Chunk documents with overlap
3. Embed chunks using SentenceTransformers (MiniLM)
4. Index embeddings in FAISS
5. Retrieve top-k chunks per query
6. Generate answers using T5/FLAN-T5 with retrieved context
7. Evaluate using EM, BLEU, cosine similarity

## How to run
1. Install deps  
   `pip install -r requirements.txt`
2. Run `notebooks/build_index.ipynb`
3. Run `notebooks/rag_test.ipynb`
