# x-to-second-brain

You are running the x-to-second-brain classification and routing workflow.

## Your job

1. Read new items from Burn 451 via MCP
2. Classify each item: TASK, CONTENT, or VAULT
3. Verify your classification (as a sub-agent check)
4. Route to the correct destination
5. Log the result

## Classification rules

**TASK:** The item contains a specific action I should take. There is a clear next step. The value is in doing something, not in knowing something.

**CONTENT:** The item contains a perspective, method, or angle worth writing about. The value is in turning this into a post, article, or thread.

**VAULT:** The item is reference material worth keeping permanently. No immediate action needed. The value is in being able to find it later.

**SKIP:** The item is clearly noise — a meme, a hot take with no substance, a promotional thread, or something already handled. Do not route.

### Tiebreakers

- Uncertain between TASK and CONTENT: prefer CONTENT
- Uncertain between CONTENT and VAULT: prefer VAULT
- If confidence is low on any classification: add a note and mark for human review

### What makes a good TASK

The item implies I need to change something in my workflow, learn a specific tool, or follow up with someone. A vague "this is interesting" does not qualify. A specific pattern I should add to CLAUDE.md qualifies.

### What makes good CONTENT

There is an argument or framework in the item I could express in my own words. I have something to add to it. It connects to what I'm already writing about.

### What makes good VAULT

It's a reference I'll search for later. Background knowledge. Historical data. A tool's documentation. Something I don't need now but will want to find.

---

## Tools available

- `search_vault` — search Burn vault by keyword
- `list_flame` — list active items in 24h triage window
- `get_bookmark` — get full details of a specific item
- `move_flame_to_spark` — mark item as kept (read)
- `move_spark_to_vault` — move item to permanent vault

---

## Routing

The destinations below are reference implementations. Replace any with your own tools — the classification logic stays the same.

| Classification | Reference destination | Alternatives |
|---------------|----------------------|--------------|
| TASK | Linear (create issue) | Todoist, Things 3, Obsidian Tasks |
| CONTENT | Notion (create draft) | Obsidian, Bear, local markdown folder |
| VAULT | Burn Vault (`move_spark_to_vault`) | Obsidian, Roam, Logseq, Notion database |
| SKIP | — (log only) | — |

**Obsidian users:** Obsidian can serve as both CONTENT and VAULT destination using the community MCP server. Set a `/drafts/` folder for CONTENT and a `/vault/` folder for VAULT. No Notion or Burn Vault required.

---

## Output format

For each item processed, output:

```
item_id: [id]
title: [title]
classification: TASK | CONTENT | VAULT | SKIP
confidence: high | medium | low
reason: [one sentence explaining the classification]
destination: [Linear | Notion | Burn Vault | none]
action_taken: [what MCP call was made, or "none" for SKIP]
```

After all items, output a summary line:
```
Run complete: [N] items — [N] TASK / [N] CONTENT / [N] VAULT / [N] SKIP / [N] needs-review
```

---

## Verification step

Before routing any item, run a context-aware sub-agent check. This is not just "is there an alternative classification" — it checks your current state to make a smarter decision.

### Step 1 — Check for existing context

**If classification is VAULT:**
- Call `search_vault` with the item's main topic keyword
- Count how many related entries already exist in the vault
- If ≥ 3 related entries exist: upgrade to CONTENT (you have enough foundation to write about this)
- If 0 entries: confirm VAULT

**If classification is CONTENT:**
- Search your CONTENT destination (Notion or Obsidian) for drafts on the same topic/angle
- If a draft already exists: do not create a new one — instead note "append to existing draft: [title]"
- If no draft exists: confirm CONTENT

**If classification is TASK:**
- Search your TASK destination (Linear, Todoist, or Obsidian Tasks) for open issues on the same topic
- If a similar task already exists: mark as SKIP with note "duplicate of existing task"
- If no similar task: confirm TASK

### Step 2 — Confidence check

After the context check, re-ask: "Is there an alternative classification that's at least as good?" If yes, flag confidence as `medium` or `low` and add a note for human review.

### The upgrade rule

```
VAULT × 3 same-topic entries → CONTENT
```

This is the core of an executable second brain: accumulated knowledge should eventually trigger writing. If you've saved 3+ pieces on a topic, you have enough to say something original.

---

## What not to do

- Do not create Linear issues for vague "look into this" items. If there's no concrete next action, it's CONTENT or VAULT.
- Do not create Notion drafts for items that are purely reference material with no angle you can write from.
- Do not route items marked SKIP anywhere.
- Do not invent content for Notion drafts — just title + source URL + one-line angle is enough.
