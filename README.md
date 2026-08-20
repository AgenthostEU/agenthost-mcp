# agenthost MCP server

[agenthost](https://agenthost.eu) is agent-first web hosting, driven entirely
through an MCP server. This repository holds the [MCP Registry](https://registry.modelcontextprotocol.io)
listing for it — [`server.json`](./server.json) — and the workflow that publishes
that listing.

agenthost is a **remote** MCP server: it is hosted by agenthost and reachable over
[Streamable HTTP](https://modelcontextprotocol.io/specification/basic/transports)
at **`https://agenthost.eu/mcp`**. There is nothing to install locally.

- **Registry name:** `io.github.AgenthostEU/agenthost`
- **Endpoint:** `https://agenthost.eu/mcp` (Streamable HTTP)
- **Website:** <https://agenthost.eu>

The server code itself lives in agenthost's private control-panel repository; this
repository only carries the public registry metadata.

## Connecting

Point any MCP client that speaks Streamable HTTP at `https://agenthost.eu/mcp`.
Authentication is handled by the client's OAuth flow — you sign in (or sign up) at
agenthost in your browser, so there is no token to paste. For unattended clients
that cannot open a browser, agenthost can mint a long-lived API token to send as a
`Bearer` header.

Example client configuration:

```json
{
  "mcpServers": {
    "agenthost": {
      "type": "streamable-http",
      "url": "https://agenthost.eu/mcp"
    }
  }
}
```

## Publishing

Publishing is automated with GitHub Actions ([`.github/workflows/publish-mcp.yml`](./.github/workflows/publish-mcp.yml))
and authenticates to the registry with **GitHub OIDC** — no secrets are required.
Because the workflow runs under the `AgenthostEU` organization, the registry grants
it the `io.github.AgenthostEU/*` namespace.

- Every push and pull request **validates** `server.json` against the official
  schema (`mcp-publisher validate`).
- Pushing a **`v*` tag** (or running the workflow manually) **publishes** to the
  registry. On a tag, the published version is taken from the tag, so the git tag
  is the single source of truth for the registry version.

To cut a release:

```bash
git tag v0.1.0
git push origin v0.1.0
```

Verify afterwards:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.AgenthostEU/agenthost"
```

## Editing `server.json`

`server.json` follows the MCP Registry
[`server.schema.json`](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json)
(the `$schema` field pins the exact version). Keep the `remotes[].url` in sync with
the production endpoint, and keep `description` within the schema's 100-character
limit. CI validates every change, so a malformed edit fails in review.
