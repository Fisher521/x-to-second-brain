# Classification Prompt

Use this prompt with any LLM to classify a saved article or bookmark using the DO / SAVE / SKIP model. It is LLM-agnostic — it works with Claude, GPT-4, Gemini, or any instruction-following model.

This is the same DO/SAVE/SKIP logic used in `CLAUDE.md`, extracted for use outside Claude Code (e.g. in a script, an n8n workflow, or a custom automation).

---

## Prompt

```
You are triaging a saved article. Classify it as DO, SAVE, or SKIP.

Article title: {title}
Article content or summary: {content}
Source: {source}
Saved on: {date}

Definitions:

DO — All three must be true:
  1. There is a concrete next step (specific enough to put on a task list today)
  2. It is personally relevant to the user's current work or goals
  3. It is bounded — something that could realistically be done this week

SAVE — Worth keeping for reference, ideas, or future use. No clear, bounded action right now.
  Default to SAVE when uncertain between DO and SAVE.

SKIP — Noise. Promotional, shallow, a hot take with no substance, or already known well.

Output this exact format, nothing else:

classification: [DO|SAVE|SKIP]
confidence: [high|medium|low]
reason: [one sentence, specific to the content — not generic phrases like "this is interesting"]
if DO, suggested_action: [one concrete next step specific enough to act on today]
```

---

## Notes on using this prompt

**On `{content}`:** The first 500 words is enough. If you only have a title and URL, include both and note that content is unavailable — confidence will be lower.

**On `confidence: low`:** Do not auto-route low-confidence items. Flag them for human review.

**On `suggested_action`:** Only relevant for DO. Should be specific enough to act on without re-reading the article. If the LLM writes something vague like "look into this," the DO classification is probably wrong — reclassify as SAVE.

**On batch processing:** Split batches of more than 10 items into groups of 5. Large batches cause anchoring bias.

---

## Example output (DO)

```
classification: DO
confidence: high
reason: The article describes a specific CLAUDE.md pattern for session memory that directly applies to my current setup.
if DO, suggested_action: Add the "persistent context" pattern from this article to my CLAUDE.md under Session Continuity
```

## Example output (SAVE)

```
classification: SAVE
confidence: high
reason: Useful PKM framework reference, but no specific action for current projects.
if DO, suggested_action: n/a
```

---

## Variables reference

| Variable | What to put here |
|----------|-----------------|
| `{title}` | Article or bookmark title |
| `{content}` | Full text, summary, or first 500 words |
| `{source}` | URL, platform name, or author handle |
| `{date}` | When it was saved (ISO format: `2026-06-20`) |
