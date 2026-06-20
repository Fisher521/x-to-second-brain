# x-to-second-brain

**Turn your X bookmarks into tasks or permanent knowledge — with one human decision per action.**

---

## The problem

You save things on X. They sit in a bookmark list you never open again. The content was good enough to save, but there was no step after saving — no classification, no routing, no action. This tool adds that missing step: it reads your saved items, filters out the ones worth acting on, and asks you to make one decision per item before routing.

## How it works

```
Capture layer  (Burn 451 / Readwise / anything with an MCP server)
    ↓
Claude reads + compresses (Skill)
    ↓
Notification connector  ← pluggable: Terminal / Telegram / Discord / Lark
    ↓
You decide (one keypress or one reply)
    ↓
Claude routes (Sub-agent)
    ↓
Your destinations  (vault / Linear / Notion / …)
```

**Step by step:**

1. You save a bookmark on X as usual
2. Your capture layer holds it in a triage window (Burn 451's Flame is 24h)
3. You run this Claude Code workflow
4. Claude reads each item and classifies it:
   - **DO** — there's a specific, bounded next step worth doing this week
   - **SAVE** — worth keeping for reference, but no action right now
   - **SKIP** — noise, discard
5. SAVE items auto-route to your vault. No decision needed.
6. For DO items, Claude presents each one with your pre-defined task types and waits. You pick. Claude routes.
7. Context check before any routing: if 3+ vault entries on the same topic already exist, Claude surfaces that item as a DO — you've accumulated enough to act on it.

The one human decision per DO item is intentional. Routing reference knowledge is automatic. Routing actions is yours.

---

## What you need

This tool is a framework. Every layer is swappable.

| Layer | Reference implementation | Alternatives |
|-------|--------------------------|--------------|
| Capture | Burn 451 (`npx burn-mcp-server`) | Readwise Reader (Readwise MCP) |
| Notification | Terminal (default) | Telegram, Discord, Lark (飞书) |
| Task destination | Linear (Linear MCP) | Todoist, Things 3, Obsidian Tasks |
| Draft destination | Notion (Notion MCP) | Obsidian `/drafts/`, Bear, local markdown |
| Vault destination | Burn Vault | Obsidian `/vault/`, Roam, Logseq |
| Runner | Claude Code | Any LLM that supports MCP |

**Obsidian users:** Obsidian can handle drafts and vault simultaneously — `/drafts/` for content queue, `/vault/` for permanent knowledge. No Notion or Burn required beyond the capture layer.

---

## Quick start

1. Clone this repo:
   ```bash
   git clone https://github.com/Fisher521/x-to-second-brain
   cd x-to-second-brain
   ```

2. Get your tokens first:
   - **Burn MCP token**: Burn 451 → Settings → MCP Server
   - **Linear API key**: linear.app/settings/api → Personal API keys
   - **Notion token**: notion.so/my-integrations → create integration → copy secret

3. Copy the MCP config template and fill in your tokens:
   ```bash
   cp mcp-config-template.json .claude.json
   # Edit .claude.json — replace all YOUR_*_HERE placeholders
   ```

4. Open `CLAUDE.md` and fill in your **My Task Types** section. This tells the workflow what options to show you when a DO item is found. See the example format inside.

5. Open Claude Code in this directory:
   ```bash
   claude
   ```

6. Tell Claude to run the workflow:
   ```
   Triage my flame. Read CLAUDE.md first.
   ```

7. Claude will auto-route SAVE items and pause on each DO item for your input.

---

## Files in this repo

| File | Purpose |
|------|---------|
| `README.md` | This file |
| `CLAUDE.md` | Workflow instructions — Claude reads this. Fill in "My Task Types" here. |
| `classification-prompt.md` | Standalone DO/SAVE/SKIP prompt for use outside Claude Code |
| `mcp-config-template.json` | MCP server configuration template |
| `connectors/README.md` | Notification connector overview and interface spec |
| `connectors/telegram.md` | Telegram setup guide |
| `connectors/discord.md` | Discord setup guide |
| `connectors/lark.md` | Lark (飞书) setup guide |
| `example/example-run.md` | A realistic example of one workflow run |
| `LICENSE` | MIT |
| `.gitignore` | Keeps your real tokens out of git |

---

## Loop Engineering

This tool is built on Loop Engineering — the system improves as you use it. After each run, if an item was miscategorized or you added a new task type on the spot, update your `CLAUDE.md`. The classification gets more accurate as your rules get more specific. The `CLAUDE.md` file is the feedback layer.

---

## Limitations

- **DO classification can be too aggressive.** Claude may surface items that feel like a stretch. The task type chooser is your filter — if none of your types fit, SAVE it instead.
- **Burn 451 free tier has limits** on vault size and triage window. Check current limits at [burn451.cloud](https://burn451.cloud?ref=x-to-second-brain).
- **MCP availability** — `burn-mcp-server` is a third-party package. If it changes, check the Burn 451 docs for the current install command.
- **This runs when you run it.** It is not a background daemon. Scheduling requires launchd or cron.

---

## Related

- [Burn 451](https://burn451.cloud?ref=x-to-second-brain) — the capture layer this workflow is built on
- [burn-mcp-server](https://www.npmjs.com/package/burn-mcp-server) — MCP package connecting Claude Code to Burn
- [Readwise MCP](https://github.com/readwiseio/readwise-mcp) — alternative capture layer
