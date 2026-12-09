# Building Text Generation Applications

This lesson shows how to build applications that generate text using language models.

## Efficient API usage

Create and reuse the client when the application starts. Keep prompts focused and set a task-appropriate output limit to avoid paying for and waiting on unnecessary generated tokens.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)
prompt = "Write a short product announcement for a new AI assistant."

response = client.responses.create(
    model="gpt-4o-mini",
    input=prompt,
    max_output_tokens=180,
    store=False,
)

print(response.output_text)
```

For interactive applications, stream output so users can begin reading before generation completes. Reuse a single client for the lifetime of the application rather than creating one per request.

## Common patterns

- Generate summaries from only the relevant source text.
- Draft emails with a suitable output limit.
- Create marketing copy with explicit length and format requirements.
- Request structured output when downstream code needs predictable fields.

## Troubleshooting

- Verify the API key is configured correctly; never commit secrets.
- Check that the model or deployment name matches the provider you are using.
- Set finite request timeouts and handle network/API errors in production.
- Avoid retrying non-transient errors; use bounded retries and respect provider rate limits.
- Use a model supported by your account and deployment. The model name in this sample is illustrative and may need to be changed for your provider.
