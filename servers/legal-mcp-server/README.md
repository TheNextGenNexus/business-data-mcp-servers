# Legal Research MCP Server

Search court records, patents, and trademarks for legal research — powered by [nexgendata](https://apify.com/nexgendata?fpr=2ayu9b) on Apify.

## Quick Start

### Using npx (recommended)

```bash
npx @nexgendata/legal-mcp-server
```

### Install globally

```bash
npm install -g @nexgendata/legal-mcp-server
```

## Configure with Claude Desktop

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
      "mcpServers": {
            "legal-mcp-server": {
                  "command": "npx",
                  "args": [
                        "-y",
                        "@nexgendata/legal-mcp-server"
                  ],
                  "env": {
                        "APIFY_TOKEN": "your-apify-token-optional"
                  }
            }
      }
}
```

## Configure with Cline

Add the same configuration to your Cline MCP settings.

## Available Tools

| Tool | Description |
|------|-------------|
| `search_court_records` | Search US court records by name, case number, or jurisdiction |
| `search_patents` | Search patent databases for inventions and IP |
| `search_trademarks` | Search trademark registrations |


## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `APIFY_TOKEN` | No | Your Apify API token for authenticated access. Without it, the server uses the public endpoint (rate-limited). |

## How It Works

This MCP server acts as a local stdio bridge to the [nexgendata Apify MCP endpoint](https://nexgendata--legal-mcp-server.apify.actor/mcp). When you call a tool, it forwards the request to Apify and returns the results.

## Links

- [Apify Store](https://apify.com/nexgendata/legal-mcp-server?fpr=2ayu9b)
- [GitHub Repository](https://github.com/TheNextGenNexus/business-data-mcp-servers)
- [nexgendata Blog](https://thenextgennexus.com)

## License

MIT
