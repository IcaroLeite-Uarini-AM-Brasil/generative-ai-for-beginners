# Checklist de documentação e tradução PT-BR

## Escopo verificado

O branch `main` contém READMEs para as lições 04, 06, 07 e 15 e documentação de contribuição. Não foram encontrados arquivos-fonte Python/JavaScript nem notebooks nessa árvore; os exemplos de código estão embutidos nos READMEs. Portanto, as atualizações de código desta revisão são exemplos documentados, não uma validação de aplicações executáveis.

## Melhorias aplicadas

- [x] Reutilizar o cliente da API nos exemplos em vez de criá-lo por solicitação.
- [x] Definir limites de saída e timeout/retries nos exemplos de geração.
- [x] Demonstrar streaming no exemplo de chat e recomendar histórico limitado.
- [x] Evitar reconstruir embeddings/índice de busca por consulta e limitar o número de resultados RAG.
- [x] Usar as distâncias retornadas pela busca e evitar acessos repetidos ao DataFrame.
- [x] Atualizar os READMEs das lições prioritárias.
- [x] Adicionar traduções PT-BR das lições 04, 06, 07 e 15.

## Validações ainda necessárias

- [ ] Executar os snippets com a versão do SDK e o provedor configurados pelo leitor.
- [ ] Validar disponibilidade do modelo na conta/implantação usada; o nome `gpt-4o-mini` é apenas um exemplo.
- [ ] Validar os exemplos RAG com os dados, vetores e índice do exercício completo.
- [ ] Verificar links quando forem adicionados URLs às lições.

## Observações

- Exemplos de código nos READMEs não substituem testes de integração de uma aplicação completa.
- O índice de vizinhos mais próximos precisa ser ajustado com vetores na mesma ordem das linhas de `flattened_df`.
- Traduções PT-BR devem preservar termos técnicos como RAG, embeddings e streaming quando isso favorecer a clareza.
