# Fundamentos de Engenharia de Prompts

Esta lição apresenta princípios práticos para escrever prompts eficazes.

## Configuração do modelo

Crie um cliente quando a aplicação for iniciada e reutilize-o nas solicitações. Prompts objetivos e limites de saída adequados ajudam a reduzir latência e consumo de tokens.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)
prompt = """
Você é um assistente de suporte ao cliente.
Responda em três tópicos concisos, com tom profissional e sem jargões.
"""

response = client.responses.create(
    model="gpt-4o-mini",
    input=prompt,
    max_output_tokens=150,
    store=False,
)
print(response.output_text)
```

## Por que isso importa

Engenharia de prompts é o processo de estruturar instruções para que o modelo siga objetivos, respeite restrições e produza o formato esperado. Instruções claras e limites razoáveis de saída tornam os resultados mais previsíveis.

## Boas práticas

- Seja específico sobre a tarefa e o formato da resposta.
- Inclua somente o contexto necessário para responder.
- Defina um limite de saída adequado à tarefa.
- Solicite uma saída estruturada quando a aplicação precisar dela.
- Altere um elemento do prompt por vez e avalie o resultado.
- Reutilize o cliente da API em vez de criá-lo para cada solicitação.

## Exemplo de prompt

```text
Você é um assistente de suporte ao cliente.
Responda em três tópicos concisos.
Use um tom profissional e evite jargões técnicos.
```

A disponibilidade do modelo depende do provedor de API e da conta. Configure um modelo compatível com sua implantação; `gpt-4o-mini` é usado aqui como exemplo.
