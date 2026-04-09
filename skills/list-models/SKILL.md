---
name: list-models
description: >
  List all locally available Ollama models. Use when the user says "what ollama models
  do I have", "list my ollama models", "which models are available", "what models are
  installed", "show me my ollama models", or before choosing a model for delegation
  when the user hasn't specified one.
tools:
  - Bash
---

## List Available Ollama Models

Fetch and display all models currently installed locally on the Ollama instance.

### Run the API call

```bash
curl -s http://localhost:11434/api/tags | python3 -c "
import sys, json
data = json.load(sys.stdin)
models = data.get('models', [])
if not models:
    print('No models found.')
else:
    for m in models:
        name = m.get('name', 'unknown')
        size = m.get('size', 0)
        size_gb = round(size / 1e9, 1)
        modified = m.get('modified_at', '')[:10]
        print(f'{name}  ({size_gb} GB)  last modified: {modified}')
"
```

### If Ollama is not running

If the command returns a connection error, tell the user: "Ollama doesn't seem to be running. Start it with `ollama serve` in a terminal."

### Present results

Format the model list as a clean table:

| Model | Size | Last Modified |
|-------|------|---------------|
| llama3:latest | 4.7 GB | 2024-03-15 |
| mistral:latest | 4.1 GB | 2024-02-20 |

After listing:
- If the user's goal was to choose a model for a task, help them pick one based on the task type (speed vs. capability trade-offs).
- If no models are installed, suggest: `ollama pull llama3:latest` to get started.

### Model selection guidance

| Task type | Recommended model characteristics |
|-----------|----------------------------------|
| Quick summaries / simple rewrites | Smaller, faster models (phi3, llama3.2:1b) |
| Code generation / reasoning | Larger models (llama3:latest, mistral, codellama) |
| Long documents | Models with large context window |
| Creative writing | Higher temperature, medium-sized models |
