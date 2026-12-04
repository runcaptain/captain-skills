# Connecting a coding agent to the hosted MCP

For developers' coding agents (Claude Code, Cursor, Codex) that want to search Captain collections directly, including during R&D. Production custom-built agents should use the REST API or the SDKs instead.

The hosted server is `https://mcp.captain.dev/mcp`. It accepts two ways to authenticate, both verified in the server source (`runcaptain/captain-mcp` `src/httpServer.ts` on main, `31b5285d`).

## API key (no browser)

Send a dashboard API key as a Bearer token. Keys start with `cap_`. When the token has that prefix, the server skips OAuth and uses the key as it would on the API. The key implies its organization and is scoped to one environment.

Put the key in the environment (`CAPTAIN_API_KEY`), not in chat, and not in a committed file. If your client interpolates env vars in headers, use that. Otherwise paste the key only into a gitignored local config.

Claude Code (`~/.claude/settings.json` or project `.claude/settings.json`):

```json
{
  "mcpServers": {
    "captain": {
      "url": "https://mcp.captain.dev/mcp",
      "headers": {
        "Authorization": "Bearer cap_..."
      }
    }
  }
}
```

Cursor (project `.cursor/mcp.json` or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "captain": {
      "url": "https://mcp.captain.dev/mcp",
      "headers": {
        "Authorization": "Bearer cap_..."
      }
    }
  }
}
```

Replace `cap_...` with the key, or with your client's env-var syntax if it supports it (for example `${CAPTAIN_API_KEY}` or `${env:CAPTAIN_API_KEY}`). Restart the client after editing.

An organization id is optional. To pin one, add `?org=<organization id>` to the URL, or send `X-Organization-ID`. To set a default environment other than development, add `?env=staging` or `?env=production`, or send `X-Captain-Environment`. Each tool can still pass `environment` per call.

## OAuth (browser)

If you add the URL with no `Authorization` header, and OAuth is enabled on the server, the client gets a 401 challenge and opens a browser. Sign in, then pick the organization, the environments, and whether the connection may write.

```json
{
  "mcpServers": {
    "captain": {
      "url": "https://mcp.captain.dev/mcp"
    }
  }
}
```

Writes include indexing and running evaluations, so grant write access only when the task needs it. Access tokens expire within an hour; the client refreshes them. To change organization or scope, re-authenticate.

## Other notes

- The local stdio package (`npx -y @captain-sdk/captain-mcp`) also authenticates with `CAPTAIN_API_KEY`. It is deprecated: new tools and fixes ship only to the hosted server.
- Hosted `captain_index_file` cannot read local paths. Pass `urls` or base64 `files`.
- Never print, log, or commit the key.
