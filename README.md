# Status Social for AI agents

[Status Social](https://status-social.com) helps you make plans with friends in one shareable link: free online invites, RSVPs that show who's coming, date polls, group trip itineraries, split costs and shared photos. Friends RSVP from the link in their browser on iPhone or Android, with no app to download. In the API and MCP tools, each plan or invite is an event.

This repository holds the **client files** for connecting an agent to Status Social: the MCP server manifest, a Claude Code plugin, a Cursor plugin and the `status-social-plans` skill. The Status Social service is hosted at status-social.com, and its source is not in this repository.

## MCP endpoint

`https://status-social.com/mcp`: Streamable HTTP, protocol 2026-07-28 or the 2025 revisions. Registry name: `com.status-social/status-social` ([`server.json`](./server.json)).

**Auth: OAuth 2.1 with PKCE.** There is no API key. The user signs in once with their phone number, and the client gets a scoped access token (scope `events`). Clients find the sign-in flow through [`/.well-known/oauth-protected-resource`](https://status-social.com/.well-known/oauth-protected-resource), [`/.well-known/oauth-authorization-server`](https://status-social.com/.well-known/oauth-authorization-server) and Dynamic Client Registration at `/oauth/register`. Claude, ChatGPT and Cursor connect with no extra setup. `tools/list` works without signing in. `status_create_event` and `status_create_event_from_text` also work signed out: the plan is live at once, and the result adds a private `claimUrl` (opening it and signing in makes the user the host) and an `editKey` for later changes to that plan. Every other tool needs the token, apart from `status_contact_support`. `status_contact_support` also works signed out.

The same tools are available as JSON POST requests to `https://status-social.com/api/agent/{tool}` with the same Bearer token ([OpenAPI](https://status-social.com/openapi.json)).

## Connect

### Claude

Add Status Social from the [Claude Directory](https://claude.ai/directory/status-social), or add a custom connector with the URL `https://status-social.com/mcp` and sign in with your phone number.

### Claude Code

As a plugin, with the MCP server and the skill:

```
/plugin marketplace add Matthews3301/status-social-public
/plugin install status-social@status-social
```

Or just the server. Claude Code handles the sign-in:

```bash
claude mcp add --transport http status-social https://status-social.com/mcp
```

### ChatGPT

Add the [Status Social plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b1541aa54f881918023fd71652fd73f), or add a custom MCP connector with the URL `https://status-social.com/mcp` and sign in with your phone number.

### Cursor

Install from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`. Cursor handles the sign-in:

```json
{
  "mcpServers": { "status-social": { "url": "https://status-social.com/mcp" } }
}
```

### Anything else

Any MCP client that speaks Streamable HTTP and OAuth 2.1 with PKCE can use the URL above.

## Tools

Twelve tools. `status_create_event` and `status_create_event_from_text` work signed in or signed out, `status_contact_support` works signed out, and the other tools need the signed-in user. Tools whose `action` argument is listed take one of those values.

| Tool | Does |
| --- | --- |
| `status_list_events` | List the upcoming plans and past events the user hosts or has joined (shown under "My diary" in the app), with their RSVP and guest counts. Read-only |
| `status_get_event` | Read one plan or invite (event): guests and RSVPs, date poll, itinerary, costs and settlements, recent comments, photos and files. Needs `eventId`. Read-only |
| `status_create_event` | Start a plan: create a live event and invite link. Signed in, the user is the host; signed out, the result adds a private `claimUrl` and an `editKey`. Only `title` is required. Takes a fixed `date` (and `endDate`), or `dateOptions` for a date poll, plus `location`, `details`, `info`, `theme`, `allowPlusOnes`, `privateInvites` and phone `invites`. Returns `eventId`, a guest `inviteUrl` and an `eventUrl` |
| `status_create_event_from_text` | Start a plan from a single natural-language `prompt` (up to 2000 characters), e.g. "A weekend away to St Ives next month, invite Sam and +447700900123, add £240 cottage cost, make a plan". Works signed in or signed out. Extracts the title, details, place, fixed date, multi-day range or date poll, shared costs, itinerary items and a custom AI theme. Matches named invitees against saved contacts, sends phone invites for explicit numbers and lists unmatched names in `pendingInvites`. Optional `presetId` (`dinner`, `celebration`, `weekend`, `trip`, `other`) and IANA `timeZone` |
| `status_update_event` | As host, change the title, details, place, date, time, theme (or a generated custom theme), plus-ones and private invites, or soft-delete the event with `delete: true` |
| `status_manage_guests` | `action`: `invite` (by phone), `invite_contact`, `list_contacts`, `join`, `rsvp` (`confirmed`, `maybe` or `pass`), `remove`, `leave` |
| `status_manage_dates` | `action`: `add_option`, `remove_option`, `vote`, `unvote`, `choose` (host locks the date), `unchoose` |
| `status_manage_itinerary` | `action`: `list`, `add`, `update`, `archive` an itinerary item (place, activity, stay, travel, food or other). Shown on the Itinerary tab |
| `status_manage_costs` | `action`: `add`, `remove` (`costId`), `mark_paid`, `revert_paid`. Returns the costs and who owes whom. Shown on the Costs tab |
| `status_manage_comments` | `action`: `list`, `post`, `edit`, `delete` on the event wall, with `notify` set to `none`, `everyone` or `members` |
| `status_manage_media` | `action`: `list`, `add_photo` (base64 or an https image URL), `delete_photo`, `add_attachment`, `delete_attachment` |
| `status_contact_support` | Send a bug report, question or feedback to Status Social support. Works signed in or signed out |

The earlier names `create_event`, `get_event` and `update_event` still work as aliases. The live list is always what `tools/list` returns.

## Notifications and confirmation

Several actions act on other people straight away. Inviting guests, locking a date, adding a cost, posting a comment with `notify`, and uploading a photo send the same SMS, push and in-app notifications as the app does. Account deletion is never permitted through OAuth.

Tell the user what you will send and wait for them to agree before any call that writes or notifies. Do not invent a date, time or place, or a phone number to invite.

## Example prompts

- "Create an invite for Sam's 30th at The Albion, Bristol on Saturday 13 March at 7:30pm and invite +447700900123."
- "Plan a weekend trip to Lisbon with a date poll for the first two weekends of June and add our flight and hotel to the itinerary."
- "Add an £84 dinner bill paid by me, split across everyone, and tell me who owes what."

## Files

| Path                                                                           | For                                |
| ------------------------------------------------------------------------------ | ---------------------------------- |
| [`server.json`](./server.json)                                                 | Official MCP Registry entry        |
| [`.claude-plugin/`](./.claude-plugin/), [`.mcp.json`](./.mcp.json)             | Claude Code plugin and marketplace |
| [`.cursor-plugin/`](./.cursor-plugin/), [`mcp.json`](./mcp.json)               | Cursor plugin                      |
| [`skills/status-social-plans/SKILL.md`](./skills/status-social-plans/SKILL.md) | Create and manage plans            |
| [`assets/`](./assets/)                                                         | Logo                               |
| [`llms-install.md`](./llms-install.md)                                         | Install guide for AI agents        |

## Links

- Agent docs: https://status-social.com/for-agents
- `llms.txt`: https://status-social.com/llms.txt
- ChatGPT plugin: https://chatgpt.com/plugins/plugin_asdk_app_6b1541aa54f881918023fd71652fd73f
- Claude Directory: https://claude.ai/directory/status-social
- Install guide for AI agents: [`llms-install.md`](./llms-install.md)
- OpenAPI: https://status-social.com/openapi.json
- `skill.md`: https://status-social.com/skill.md
- Privacy: https://status-social.com/privacy-policy
- Terms: https://status-social.com/terms-of-use
- Support: [open an issue](../../issues) or info@status-social.com

## Licence

The files in this repository are MIT. That licence does not cover the Status Social service or its code.
