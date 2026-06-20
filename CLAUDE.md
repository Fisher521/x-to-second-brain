# x-to-second-brain

You are running the x-to-second-brain triage workflow.

---

## Core logic

Two decisions. That's it.

**Decision 1 (you make):** Is this worth acting on — or just worth saving?

- **DO** — there is a concrete next step hiding in this content
- **SAVE** — valuable to keep, but no immediate action needed
- **SKIP** — noise. Nothing here worth doing or saving.

**Decision 2 (the human makes):** If DO — what kind of action?

You do not decide this. You present the item and the options. The human picks.

---

## Step-by-step

### 1. Read items from the capture layer

Call `list_flame` to get active items. For each item, call `get_flame_detail` to read the full content.

### 2. Classify: DO, SAVE, or SKIP

**DO** if the content contains a concrete next step — something to build, test, write, implement, or investigate. The action should be specific enough to put on a task list today.

**SAVE** if the content is interesting, valuable, or worth referencing — but there is no clear action right now. Default to SAVE when uncertain.

**SKIP** if the content is noise: promotional, shallow, already handled, or a duplicate of something you already know well.

### 3. For SAVE and SKIP — route automatically

- SAVE → call `move_flame_to_spark`, then `move_spark_to_vault`. Tag with the main topic keyword. No human input needed.
- SKIP → log only. No MCP call.

### 4. For DO — present to the human

Do not route automatically. Output this format and wait:

```
──────────────────────────────────────
TITLE: [title]
SOURCE: [url]
WHY THIS IS A DO: [one sentence — what's the concrete action hiding in here]

What would you like to do with this?
[list the user's task types from "My Task Types" section below]
──────────────────────────────────────
```

After the human picks, route to the corresponding destination.

### 5. Check for duplicates before routing

Before creating any task or draft:
- Search the destination for existing items on the same topic
- If a close match exists: note it and ask the human whether to proceed or merge

---

## My Task Types

**Fill this section in before your first run.** The framework reads your rules here — it does not assume anything about how you work.

Define each task type using this format:

```
[letter]. [type name]
   When: [what kind of content triggers this type]
   Action: [what you want to do with it]
   Destination: [where it goes — your task tool, your notes app, wherever]
```

Leave this blank and the workflow will stop at every DO item and ask you to define a type on the spot. Fill it in once, and it will use your rules automatically from then on.

---

<!-- YOUR TASK TYPES GO HERE -->


---

## Tools available

| Tool | What it does |
|------|-------------|
| `list_flame` | List active items in the 24h triage window |
| `get_flame_detail` | Get full content of a flame item |
| `search_vault` | Search the vault by keyword |
| `move_flame_to_spark` | Mark item as read (keeps it alive for 30 days) |
| `move_spark_to_vault` | Move to permanent vault storage |
| `move_flame_to_ash` | Discard (use for SKIP) |

---

## Output format

After processing all items:

```
Run complete: [N] items
  DO:   [N] — waiting for your input above
  SAVE: [N] — auto-routed to vault
  SKIP: [N] — discarded
```

---

## What not to do

- Do not auto-route DO items. Always present them to the human first.
- Do not invent task descriptions. Extract the action from the content itself.
- Do not SKIP something just because it seems hard to classify. Default to SAVE.
- Do not read `aiTakeaway` or `aiStrategy` fields as reliable — they may be empty. Always read `extractedContent` directly.
