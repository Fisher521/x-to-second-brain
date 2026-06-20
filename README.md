# x-to-second-brain

**Turn your X bookmarks into tasks, content drafts, or permanent knowledge — automatically.**

---

## The problem

You save things on X. They sit in a bookmark list you never open again. The content was good enough to save, but there was no step after saving — no classification, no routing, no action. This tool adds that missing step: it reads your saved items, decides what each one is, and puts it somewhere useful.

## How it works

```
X bookmark
    ↓
Capture layer  (Burn 451 / Readwise / anything with an MCP server)
    ↓
Claude Code reads via MCP
    ↓
Classification: TASK / CONTENT / VAULT
    ↓
Context-aware verification  (checks your existing vault, drafts, task queue)
    ↓
Route to your tools  (swap in whatever you already use)
```

**Step by step:**

1. You save a bookmark on X as usual
2. Your capture layer holds it in a triage window
3. You run this Claude Code workflow (or schedule it)
4. Claude reads each item via MCP and classifies it as TASK, CONTENT, or VAULT
5. The verification step checks your **current state** before routing:
   - Already have 3+ vault entries on this topic? → upgrades to CONTENT (you have enough foundation to write about it)
   - Similar task already open in your task tool? → skips to avoid duplicates
   - Draft already exists in Notion / Obsidian? → appends instead of creating a new one
6. Item is routed to the right destination

This context-aware verification is what separates an *executable* second brain from a bucket.

---

## What you need

This tool is a framework. Every layer is swappable.

| Layer | Reference implementation | Alternatives |
|-------|--------------------------|--------------|
| Capture | Burn 451 (`npx burn-mcp-server`) | Readwise Reader (Readwise MCP) |
| TASK destination | Linear (Linear MCP) | Todoist, Things 3, Obsidian Tasks |
| CONTENT destination | Notion (Notion MCP) | Obsidian `/drafts/`, Bear, local markdown |
| VAULT destination | Burn Vault | Obsidian `/vault/`, Roam, Logseq |
| Runner | Claude Code | Any LLM that supports MCP |

**Obsidian users:** Obsidian can handle CONTENT and VAULT simultaneously. Use `/drafts/` for content queue and `/vault/` for permanent knowledge. No Notion or Burn Vault required — just the Obsidian community MCP server.

You don't need all layers on day one. Start with capture + one destination and extend from there.

---

## Quick start

1. Clone this repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/x-to-second-brain
   cd x-to-second-brain
   ```

2. Copy the MCP config template and fill in your tokens:
   ```bash
   cp mcp-config-template.json .claude.json
   # Edit .claude.json — replace all YOUR_*_HERE placeholders
   ```

3. Get your Burn MCP token from your Burn 451 account settings page.

4. Open Claude Code in this directory:
   ```bash
   claude
   ```

5. Run the workflow:
   ```
   /run-workflow
   ```
   Or just tell Claude: "Read my Burn flame and classify + route everything in there."

6. Review the log in `logs/` after each run. Classification is ~85% accurate — a quick human review is recommended before the routing becomes fully trusted.

---

## Files in this repo

| File | Purpose |
|------|---------|
| `README.md` | This file |
| `CLAUDE.md` | Operating instructions Claude Code reads when running the workflow |
| `classification-prompt.md` | Reusable classification prompt (works with any LLM) |
| `mcp-config-template.json` | MCP server configuration template |
| `example/example-run.md` | A realistic example of one workflow run |
| `.gitignore` | Keeps your real tokens out of git |

---

## Loop Engineering

This tool is built on Loop Engineering — the idea that every system should have a feedback mechanism that makes it better over time. In this workflow, the "loop" is: save → classify → route → use → notice what got misclassified → improve the classification rules. The `CLAUDE.md` file is the main place to tune this. If VAULT items keep becoming content drafts, update the tiebreaker rule. If TASK classification is too aggressive, tighten the definition. The system improves as you use it.

---

## Limitations

- **Classification accuracy is ~85%.** Low-confidence items (marked `confidence: low`) should always get a human review before routing.
- **Burn 451 free tier has limits** on vault size and triage window. Check current limits at [burn451.cloud](https://burn451.cloud?ref=x-to-second-brain).
- **MCP server availability** — `burn-mcp-server` is a third-party package. If the package name changes or goes unmaintained, check the Burn 451 docs for the current install command.
- **This is not a fully automated pipeline.** It is a Claude Code workflow — it runs when you run it. Scheduling requires something like a launchd plist or cron job on your machine.
- **Notion routing creates drafts, not finished content.** You still have to write the thing.

---

## Related

- [Burn 451](https://burn451.cloud?ref=x-to-second-brain) — the capture layer this workflow is built on
- [burn-mcp-server](https://www.npmjs.com/package/burn-mcp-server) — the MCP package that connects Claude Code to Burn
- [Readwise MCP](https://github.com/readwiseio/readwise-mcp) — alternative if you use Readwise Reader
