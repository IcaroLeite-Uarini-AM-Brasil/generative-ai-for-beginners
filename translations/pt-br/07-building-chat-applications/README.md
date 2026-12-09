# Construindo Aplicações de Chat

Esta lição apresenta experiências de chat criadas com IA generativa.

## Chatbot versus aplicação de chat com IA

| Aspecto | Chatbot | Aplicação de chat |
|--------|---------|-------------------|
| Foco | Tarefas específicas e regras definidas | Contexto e conversa |
| Arquitetura | Frequentemente integrado a sistemas maiores | Pode oferecer uma ou mais experiências de chat |
| Recursos | Limitados às funções programadas | Inclui IA generativa e comportamento adaptável |
| Interação | Estruturada e especializada | Flexível e de domínio aberto |
| Exemplo | Bot de perguntas frequentes, processamento de pedidos | ChatGPT, Copilot, Claude |

## Transmitir a resposta em fluxo

O streaming melhora a latência percebida: a aplicação pode exibir o texto conforme ele chega, sem esperar a resposta completa. Crie o cliente uma vez na inicialização e reutilize-o.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)

stream = client.responses.create(
    model="gpt-4o-mini",
    input=[
        {"role": "system", "content": "Você é um assistente prestativo. Responda com concisão."},
        {"role": "user", "content": "Ajude-me a planejar uma viagem para Lisboa."},
    ],
    max_output_tokens=250,
    store=False,
    stream=True,
)

for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)
print()
```

## Considerações de design

- Mantenha apenas as mensagens recentes e relevantes; limite o histórico para controlar latência e uso de tokens.
- Se for necessário preservar o contexto antigo, resuma-o em vez de reenviar uma conversa sem limite.
- Trate intenção, cancelamento, tempos limite, limites de taxa e outros erros.
- Use prompts concisos e defina um limite de tokens adequado para a resposta.
- Use saídas estruturadas quando o recurso precisar delas.
- Não crie um novo cliente de API para cada mensagem.
