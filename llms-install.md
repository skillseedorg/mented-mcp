# Installing the Mented MCP server

Mented is a remote MCP server. There is nothing to download, build or configure, and no API key.

Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "mented": {
      "type": "streamableHttp",
      "url": "https://app.trymented.com/mcp"
    }
  }
}
```

If the client only supports local (stdio) servers, use mcp-remote instead:

```json
{
  "mcpServers": {
    "mented": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.trymented.com/mcp"]
    }
  }
}
```

To verify, call the `check_site` tool with `{"url": "example.com"}`. It returns a score out of 100 and a list of fixes within about 20 seconds.
