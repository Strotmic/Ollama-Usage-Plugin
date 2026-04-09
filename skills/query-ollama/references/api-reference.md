# Ollama API Reference

Base URL: `http://localhost:11434`

## Generate endpoint

`POST /api/generate`

**Request body:**

```json
{
  "model": "llama3:latest",
  "prompt": "Your prompt here",
  "stream": false,
  "options": {
    "temperature": 0.7,
    "num_predict": 512
  }
}
```

**Key fields:**

| Field | Type | Description |
|-------|------|-------------|
| `model` | string | Required. Model name (e.g. `llama3:latest`, `mistral`, `phi3`) |
| `prompt` | string | Required. The input prompt |
| `stream` | boolean | Set `false` to get complete response at once |
| `system` | string | Optional system prompt to set context/persona |
| `options.temperature` | float | 0.0 (deterministic) to 2.0 (creative). Default: 0.8 |
| `options.num_predict` | int | Max tokens to generate. -1 for unlimited |
| `options.top_p` | float | Nucleus sampling. Default: 0.9 |
| `context` | array | Token array from a previous response for multi-turn conversation |

**Response:**

```json
{
  "model": "llama3:latest",
  "created_at": "2024-01-01T00:00:00Z",
  "response": "The model's response text",
  "done": true,
  "total_duration": 1234567890,
  "prompt_eval_count": 12,
  "eval_count": 128
}
```

## Chat endpoint (multi-turn)

`POST /api/chat`

Use this when you need to maintain conversation history:

```json
{
  "model": "llama3:latest",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ],
  "stream": false
}
```

## List models

`GET /api/tags`

Returns all locally available models.

## Show model info

`POST /api/show`

```json
{"name": "llama3:latest"}
```

Returns model metadata, parameter size, quantization level, etc.

## Pull a model

`POST /api/pull`

```json
{"name": "llama3:latest", "stream": false}
```

Downloads a model from the Ollama library.
