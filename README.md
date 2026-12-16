# Tahoe Data Connector

A remote MCP server from Wild Do Ó that lets AI assistants answer business questions from public data, with every
figure's source attached.

- US private fundraising from SEC Form D filings
- New business registrations (Connecticut and New York)
- US industry size, and population, income, jobs and moves from the Census, down to one ZIP code or county
- Nonprofits (IRS), FDA records, and company and licence number checks
- Where a website stands on the open web

This repository holds documentation and client configuration only. The server is hosted by Wild Do Ó; there is
nothing to install or run.

## Server

| | |
|---|---|
| URL | `https://mcp.wilddoo.us/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with dynamic client registration (PKCE, S256). You sign in with your email and a one-time code. |

Every account gets the free lookups. Some company-level datasets need a paid plan; see
[wilddoo.us/platform/tahoe](https://wilddoo.us/platform/tahoe/?ref=github).

## Connect

**Claude (web and desktop):** Settings → Connectors → Add custom connector, and paste the URL above. Sign in when asked.

**Claude Code:**

```bash
claude mcp add --transport http tahoe https://mcp.wilddoo.us/mcp
```

**Clients that read an `mcp.json`** (Cursor, VS Code and others): use [`mcp.json`](mcp.json) in this repository, or add:

```json
{
  "mcpServers": {
    "tahoe": { "type": "http", "url": "https://mcp.wilddoo.us/mcp" }
  }
}
```

Any other client that supports remote MCP servers with OAuth can connect to the same URL.

## Tools

| Tool | What it does |
|---|---|
| `search` | Finds the lookup for a business question, best first, and says what Tahoe can't answer. |
| `fetch` | Reads a lookup's method, caveats and inputs, or the guide (`tahoe://guide`). |
| `list_resources` | Lists the guide and every lookup the account can use. |
| `dispatch_ro` | Read-only: `op='tahoe_lookup'` runs a lookup, `op='tahoe_lookups'` lists them. |
| `dispatch` | The same operations, plus account actions such as requesting a data source or reporting an issue. |
| `ping`, `verify_tools`, `router_smoke` | Connection checks. |

Start from the question: call `search` with it, then `dispatch_ro` with `op='tahoe_lookup'` and the first result.
Lookups run one at a time.

## Data and attribution

- Every answer carries its source, licence, method, caveats and how old the data is. Show them with the figures.
- No plan gives contact details: no emails, phone numbers or home addresses.
- Tahoe covers organisations. Where a source names people, answers give roles or counts, not names.
- Sources keep their own licences. Wild Do Ó is not affiliated with or endorsed by any of them.

If Tahoe doesn't hold what you need, `dispatch` with `op='request_data_source'` logs a request and gives you a reference.

## Links

- Product page: [wilddoo.us/platform/tahoe](https://wilddoo.us/platform/tahoe/?ref=github)
- Terms: [Tahoe terms](https://wilddoo.us/legal/tahoe-terms/), [data terms](https://wilddoo.us/legal/data-terms/)
- Privacy: [wilddoo.us/legal/privacy](https://wilddoo.us/legal/privacy/)
- Help: hello@wilddoo.us

## Licence

The documentation and configuration in this repository are under the [MIT License](LICENSE). The hosted service is
covered by the terms above.
