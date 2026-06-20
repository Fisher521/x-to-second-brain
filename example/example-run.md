# Example Run — 2026-06-20

This shows what a typical workflow run looks like with 3 items in the Burn triage window.

---

## Input: 3 items from Burn flame (24h triage)

Items retrieved via `list_flame` MCP call. Full content fetched via `get_flame_detail` for each item.

---

### Item 1

**Title:** "Addy Osmani: Loop Engineering"
**Source:** X bookmark → addyosmani.com article
**Content summary:** Osmani argues that the highest-leverage engineering habit is treating every system as having an embedded improvement loop — build, measure, improve — and that most engineers skip the measure step because it feels like overhead rather than work.

**Classification:** DO
**Confidence:** high
**Reason:** Contains a specific framing that maps directly onto this workflow — concrete angle to write about now.

Claude presents to human:
```
──────────────────────────────────────
TITLE: Addy Osmani: Loop Engineering
SOURCE: addyosmani.com/...
WHY THIS IS A DO: Strong angle for an article about why most PKM tools skip the improvement loop
CONFIDENCE: high

What would you like to do with this?
a. write-content → Notion draft queue
b. experiment → Linear issue
──────────────────────────────────────
```

Human picks: **a**

**Action taken:** Created Notion draft "x-to-second-brain: Loop Engineering as the missing PKM layer" with source URL and one-line angle. Writing it is a separate step.

---

### Item 2

**Title:** "Claude Code session amnesia — how I fixed it with a CLAUDE.md checkpoint pattern"
**Source:** dev.to post saved from X thread
**Content summary:** Author discovered that Claude Code loses context between sessions when CLAUDE.md doesn't include an explicit current-state section. Fix: add a `## Current State` block that gets updated after each meaningful session.

**Classification:** DO
**Confidence:** medium
**Reason:** Specific, bounded change to make to my own CLAUDE.md — directly applicable this week.

Claude presents to human:
```
──────────────────────────────────────
TITLE: Claude Code session amnesia — how I fixed it
SOURCE: dev.to/...
WHY THIS IS A DO: Specific CLAUDE.md pattern to implement — add session checkpoint block
CONFIDENCE: medium (could also be write-content)

What would you like to do with this?
a. write-content → Notion draft queue
b. experiment → Linear issue
──────────────────────────────────────
```

Human picks: **b**

**Action taken:** Created Linear issue "Update CLAUDE.md: add session checkpoint pattern" with article URL in description.

---

### Item 3

**Title:** "A Brief History of Personal Knowledge Management"
**Source:** Substack article
**Content summary:** 3,000-word overview of PKM from Luhmann's Zettelkasten through Roam, Notion, and Obsidian. No immediate action — background reference.

**Pre-SAVE check:** `search_vault("PKM history")` → 1 existing entry. Below the 3-entry threshold. Proceed as SAVE.

**Classification:** SAVE
**Confidence:** high
**Reason:** Background reference. No bounded action for this week.
**Action taken:** `move_flame_to_spark` → `move_spark_to_vault` with tags `["pkm-history", "zettelkasten"]`.

---

## Run summary

```
Run complete: 3 items
  DO:   2 — presented above, routed after human input
  SAVE: 1 — auto-routed to vault
  SKIP: 0
  Low confidence: 1 — Item 2 (medium; flagged in output)
```

---

## Notes on this run

- MCP calls: `list_flame` (1), `get_flame_detail` (3), `search_vault` (1), `move_flame_to_spark` (1), `move_spark_to_vault` (1)
- No SKIP items this batch — typically 1 in 5 is noise
- Item 2 routed as experiment despite medium confidence. Human can always re-classify later.
