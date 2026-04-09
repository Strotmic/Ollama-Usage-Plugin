# Delegation Patterns & Prompt Templates

A collection of ready-to-use prompt structures for common delegation scenarios.

---

## Pattern 1: Code generation from spec

Use when: Claude has designed the interface/structure and needs the implementation written.

```
You are an expert software developer.

Context:
- Language: [Python/TypeScript/etc.]
- Framework: [if applicable]
- Function signature: [exact signature]
- What it should do: [clear description]
- Input/output examples: [examples]

Task: Write the implementation only. No explanation, no markdown, just the code.

Requirements:
- [specific requirement 1]
- [specific requirement 2]
```

---

## Pattern 2: Text transformation

Use when: Claude has identified a transformation to apply but it's mechanical.

```
Transform the following [input type] into [output type].

Rules:
- [rule 1]
- [rule 2]

Input:
[paste the input]

Output only the transformed result. No explanation.
```

---

## Pattern 3: Generate variants

Use when: The user needs multiple options (subject lines, function names, test cases, etc.).

```
Generate [N] [things] for the following:

Context: [what it's for]
Constraints: [length, tone, style, etc.]
Examples of good ones: [if available]

Output as a numbered list. No explanation.
```

---

## Pattern 4: Summarization

Use when: Claude has processed a document and needs a summary written for a specific audience.

```
Summarize the following content for [audience type].

Target length: [e.g., 3 bullet points / 1 paragraph / 100 words]
Tone: [formal / casual / technical]
Focus on: [specific aspect if relevant]

Content:
[paste content]

Output only the summary.
```

---

## Pattern 5: Structured data extraction

Use when: Claude needs to pull structured data from unstructured text.

```
Extract the following fields from the text below and return as JSON.

Fields to extract:
- field_name: description of what it is
- field_name: description

If a field is not found, use null.

Text:
[paste text]

Output only valid JSON. No explanation.
```

---

## Pattern 6: Code review / critique

Use when: Claude wants a second opinion on generated code before showing the user.

```
Review the following [language] code and identify:
1. Bugs or logic errors
2. Performance issues
3. Style/convention violations for [language]

Code:
[paste code]

Format your response as:
BUGS: [list or "none"]
PERFORMANCE: [list or "none"]
STYLE: [list or "none"]
```

---

## Tips for better delegation prompts

- **Be explicit about output format.** "Output only JSON" or "respond with code only, no explanation" dramatically improves usability.
- **Include all context inline.** Ollama doesn't see the conversation history — paste everything it needs.
- **Set constraints.** Specify length, language, style, or tone to avoid wildly off-target responses.
- **Use system prompts for role-setting.** If using the `/api/chat` endpoint, set a system message like "You are a senior Python developer" to prime the model.
- **Short prompts for small models.** phi3 and similar lightweight models perform better with focused, short prompts.
