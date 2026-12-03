# Installing the Minimo MCP server (instructions for AI agents)

Minimo is a hosted remote MCP server. There is nothing to clone, build or run.

1. Add a remote server named `minimo` with URL `https://api.minimo.it/mcp` and transport Streamable HTTP.
   - Cline (`cline_mcp_settings.json`):
     ```json
     {
       "mcpServers": {
         "minimo": {
           "type": "streamableHttp",
           "url": "https://api.minimo.it/mcp"
         }
       }
     }
     ```
   - Claude Code: `claude mcp add --transport http minimo https://api.minimo.it/mcp`
   - Cursor / generic `mcpServers` JSON: `{ "minimo": { "url": "https://api.minimo.it/mcp" } }`
2. Authentication:
   - If the client supports MCP OAuth, connect and let the user click **Authorize** in the Minimo window
     (it signs in or creates a free account).
   - Otherwise ask the user for a Minimo API key with the `mcp:invoke` permission
     (app.minimo.it → Developer → API keys, or Settings → Mo & MCP) and send it as a header:
     `"headers": { "Authorization": "Bearer mn-..." }`. Never commit the key.
3. Verify with a read-only request: "Using Minimo: how many contacts do I have?"
   The tool `minimo_contact_count` should answer.

Full guide: https://docs.minimo.it/guides/connect-your-agent
