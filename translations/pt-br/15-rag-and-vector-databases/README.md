# RAG e Bancos de Dados Vetoriais

Esta lição explica geração aumentada por recuperação (RAG) e busca vetorial.

## Recuperação eficiente por vizinhos mais próximos

Gere embeddings e construa o índice de busca durante a ingestão dos documentos; reutilize o índice nas consultas. O exemplo solicita apenas a quantidade de resultados disponível, evita ler várias vezes a mesma linha do DataFrame e usa as distâncias retornadas pela busca.

```python
# As linhas de flattened_df devem estar na mesma ordem dos vetores usados para ajustar nbrs.
result_limit = min(3, len(flattened_df))

if result_limit == 0:
    print("Não há documentos disponíveis para recuperação.")
else:
    # Encontra os documentos mais semelhantes
    distances, indices = nbrs.kneighbors(
        [query_vector], n_neighbors=result_limit
    )

    for rank, (distance, index) in enumerate(zip(distances[0], indices[0]), start=1):
        row = flattened_df.iloc[int(index)]
        print(f"Documento {rank}:")
        print(f"  Trecho: {row['chunks']}")
        print(f"  Caminho: {row['path']}")
        print(f"  Distância: {distance}\n")
```

Envie ao modelo de geração somente os trechos recuperados necessários para responder à consulta. Isso limita o tamanho do prompt e evita gastar tempo e tokens com contexto irrelevante.

## Exemplo de geração

```python
response = client.responses.create(
    model="gpt-4o-mini",
    input=retrieved_context,
    max_output_tokens=300,
    store=False,
)
```

## Conceitos principais

- Dividir documentos em trechos de tamanho adequado
- Transformar texto em embeddings
- Encontrar correspondências semânticas com vizinhos mais próximos
- Combinar recuperação com geração

## Boas práticas

- Mantenha o tamanho dos trechos consistente e ajuste-o aos dados e à tarefa.
- Armazene metadados para filtragem e rastreabilidade.
- Garanta que a ordem das linhas do DataFrame corresponda à dos vetores usados para ajustar o índice.
- Gere embeddings e construa o índice uma vez durante a ingestão, não a cada consulta.
- Solicite somente a quantidade necessária de vizinhos.
- Teste consultas representativas e avalie a qualidade da recuperação junto com a latência.
