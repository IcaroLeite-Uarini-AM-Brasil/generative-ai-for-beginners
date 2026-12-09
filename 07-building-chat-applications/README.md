# Building Chat Applications

This lesson introduces chat experiences built with generative AI.

## Chatbot vs. AI-powered chat application

| Aspect | Chatbot | Chat Application |
|--------|---------|-----------------|
| Focus | Task-focused and rule-based | Context-aware and conversational |
| Architecture | Often integrated into larger systems | Can host one or more chat experiences |
| Capabilities | Limited to programmed functions | Includes generative AI and adaptive behavior |
| Interaction | Structured and specialized | Open-domain and flexible |
| Example | FAQ bot, order processing | ChatGPT, Copilot, Claude |

## Stream a response

Streaming improves perceived latency: the application can display text as it arrives instead of waiting for the entire response. Create the client once during application startup and reuse it.

```python
from openai import OpenAI

client = OpenAI(timeout=30.0, max_retries=2)

stream = client.responses.create(
    model="gpt-4o-mini",
    input=[
        {"role": "system", "content": "You are a helpful assistant. Keep answers concise."},
        {"role": "user", "content": "Help me plan a trip to Lisbon."},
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

## Design considerations

- Keep only the recent, relevant turns in the conversation; bound history to control latency and token use.
- Summarize older context when it must be retained, rather than resending an unbounded transcript.
- Handle user intent, cancellation, timeouts, rate limits, and other error states.
- Keep prompts concise and set an appropriate output-token limit.
- Use structured outputs when the feature requires them.
- Do not create a new API client for each message.
