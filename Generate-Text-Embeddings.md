Why? --> Embeddings convert combined_text column into numerical vectors that capture the meaning of each paper for similarity search.

What I’ll Use:
Library: sentence-transformers
Model: "all-MiniLM-L6-v2" (fast, good balance of speed and quality)
Input Column: combined_text (title + abstract)

