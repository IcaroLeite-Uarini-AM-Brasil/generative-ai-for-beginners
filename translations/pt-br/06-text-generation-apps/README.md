# Construindo Aplicações de Geração de Texto

Esta lição mostra como criar aplicações que geram texto usando modelos de linguagem.

## Uso eficiente da API

Crie o cliente quando a aplicação for iniciada e reutilize-o. Mantenha os prompts focados e defina um limite de saída adequado para evitar gerar tokens desnecessários, reduzindo custo e tempo de espera.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)
prompt = "Escreva um anúncio curto para o lançamento de um novo assistente de IA."

response = client.responses.create(
    model="gpt-4o-mini",
    input=prompt,
    max_output_tokens=180,
    store=False,
)

print(response.output_text)
```

Em aplicações interativas, use streaming para que a pessoa possa começar a ler antes de a geração terminar. Reutilize um único cliente durante a execução da aplicação, em vez de criar um a cada solicitação.

## Padrões comuns

- Resumir apenas os trechos relevantes da fonte.
- Rascunhar e-mails com um limite de saída apropriado.
- Criar textos de marketing com requisitos explícitos de tamanho e formato.
- Solicitar uma saída estruturada quando o código seguinte precisar de campos previsíveis.

## Solução de problemas

- Verifique se a chave da API está configurada corretamente; nunca envie segredos ao repositório.
- Confira se o nome do modelo ou da implantação corresponde ao provedor utilizado.
- Defina tempos limite finitos e trate erros de rede/API em produção.
- Evite repetir erros que não sejam transitórios; limite as tentativas e respeite os limites do provedor.
- Use um modelo compatível com sua conta e implantação. O nome usado neste exemplo é ilustrativo e pode precisar ser alterado.
