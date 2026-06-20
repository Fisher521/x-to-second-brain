# Lark (飞书) Connector

> **Note:** This is a design guide. Tool names, env var keys, and package availability change — verify against the current npm package docs before wiring up. The interface spec (Send / Wait / Return) is what matters; the implementation details below are illustrative.

Send DO item summaries to a Lark bot and reply in-app to route them. Works well for teams using Lark as their primary communication tool.

## What you need

- A Lark bot — create one at [open.larksuite.com](https://open.larksuite.com) (or the China endpoint: [open.feishu.cn](https://open.feishu.cn))
- The bot's webhook URL for sending messages
- A callback URL or polling mechanism to receive replies (Lark bot callbacks require a publicly reachable endpoint — see note below)

## How to configure

Add this to your `.claude.json` under `mcpServers`:

```json
"lark": {
  "command": "npx",
  "args": ["-y", "lark-mcp"],
  "env": {
    "LARK_WEBHOOK_URL": "YOUR_WEBHOOK_URL_HERE",
    "LARK_APP_ID": "YOUR_APP_ID_HERE",
    "LARK_APP_SECRET": "YOUR_APP_SECRET_HERE"
  }
}
```

## MCP call pattern

1. Claude calls the MCP `send_message` tool with the item summary block, sent via the webhook URL
2. Claude polls the Lark API for new messages in the bot's conversation, or listens for a callback if your environment supports it
3. Claude reads your reply, matches it against task type keys, and routes

## Message format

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

## Notes

- **Outgoing webhook (send only):** The simplest setup. Use a Lark custom bot webhook to send messages. For receiving replies, you need either a callback server or manual polling via the Lark Messenger API.
- **Callback server:** Lark bot reply callbacks require a publicly reachable HTTPS endpoint. If you are running this workflow on a machine with a public IP or via a tunnel (e.g., `ngrok`), you can receive replies automatically. Otherwise, polling is the fallback.
- **Team context:** If others on your team use Lark and you want shared triage, create a group chat and add the bot there. Set `LARK_CHAT_ID` to the group chat ID instead of a direct message thread.
- If your reply is not a recognized key, Claude sends a follow-up and waits once more before falling back to terminal.
