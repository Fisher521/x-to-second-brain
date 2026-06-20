# Discord Connector

> **Note:** This is a design guide. Tool names, env var keys, and package availability change — verify against the current npm package docs before wiring up. The interface spec (Send / Wait / Return) is what matters; the implementation details below are illustrative.

Send DO item summaries to a Discord channel and reply with a single letter to route them.

## What you need

- A Discord bot token — create a bot at [discord.com/developers/applications](https://discord.com/developers/applications), add it to your server with `Send Messages` and `Read Message History` permissions
- The channel ID where Claude should post (enable Developer Mode in Discord settings, then right-click the channel → Copy ID)

## How to configure

Add this to your `.claude.json` under `mcpServers`:

```json
"discord": {
  "command": "npx",
  "args": ["-y", "discord-mcp"],
  "env": {
    "DISCORD_BOT_TOKEN": "YOUR_BOT_TOKEN_HERE",
    "DISCORD_CHANNEL_ID": "YOUR_CHANNEL_ID_HERE"
  }
}
```

## MCP call pattern

1. Claude calls the MCP `send_message` tool with the item summary block
2. Claude polls `get_messages` on the channel, filtering for replies from you (matched by author ID or message reference)
3. Claude reads your reply, matches it against task type keys, and routes

Reply must come from your Discord account in the same channel. Claude ignores messages from other users.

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

- A dedicated private channel (e.g., `#triage-inbox`) keeps this clean
- You can also use a DM channel with the bot — use the DM channel ID instead
- If your reply is not a recognized key, Claude posts a correction prompt and waits once more before falling back to terminal
