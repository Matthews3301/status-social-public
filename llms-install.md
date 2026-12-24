# Install Status Social

Status Social is a **remote** MCP server. There is nothing to download or run locally.

- **Server URL:** `https://status-social.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 with PKCE and Dynamic Client Registration. There is no API key. The user signs in once with their phone number in the browser, and the client gets a scoped access token (scope `events`).

## Steps

1. Add `https://status-social.com/mcp` to the MCP client as a remote Streamable HTTP server, using one of the configs below.
2. Start the connection. The client registers itself (Dynamic Client Registration at `https://status-social.com/oauth/register`) and opens the Status Social sign-in page.
3. The user signs in with their phone number and approves access.
4. Check the connection by listing tools. `tools/list` works without signing in. `status_create_event` and `status_create_event_from_text` also work signed out and return a private `claimUrl` and an `editKey`. Every other tool needs the token, apart from `status_contact_support`. `status_contact_support` also works signed out.

Discovery metadata:

- `https://status-social.com/.well-known/oauth-protected-resource`
- `https://status-social.com/.well-known/oauth-authorization-server` (lists the authorization, token and registration endpoints)

## Client configs

### Claude Code

```bash
claude mcp add --transport http status-social https://status-social.com/mcp
```

Or install the plugin, which adds the server and the `status-social-plans` skill:

```
/plugin marketplace add Matthews3301/status-social-public
/plugin install status-social@status-social
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": { "status-social": { "url": "https://status-social.com/mcp" } }
}
```

### Cline

Add this to Cline's MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "status-social": {
      "type": "streamableHttp",
      "url": "https://status-social.com/mcp"
    }
  }
}
```

### ChatGPT

Add the [Status Social plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b1541aa54f881918023fd71652fd73f), or add a custom MCP connector with the URL `https://status-social.com/mcp`.

### Claude

Add Status Social from the [Claude Directory](https://claude.ai/directory/status-social), or add `https://status-social.com/mcp` as a custom connector (Customize -> Connectors -> Add custom connector).

### Anything else

Any MCP client that supports Streamable HTTP and OAuth 2.1 with PKCE can use `https://status-social.com/mcp`.

## Tools

The server has twelve tools, including `status_create_event_from_text`, which starts a plan (event) from one natural-language description. See the [README](./README.md#tools) for the list. The live list is always what `tools/list` returns.

## Notes for agents

- Some actions notify other people straight away (inviting guests, locking a date, adding a cost, posting a comment with `notify`, uploading a photo). Tell the user what will be sent and wait for them to agree before any call that writes or notifies.
- Do not invent a date, time, place or phone number.
- Account deletion is never permitted through OAuth.

More detail: [README](./README.md) and https://status-social.com/for-agents
