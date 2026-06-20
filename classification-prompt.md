# Classification Prompt

Use this prompt with any LLM to classify a saved article or bookmark. It is deliberately LLM-agnostic — it works with Claude, GPT-4, Gemini, or any instruction-following model.

This is the same logic used in the CLAUDE.md workflow, extracted so you can use it outside Claude Code (e.g. in a script, an Obsidian plugin, or a custom automation).

---

## Prompt

```
You are classifying a saved article to route it into the right workflow.

Article title: {title}
Article summary or content: {content}
Source: {source}
Saved on: {date}

Classify this as exactly one of:

TASK — There is a specific action to take based on this. A clear next step exists. The value is in doing something, not in knowing something.

CONTENT — This contains a perspective, method, or angle worth turning into an article, post, or thread. I have something to add to it.

VAULT — This is reference knowledge worth keeping permanently. No immediate action. The value is in being able to find it later.

SKIP — This is not useful. It's noise, a hot take with no substance, or already handled. Do not route.

Tiebreakers:
- Uncertain between TASK and CONTENT: prefer CONTENT
- Uncertain between CONTENT and VAULT: prefer VAULT

Output this exact format, nothing else:

classification: [TASK|CONTENT|VAULT|SKIP]
confidence: [high|medium|low]
reason: [one sentence, specific to the content — do not write generic phrases like "this is interesting"]
suggested_action: [one concrete next step, e.g. "Create Linear issue: add session memory pattern to CLAUDE.md" or "Draft post: why most PKM tools skip the routing step"]
```

---

## Notes on using this prompt

**On `{content}`:** You don't need the full article. The first 500 words, or a summary, is enough. If you only have a title and URL, include both and note that content is unavailable — the LLM will lower its confidence accordingly.

**On `confidence`:** Treat `low` confidence items as requiring human review before acting. Do not auto-route them.

**On `suggested_action`:** This is the most important output field. A good suggested action is specific enough that you can act on it immediately without re-reading the article. If the LLM writes something vague like "read this later," the classification is probably wrong.

**On batch processing:** If you're classifying more than 10 items at once, split into batches of 5. Large batches cause the model to anchor on early items when classifying later ones.

---

## Example output

```
classification: CONTENT
confidence: high
reason: The article presents a specific framework (Loop Engineering) that maps directly onto the build-measure-improve cycle I'm already writing about.
suggested_action: Draft post: "Loop Engineering is the missing layer in most second-brain setups" — use the three-step loop diagram as the hook
```

---

## Variables reference

| Variable | What to put here |
|----------|-----------------|
| `{title}` | The article or bookmark title |
| `{content}` | Full text, summary, or first 500 words |
| `{source}` | URL, platform name, or author handle |
| `{date}` | When you saved it (ISO format preferred: `2026-06-20`) |
