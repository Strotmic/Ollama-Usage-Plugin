---
name: query-ollama
description: >
  Send a prompt to a local Ollama model and return the response. Use when the user says
  "ask ollama", "query ollama", "run this through ollama", "use ollama to ...",
  "send this to ollama", or "what does ollama say about ...". Also use when the user
  wants to test a prompt against a local model without leaving the conversation.
tools:
  - Bash
---

## Query Ollama

Send a prompt to a locally running Ollama instance and return the result.

### Setup check

Before running a query, verify Ollama is running:

```bash
curl -s http://localhost:11434/api/tags > /dev/null 2>&1 && echo "running" || echo "not running"
```

If Ollama is not running, tell the user: "Ollama doesn't seem to be running. Start it with `ollama serve` in a terminal and try again."

### Determine the model

- If the user specified a model name, use it.
- Otherwise, use the default: `llama3:latest`.
- If unsure whether the model is available locally, run the list-models skill first.

### Run the query

Use `curl` to POST to Ollama's generate endpoint. Always use `"stream": false` to get a complete response in one call:

```bash
curl -s -X POST http://localhost:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<MODEL>",
    "prompt": "<PROMPT>",
    "stream": false
  }'
```

Extract the `response` field from the JSON output. You can pipe through Python for clean extraction:

```bash
curl -s -X POST http://localhost:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{"model": "<MODEL>", "prompt": "<PROMPT>", "stream": false}' \
  | python3 -c "import sys, json; data=json.load(sys.stdin); print(data.get('response', 'No response received'))"
```

### Present the result

- Display the Ollama response clearly, labelled with the model name used.
- Format: `**Ollama (model-name):** <response>`
- If the response is code, wrap it in appropriate code fences.
- If the call fails (connection refused, model not found, etc.), report the error clearly and suggest fixes.

### Error handling

| Error | Likely cause | Suggested fix |
|-------|-------------|---------------|
| `connection refused` | Ollama not running | `ollama serve` |
| `model not found` | Model not pulled | `ollama pull <model>` |
| `context deadline exceeded` | Request timeout | Try a shorter prompt or smaller model |

See `references/api-reference.md` for full API details and advanced options.
