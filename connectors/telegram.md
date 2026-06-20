# Telegram Connector

> **Note:** This is a design guide. Tool names, env var keys, and package availability change — verify against the current npm package docs before wiring up. The interface spec (Send / Wait / Return) is what matters; the implementation details below are illustrative.

Triage your DO items from your phone via a Telegram bot. Claude sends the item summary to your chat, waits for your reply, and routes accordingly.

## What you need

- A Telegram bot token (create one via [@BotFather](https://t.me/BotFather) — `/newbot`)
- Your Telegram chat ID (send a message to your bot, then call `https://api.telegram.org/bot<TOKEN>/getUpdates` to find `chat.id`)

## How to configure

Add this to your `.claude.json` under `mcpServers`:

```json
"telegram": {
  "command": "npx",
  "args": ["-y", "telegram-bot-mcp"],
  "env": {
    "TELEGRAM_BOT_TOKEN": "YOUR_BOT_TOKEN_HERE",
    "TELEGRAM_CHAT_ID": "YOUR_CHAT_ID_HERE"
  }
}
```

See `mcp-config-template.json` for the full file context.

## MCP call pattern

Once the server is wired:

1. Claude calls the MCP `send_message` tool with the formatted summary block
2. Claude calls `get_updates` (or an equivalent polling tool) to wait for your reply
3. Claude reads your reply text, matches it against the task type option keys in your `CLAUDE.md`, and proceeds

If the reply does not match a valid key, Claude sends a follow-up message asking you to pick again, then falls back to terminal after one retry.

## Message format

Claude sends a message in this format:

```
📥 New item to triage

TITLE: How to Build a GTM Team on Claude Code
SUMMARY: Seat-by-seat guide to replacing a GTM team with Claude Code agents.
VAULT MATCH: none

Reply with:
a — write about this on X
b — try this myself
s — save to vault
x — skip
```

Reply with the single letter. Claude picks it up and routes.

## Async triage on mobile

**OpenClaw + Telegram is one possible setup pattern for this.** OpenClaw runs the workflow in the background on your home machine, sends each DO item to your Telegram bot, and waits for your reply — no terminal open on your end. You triage from your phone as items come in, and Claude routes them to Linear or Notion in the background.

See the main README for OpenClaw setup notes.
