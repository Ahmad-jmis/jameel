---
name: claude-api-patterns
description: Production patterns for the Anthropic SDK — prompt caching, tool use, streaming, extended thinking, and batch processing. Use when building applications with the Claude API, integrating Claude into a codebase, optimizing API costs, or implementing tool/function calling.
---

# Claude API Patterns

## Core Client Setup

Always instantiate once and reuse:

```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from env
```

## Model Selection

| Task | Model | Why |
|------|-------|-----|
| Architecture, security, complex reasoning | `claude-opus-4-7` | Highest capability |
| Feature development, debugging | `claude-sonnet-4-6` | Best balance |
| Fast ops, classification, simple tasks | `claude-haiku-4-5-20251001` | Speed + cost |

## Prompt Caching (Always Use)

Cache any content that repeats across requests — system prompts, large documents, few-shot examples. Reduces cost by ~90% on cached tokens.

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=2048,
    system=[
        {
            "type": "text",
            "text": "Your long system prompt (>1024 tokens to qualify)...",
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=[{"role": "user", "content": user_input}]
)

# Check cache hit in response
usage = response.usage
print(f"Cache read: {usage.cache_read_input_tokens}")
print(f"Cache write: {usage.cache_creation_input_tokens}")
```

Cache large documents too:

```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": large_document,
                "cache_control": {"type": "ephemeral"}
            },
            {
                "type": "text",
                "text": "Now answer: " + question
            }
        ]
    }
]
```

## Tool Use (Function Calling)

Define tools with JSON Schema, Claude calls them when needed:

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City name"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["location"]
        }
    }
]

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}]
)

# Handle tool call
if response.stop_reason == "tool_use":
    for block in response.content:
        if block.type == "tool_use":
            result = call_your_function(block.name, block.input)
            # Continue the conversation with the tool result
```

## Streaming

For long responses or real-time UX:

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=2048,
    messages=[{"role": "user", "content": prompt}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Extended Thinking (Opus)

For complex reasoning problems — Claude shows its work:

```python
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000  # tokens Claude can use to think
    },
    messages=[{"role": "user", "content": complex_problem}]
)

for block in response.content:
    if block.type == "thinking":
        print("Reasoning:", block.thinking)
    elif block.type == "text":
        print("Answer:", block.text)
```

## Batch API (Async, 50% cheaper)

For offline workloads — process up to 100k requests asynchronously:

```python
batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": f"request-{i}",
            "params": {
                "model": "claude-haiku-4-5-20251001",
                "max_tokens": 512,
                "messages": [{"role": "user", "content": prompt}]
            }
        }
        for i, prompt in enumerate(prompts)
    ]
)

# Poll until done (or use webhooks)
import time
while batch.processing_status == "in_progress":
    time.sleep(60)
    batch = client.messages.batches.retrieve(batch.id)

# Get results
for result in client.messages.batches.results(batch.id):
    print(result.custom_id, result.result.message.content)
```

## Error Handling

```python
from anthropic import APIError, RateLimitError, APITimeoutError
import time

def call_with_retry(client, **kwargs, max_retries=3):
    for attempt in range(max_retries):
        try:
            return client.messages.create(**kwargs)
        except RateLimitError:
            wait = 2 ** attempt
            time.sleep(wait)
        except APITimeoutError:
            if attempt == max_retries - 1:
                raise
    raise RuntimeError("Max retries exceeded")
```

## Cost Optimization Checklist

- [ ] Prompt caching on all system prompts > 1024 tokens
- [ ] Prompt caching on repeated large documents
- [ ] Use Haiku for classification, routing, and simple extraction
- [ ] Use Batch API for any offline/async workload
- [ ] Set `max_tokens` as tight as possible for the task
- [ ] Cache few-shot examples when they repeat across requests
