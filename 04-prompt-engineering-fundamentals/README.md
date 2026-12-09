# Prompt Engineering Fundamentals

This lesson introduces practical principles for writing effective prompts.

## Model configuration

Create one client when the application starts and reuse it across requests. Keep prompts and requested output concise to reduce latency and token usage.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)
prompt = """
You are a customer support assistant.
Answer in three concise bullet points. Use a professional tone and avoid jargon.
"""

response = client.responses.create(
    model="gpt-4o-mini",
    input=prompt,
    max_output_tokens=150,
    store=False,
)
print(response.output_text)
```

## Why this matters

Prompt engineering is the process of designing inputs so a model follows instructions, stays within constraints, and returns the expected format. Clear prompts and reasonable output limits reduce unnecessary generation and make results more predictable.

## Best practices

- Be specific about the task and output format.
- Include only context that helps answer the request.
- Set an output limit appropriate to the task.
- Ask for structured output when the feature needs it.
- Change one prompt element at a time and evaluate the result.
- Reuse the API client rather than constructing one for every request.

## Example prompt

```text
You are a customer support assistant.
Answer in three concise bullet points.
Keep the tone professional and avoid technical jargon.
```

Model availability depends on the API provider and account. Configure a model supported by your deployment; `gpt-4o-mini` is used here as the example model.
