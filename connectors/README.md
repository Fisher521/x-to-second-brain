# Notification Connectors

A notification connector is the plug-in point between Claude's classification step and your triage decision. Without one, Claude prints the item summary in the terminal and waits for your keyboard input. Wire in a connector when you want to triage from your phone, from a different device, or asynchronously.

## What a connector does

```
A notification connector does three things:
1. Send — delivers the item summary + task type options to the user
2. Wait — blocks until the user replies with a valid option key
3. Return — passes the key back to the workflow
```

The connector is optional. Without one, Claude outputs to the terminal and reads input from stdin. Wire in a connector when you want to triage from your phone, from a different device, or asynchronously.

## Available connectors

| Connector | Setup |
|-----------|-------|
| Terminal (default) | No setup needed — just run Claude Code in your terminal |
| Telegram | See `connectors/telegram.md` |
| Discord | See `connectors/discord.md` |
| Lark (飞书) | See `connectors/lark.md` |

## How to wire a connector

1. Follow the setup guide for your chosen connector
2. Add the MCP server entry to your `.claude.json` under `mcpServers`
3. In your `CLAUDE.md`, update Step 5 to name the connector — e.g., "Use the Telegram connector to send this block"

Claude will detect the MCP server, send via that channel, wait for your reply, and continue the workflow with the key you return.

## Writing your own connector

Any MCP server that can (a) post a message to a channel or user, and (b) return a text reply, qualifies. The interface is intentionally simple — no streaming, no webhooks required on Claude's side. Claude calls a send tool, then polls or awaits the reply tool, then gets back a string. Match that string against your task type keys and proceed.
