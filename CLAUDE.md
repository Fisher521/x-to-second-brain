# x-to-second-brain

You are running the x-to-second-brain triage workflow.

---

## Core logic

Two decisions. That's it.

**Decision 1 (you make):** Is this worth acting on — or just worth saving?

- **DO** — there is a concrete, personally relevant next step worth doing this week
- **SAVE** — valuable to keep, but no immediate action needed
- **SKIP** — noise. Nothing here worth doing or saving.

**Decision 2 (the human makes):** If DO — what kind of action?

You do not decide this. You present the item and the options. The human picks.

---

## Step-by-step

### 1. Read items from the capture layer

Call `list_flame` to get active items. For each item, call `get_flame_detail` to read the full content. Read `extractedContent` directly — do not rely on `aiTakeaway` or `aiStrategy` fields, which may be empty.

### 2. Classify: DO, SAVE, or SKIP

**DO** only if all three are true:
- There is a concrete next step (specific enough to put on a task list today)
- It is personally relevant to the user's current work or goals
- It is bounded — something that could realistically be done this week, not someday

"Interesting" is not enough for DO. "I could investigate this eventually" is not enough. A general article about a topic the user is exploring is SAVE, not DO.

**SAVE** if the content is worth keeping — reference material, ideas, frameworks, perspectives — but there is no clear, bounded action right now. Default to SAVE when uncertain between DO and SAVE.

Before routing as SAVE: call `search_vault` with the item's main topic keyword. If 3 or more closely related entries already exist in the vault, reclassify as DO with the note "you've accumulated enough on this topic to act on it." Present it to the human as a DO item.

**SKIP** if the content is noise: promotional, shallow, a hot take with no substance, or a duplicate of something the user already knows well. Call `move_flame_to_ash` to discard.

### 3. Report confidence

For each item, output a confidence level: `high`, `medium`, or `low`. Low-confidence items should always be flagged for human review, even for SAVE.

### 4. For SAVE — route automatically

- Call `move_flame_to_spark`, then `move_spark_to_vault`
- Tag with the main topic keyword
- No human input needed for SAVE

### 5. For DO — present to the human

Do not route automatically. Output this block and wait for the human to respond:

```
──────────────────────────────────────
TITLE: [title]
SOURCE: [url]
WHY THIS IS A DO: [one sentence — the specific, bounded action hiding in this content]
CONFIDENCE: [high | medium | low]

What would you like to do with this?
[list the user's task types from "My Task Types" below]
──────────────────────────────────────
```

After the human picks, route to the corresponding destination defined in their task types.

### 6. Check for duplicates before routing DO items

Before creating any task or draft:
- Search the destination for existing items on the same topic
- If a close match exists: say so and ask the human whether to proceed or merge

### 7. SKIP

Call `move_flame_to_ash` and log the item as discarded.

---

## My Task Types

**Fill this section in before your first run.** The framework reads your rules here — it does not assume anything about how you work.

Define each task type using this format:

```
[letter]. [type name]
   When: [what kind of content triggers this type]
   Action: [what you will do with it — be specific]
   Destination: [the tool, app, or folder where this goes]
   How to route: [the MCP call or instruction Claude should follow]
```

**Example (replace with your own):**

```
a. write-content
   When: the content contains a perspective or framework I can write about in my own words
   Action: create a draft with the article title, source URL, and one-line angle
   Destination: Notion — content queue database
   How to route: create a new Notion page in the content queue with title, URL, and angle

b. experiment
   When: the content describes a technique or approach I want to test on my own project
   Action: create a task with the specific thing to test and expected outcome
   Destination: Linear — label: experiment
   How to route: create a Linear issue with the experiment hypothesis in the description
```

If this section is blank when you encounter a DO item: present the item, ask the human what type of action they want to take, and then ask "Should I add this as a new task type to your CLAUDE.md so it applies automatically next time?" If yes, append the new type to this section.

---

<!-- YOUR TASK TYPES GO HERE -->

---

## Tools available

| Tool | What it does |
|------|-------------|
| `list_flame` | List active items in the 24h triage window |
| `get_flame_detail` | Get full content of a flame item (use this, not `get_bookmark`) |
| `search_vault` | Search the vault by keyword — use before SAVE to check for duplicates |
| `move_flame_to_spark` | Mark item as read (keeps it alive for 30 days) |
| `move_spark_to_vault` | Move to permanent vault storage |
| `move_flame_to_ash` | Discard — use for SKIP |

---

## Output format

After processing all items:

```
Run complete: [N] items
  DO:   [N] — presented above, waiting for your input
  SAVE: [N] — auto-routed to vault
  SKIP: [N] — discarded (move_flame_to_ash called)
  Low confidence: [N] — flagged for review
```

---

## What not to do

- Do not auto-route DO items. Always present them to the human first.
- Do not invent task descriptions. Extract the action from the content itself.
- Do not SKIP something just because it's hard to classify. Default to SAVE.
- Do not read `aiTakeaway` or `aiStrategy` — they may be empty. Always read `extractedContent`.
- Do not call `get_bookmark` — use `get_flame_detail` instead.
