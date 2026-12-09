# RAG and Vector Databases

This lesson explains retrieval-augmented generation (RAG) and vector search.

## Efficient nearest-neighbor retrieval

Build embeddings and the nearest-neighbor index during document ingestion, then reuse the index for queries. The example requests only the number of results that can exist, avoids reading the same DataFrame row repeatedly, and uses the distances returned by the search operation.

```python
# flattened_df rows must be in the same order as the vectors used to fit nbrs.
result_limit = min(3, len(flattened_df))

if result_limit == 0:
    print("No documents are available for retrieval.")
else:
    # Find the most similar documents
    distances, indices = nbrs.kneighbors(
        [query_vector], n_neighbors=result_limit
    )

    for rank, (distance, index) in enumerate(zip(distances[0], indices[0]), start=1):
        row = flattened_df.iloc[int(index)]
        print(f"Document {rank}:")
        print(f"  Chunk: {row['chunks']}")
        print(f"  Path: {row['path']}")
        print(f"  Distance: {distance}\n")
```

Pass only the retrieved chunks needed to answer the query to the generation model. This limits prompt size and avoids spending time and tokens on irrelevant context.

## Generation example

```python
response = client.responses.create(
    model="gpt-4o-mini",
    input=retrieved_context,
    max_output_tokens=300,
    store=False,
)
```

## Key concepts

- Chunking documents into manageable pieces
- Embedding text into vector space
- Finding semantic matches with nearest neighbors
- Combining retrieval with generation

## Best practices

- Keep chunk size consistent and tune it for the data and task.
- Store metadata for filtering and traceability.
- Ensure DataFrame row order matches the vectors used to fit the index.
- Build embeddings and the search index once during ingestion, not for each query.
- Request only the number of nearest neighbors needed.
- Validate behavior with representative queries and measure retrieval quality as well as latency.
