# Semantic Paragraph Search for Question Answering (SQuAD)

The retrieval half of a QA system: **given a question, find the Wikipedia paragraphs most likely to contain the answer.** It runs over the full SQuAD v1.1 training corpus.

📓 [Notebook](squad_semantic_search.ipynb)

## Approach
1. **Parse** SQuAD's nested JSON into a table of document titles and paragraphs
2. **Embed** every paragraph as a **1,024-dimensional vector** with TF-IDF followed by truncated SVD (latent semantic analysis), compressing a vocabulary of tens of thousands of words
3. **Encode questions** in the same vector space
4. **Retrieve** the top 5 paragraphs per question with Euclidean nearest neighbors
5. **Failure analysis:** read the matches by hand and flagged the worst one for each question

**Why it matters:** this is the same retrieve-then-read pattern behind modern RAG systems, built from first principles.

**Skills:** information retrieval · embeddings and dimensionality reduction · nearest-neighbor search · qualitative error analysis

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
