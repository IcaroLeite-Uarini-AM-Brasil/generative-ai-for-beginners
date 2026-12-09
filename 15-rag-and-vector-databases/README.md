# RAG and Vector Databases

This lesson explains retrieval augmented generation and vector search.

## Re-ranking logic

The retrieval example should iterate over valid document indices without reusing the loop variable incorrectly. Retrieve only the number of results needed, access each DataFrame row once, and use the distances returned by the nearest-neighbor search rather than looking them up in a separate column.

```python
# Find the most similar documents
 distances, indices = nbrs.kneighbors([query_vector], n_neighbors=3)

# Print the most similar documents
result_count = min(len(indices[0]), len(distances[0]), len(flattened_df))
for rank in range(result_count):
    index = int(indices[0][rank])
    row = flattened_df.iloc[index]
    print(f"Document {rank + 1}:")
    print(f"  Chunk: {row['chunks']}")
    print(f"  Path: {row['path']}")
    print(f"  Distance: {distances[0][rank]}\n")
```

> Keep document embeddings and the nearest-neighbor index available between queries. Rebuilding them for every request adds unnecessary latency and compute cost.

## Valid model example

```python
response = client.responses.create(
    model="gpt-4o-mini",
    input="Summarize the top retrieved chunks for this query.",
    store=False,
)
```

## Key concepts

- Chunking documents into manageable pieces
- Embedding text into vector space
- Finding semantic matches with nearest neighbors
- Combining retrieval with generation

## Best practices

- Keep chunk size consistent.
- Store metadata for filtering and traceability.
- Validate index ranges before accessing rows.
- Prefer explicit error handling around retrieval results.
- Request only the number of nearest neighbors needed by the application.
- Compute embeddings and build the search index during ingestion, not for each user query.
