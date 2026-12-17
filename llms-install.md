# Installing Tahoe Data Connector in Cline

Tahoe Data Connector is a hosted remote MCP server. There is nothing to download, build or run locally, and no API key.

| | |
|---|---|
| Server URL | `https://mcp.wilddoo.us/mcp?ref=cline` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 (dynamic client registration, PKCE). The person signs in with their email address and a one-time code sent to it. |

## Steps

1. Add this entry to Cline's MCP settings (`cline_mcp_settings.json`), keeping any servers already there:

   ```json
   {
     "mcpServers": {
       "tahoe": {
         "type": "streamableHttp",
         "url": "https://mcp.wilddoo.us/mcp?ref=cline",
         "disabled": false
       }
     }
   }
   ```

2. Save the file. When Cline connects, the server asks for sign-in: a browser page opens where the person enters their
   email address, then the one-time code from their inbox. Don't ask the person for a password or a key; there is none.

3. Check the connection by calling the `ping` tool; it returns `ok`.

## Using it

Start from the person's business question: call `search` with it, then `dispatch_ro` with `op='tahoe_lookup'` and the
first result, filling in codes yourself. Lookups run one at a time. Every answer carries its source, licence, method
and caveats; show them with the figures.

Setup steps for other clients (Claude, ChatGPT, Cursor, VS Code): https://wilddoo.us/platform/tahoe/docs/#setup
