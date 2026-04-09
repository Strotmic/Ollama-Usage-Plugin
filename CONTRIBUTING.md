# Contributing

Contributions are welcome. Here's how to get started.

## What can I contribute?

- New skills (e.g., pull a model, generate with options, multi-turn chat)
- Improvements to existing skill instructions or error handling
- Bug reports and fixes
- Documentation improvements

## Adding a new skill

1. Create a directory under `skills/your-skill-name/`
2. Add a `SKILL.md` with the frontmatter (`name`, `description`, `tools`) and the skill instructions
3. If the skill needs reference material, add a `references/` subdirectory
4. Update `README.md` with a short description and example phrases

### SKILL.md frontmatter

```yaml
---
name: your-skill-name
description: >
  One or two sentences describing when Claude should invoke this skill.
  Include example trigger phrases the user might say.
tools:
  - Bash
---
```

## Improving an existing skill

Edit the relevant `SKILL.md` directly. Focus on:
- Clearer step-by-step instructions
- Better error handling guidance
- Additional example phrases that trigger the skill

## Reporting issues

Open a GitHub issue with:
- What you said to Claude
- What happened
- What you expected to happen
- Your OS, Ollama version, and which models you have pulled

## Pull requests

- Keep PRs focused — one skill or fix per PR
- Test your changes by installing the plugin locally (`claude plugin install .`) and trying the skill
- No need for tests or CI — this is prompt-based, so a manual smoke test is enough
