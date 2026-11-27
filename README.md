# Status Social for AI agents

[Status Social](https://status-social.com) turns a plan into a shareable event invite link for a dinner, birthday, trip, night out or society social. Guests RSVP from the link in their browser, with no app or sign-up. The host can add a date poll, split costs and share photos on the same page.

This repository holds the **client files** for connecting an agent to Status Social: the MCP server manifest, a Claude Code plugin, a Cursor plugin and the `status-social-plans` skill. The Status Social service is hosted at status-social.com, and its source is not in this repository.

## MCP endpoint

`https://status-social.com/mcp`: Streamable HTTP, no authentication, no account or API key. Registry name: `com.status-social/status-social` ([`server.json`](./server.json)).

## Connect

### Claude Code

As a plugin, with the MCP server and the skill:

```
/plugin marketplace add Matthews3301/status-social-public
/plugin install status-social@status-social
```

Or just the server:

```bash
claude mcp add --transport http status-social https://status-social.com/mcp
```

### Claude.ai and ChatGPT

Add a custom connector with the URL `https://status-social.com/mcp`. No authentication is needed.

### Cursor

Install from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": { "status-social": { "url": "https://status-social.com/mcp" } }
}
```

### Anything else

Any MCP client that speaks Streamable HTTP can use the URL above. The HTTP API is described at https://status-social.com/openapi.json.

## Tools

| Tool                  | Does                                                                                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status_create_event` | Create a draft invite from whatever is known. Only `title` is required. Returns a private `claimUrl`, a guest `inviteUrl`, an `eventUrl`, an `eventId` and an `editKey` |
| `status_get_event`    | Read an invite and each guest's RSVP. Read-only. Needs `eventId` and `editKey`                                                                                          |
| `status_update_event` | Change the title, details, place, date, time or theme. Needs `eventId` and `editKey`. The invite link stays the same                                                    |

The earlier names `create_event`, `get_event` and `update_event` still work. The live list is always what `tools/list` returns.

## How an invite goes live

1. The agent calls `status_create_event`. The invite is a draft.
2. The user opens the private `claimUrl` and signs in with a phone number. That makes them the host.
3. Guests can now open `inviteUrl` and RSVP.

The `editKey` is a credential for that one event and works for 7 days. Drafts that are never claimed expire after 7 days.

## For agents: confirm before you write

Creating and editing an invite are writes, and guests see an edit straight away. Tell the user what you will send and wait for them to agree before calling `status_create_event` or `status_update_event`. Do not invent a date, time or place. Do not show or share the `editKey`.

The tools do not invite or message guests, run date polls, split costs, share photos, take payments, or cancel or delete events. The host does those on the event page.

## Example prompts

- "Make an invite link for my birthday dinner on Saturday at 7pm."
- "Who has replied to my invite so far?"
- "Move my dinner invite to 8pm."

## Files

| Path                                                                           | For                                |
| ------------------------------------------------------------------------------ | ---------------------------------- |
| [`server.json`](./server.json)                                                 | Official MCP Registry entry        |
| [`.claude-plugin/`](./.claude-plugin/), [`.mcp.json`](./.mcp.json)             | Claude Code plugin and marketplace |
| [`.cursor-plugin/`](./.cursor-plugin/), [`mcp.json`](./mcp.json)               | Cursor plugin                      |
| [`skills/status-social-plans/SKILL.md`](./skills/status-social-plans/SKILL.md) | Create, check and edit an invite   |
| [`assets/`](./assets/)                                                         | Logo                               |

## Links

- Agent docs: https://status-social.com/for-agents
- `llms.txt`: https://status-social.com/llms.txt
- OpenAPI: https://status-social.com/openapi.json
- Privacy: https://status-social.com/privacy-policy
- Terms: https://status-social.com/terms-of-use
- Support: [open an issue](../../issues) or info@status-social.com

## Licence

The files in this repository are MIT. That licence does not cover the Status Social service or its code.
