# Ollama Bridge

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Plugin](https://img.shields.io/badge/Claude-Plugin-orange)](https://claude.ai/code)

Use Claude as the architect while delegating tasks to a local Ollama instance.

Claude handles the high-level thinking — planning, structure, integration, and review. Ollama handles the grunt work — generating boilerplate, transforming text, writing variants, running sub-tasks fast and locally.

## Installation

```bash
claude plugin install https://github.com/Strotmic/Ollama-Usage-Plugin
```

Or install from a local clone:

```bash
git clone https://github.com/Strotmic/Ollama-Usage-Plugin
claude plugin install ./Ollama-Usage-Plugin
```

## Prerequisites

- [Ollama](https://ollama.ai) installed and running (`ollama serve`)
- At least one model pulled locally (e.g., `ollama pull llama3:latest`)

## Skills

### Query Ollama

Send any prompt directly to a local Ollama model.

> "Ask Ollama to explain this error message"
> "Query ollama: what's the difference between async and defer?"
> "Run this through ollama using mistral"

### List Models

See all models you have installed locally.

> "What Ollama models do I have?"
> "Show me my available models"
> "Which models are installed?"

### Delegate to Ollama

Claude breaks down a task, crafts a precise prompt, delegates the sub-task to Ollama, and integrates the result. The default model is `llama3:latest`.

> "Delegate the boilerplate code writing to Ollama"
> "Have Ollama handle the JSON transformation"
> "Let Ollama write the test cases — you handle the design"
> "Offload the summarization to Ollama"

## Default model

`llama3:latest` — change by saying "use mistral for this" or "delegate to phi3".

## How it works

Ollama runs a local REST API at `http://localhost:11434`. This plugin calls that API using `curl` — no network access, no API keys, everything stays on your machine.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
