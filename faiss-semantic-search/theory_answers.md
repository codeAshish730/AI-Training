
# FAISS Semantic Search – Theory Answers

## Q1. What is the difference between IndexFlatL2 and IndexFlatIP? When should we use each?

**IndexFlatL2:**

- Calculates the squared Euclidean distance between vectors.
- A smaller distance means the vectors are more similar.
- Use it when you want to compare vectors using Euclidean distance.

**IndexFlatIP:**

- Calculates the inner product (dot product) between vectors.
- A higher score means a stronger similarity.
- When vectors are normalized, inner product is equivalent to cosine similarity.
- Use it when you want to perform cosine-similarity search with normalized embeddings.

Both indexes perform exact searches by comparing the query against all stored vectors.

## Q2. Why do we normalize embeddings before adding them to FAISS?

Normalization converts each embedding into a unit vector with a length (L2 norm) of 1.

We normalize embeddings because:

- It removes differences in vector magnitude.
- It allows similarity to be measured using the angle between vectors.
- For normalized vectors, inner product is equivalent to cosine similarity.
- Normalized vectors also make L2-distance ranking equivalent to cosine-similarity ranking.

We must normalize both stored embeddings and query embeddings consistently.

## Q3. What is Approximate Nearest Neighbor (ANN) search, and why is it acceptable?

Approximate Nearest Neighbor (ANN) search finds vectors that are very close to the query without guaranteeing that they are the exact nearest vectors.

It is useful because:

- It can be faster for large datasets.
- It can reduce search time and computational cost.
- It provides sufficiently good results for many real-world applications.

ANN is acceptable when speed and scalability are more important than finding the mathematically exact nearest neighbors.

**Note:** The IndexFlatL2 index used in this assignment performs exact search, not approximate search. FAISS also provides approximate-search indexes such as IVF and HNSW.
