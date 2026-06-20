# Example Run — 2026-06-20

This shows what a typical workflow run looks like with 3 items in the Burn triage window.

---

## Input: 3 items from Burn flame (24h triage)

Items retrieved via `list_flame` MCP call. 3 items pending.

---

### Item 1

**Title:** "Addy Osmani: Loop Engineering"
**Source:** X bookmark → addyosmani.com article
**Content summary:** Osmani argues that the highest-leverage engineering habit is treating every system as having an embedded improvement loop — build, measure, improve — and that most engineers skip the measure step because it feels like overhead rather than work. The article includes a diagram of the loop and several examples from Chrome team workflows.

**Classification:** CONTENT
**Confidence:** high
**Reason:** The Loop Engineering framing maps directly onto the x-to-second-brain architecture — the "classify, route, improve the rules" cycle is the same loop. High angle value.
**Destination:** Notion
**Action taken:** Created Notion draft page "x-to-second-brain: Loop Engineering as the missing PKM layer" in content-queue database. Added 3 extracted quotes and source URL. Page ID: notion://drafts/abc123

---

### Item 2

**Title:** "Claude Code session amnesia — how I fixed it with a CLAUDE.md checkpoint pattern"
**Source:** dev.to post saved from X thread
**Content summary:** Author discovered that Claude Code loses context between sessions when CLAUDE.md doesn't include an explicit "current state" section. Fix: add a ## Current State block at the top of CLAUDE.md that gets updated after each meaningful session. Includes a before/after example.

**Classification:** TASK
**Confidence:** medium
**Reason:** Contains a specific CLAUDE.md pattern that could improve this workflow — the checkpoint block is directly applicable. Classified TASK over CONTENT because the action is "implement this" not "write about this."
**Destination:** Linear
**Action taken:** Created Linear issue "Update CLAUDE.md: add session checkpoint pattern from dev.to article" with article URL in description and label `workflow-improvement`. Issue ID: LIN-847

*Note: confidence is medium because this could also be CONTENT (a post about session memory patterns). Leaving it as TASK because the immediate action value is higher.*

---

### Item 3

**Title:** "A Brief History of Personal Knowledge Management"
**Source:** Substack article (by Anne-Laure Le Cunff)
**Content summary:** A 3,000-word overview of PKM from Luhmann's Zettelkasten (1950s) through Roam, Notion, and Obsidian. Covers the shift from hierarchical filing to networked notes, the "tools for thought" movement, and why most PKM systems fail at the retrieval step rather than the capture step.

**Classification:** VAULT
**Confidence:** high
**Reason:** Background reference on the PKM landscape. No immediate action. Will be useful when writing about where x-to-second-brain fits in the PKM space.
**Destination:** Burn Vault
**Action taken:** Called `move_spark_to_vault` with tags `["pkm-history", "zettelkasten", "tools-for-thought"]`. Item now in vault.

---

## Run summary

```
Run complete: 3 items — 1 TASK / 1 CONTENT / 1 VAULT / 0 SKIP / 1 needs-review
```

One item (Item 2) flagged for review due to medium confidence. Routed as TASK but could be revisited as CONTENT if the post angle is more valuable than the workflow improvement.

---

## Notes on this run

- Total time: ~45 seconds
- MCP calls made: `list_flame` (1), `get_bookmark` (3), `move_spark_to_vault` (1), Linear create (1), Notion create (1)
- No SKIP items this batch — unusual, typically 1 in 5 items is noise
- The CONTENT draft created in Notion is a stub (title + source + angle). Writing it is a separate step.
