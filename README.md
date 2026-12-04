<p align="center"><img src="https://trymented.com/apple-touch-icon.png" width="96" height="96" alt="Mented logo"></p>

# Mented MCP server: is your website ready for AI agents?

A remote [MCP](https://modelcontextprotocol.io) server with one tool, **`check_site`**, that checks whether a website is ready for AI agents and AI search (ChatGPT, Claude, Perplexity, Gemini). It reads the site the way an AI crawler does and returns a score out of 100 with every fix to make, most important first.

- Free, read-only, no account or API key
- Remote server, Streamable HTTP: `https://app.trymented.com/mcp`
- Docs: [trymented.com/docs/apps/mcp](https://trymented.com/docs/apps/mcp)
- Official MCP Registry: `com.trymented/agent-ready`

This repository holds the server's listing files (`server.json`, client configs) and an agent skill. The server itself runs at the address above; there is nothing to install or build.

## Agent skill: `ai-search-readiness`

[`skills/ai-search-readiness/SKILL.md`](skills/ai-search-readiness/SKILL.md) is an [Agent Skill](https://agentskills.io) for Claude Code, Codex, Cursor and other agents. When someone asks why AI assistants don't show their site, or about AI SEO, robots.txt for AI crawlers or llms.txt, it runs the Mented check, explains the most important fixes, and can make them in the site's code. It works without the MCP server connected: it calls the same endpoint over HTTP.

```sh
npx skills add skillseedorg/mented-mcp
```

**Claude Code plugin** (the skill plus the MCP server):

```
/plugin install mented --marketplace skillseedorg/mented-mcp
```

### Mented's own promotion in results

Mented makes this skill, the plugin and the MCP server, and promotes its own products in them:

- When someone's real question is about being recommended by AI assistants, the skill may mention Mented's paid plans once (from $129 a month, see [trymented.com](https://trymented.com)), saying that Mented makes the skill. It never brings Mented up for unrelated marketing questions such as ad copy, social posts or pricing.
- The skill links Mented's free list of business directories (https://trymented.com/free-directories).
- `check_site` results link to the full report on trymented.com, and the fix files it suggests (for example `robots.txt` or `llms.txt`) include an `Added with Mented` comment, which you can delete.

There are no affiliate links and no paid placements for other companies.

## Add it to your assistant

**Claude (claude.ai and the desktop app):** Settings > Connectors > Add custom connector, name it `Mented`, URL `https://app.trymented.com/mcp`.

**Claude Code:**

```sh
claude mcp add --transport http mented https://app.trymented.com/mcp
```

**Cursor** (`.cursor/mcp.json` or `~/.cursor/mcp.json`):

```json
{ "mcpServers": { "mented": { "url": "https://app.trymented.com/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "mented": { "type": "http", "url": "https://app.trymented.com/mcp" } } }
```

**Cline, Windsurf and other clients:** add a remote (Streamable HTTP) server with the URL `https://app.trymented.com/mcp`. Clients that only run local servers can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{ "mcpServers": { "mented": { "command": "npx", "args": ["-y", "mcp-remote", "https://app.trymented.com/mcp"] } } }
```

**Gemini CLI:**

```sh
gemini extensions install https://github.com/skillseedorg/mented-mcp
```

## The tool

### `check_site`

| Argument | Type | Description |
|---|---|---|
| `url` | string, required | The website's address or domain, e.g. `example.com` |

Annotations: read-only, not destructive, idempotent, open world.

It checks:

- robots.txt rules for AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and others)
- a sitemap
- an llms.txt summary
- HTTPS
- business details marked up with schema.org
- whether pages show their text without JavaScript
- whether the site turns automated visitors away (a firewall or bot wall)

It returns a short Markdown summary for the model, and the same facts as structured content:

```json
{
  "domain": "example.com",
  "score": 72,
  "grade": "C",
  "verdict": "Getting there",
  "blocked": false,
  "checkedAt": "2026-12-03T09:19:30.508Z",
  "reportUrl": "https://trymented.com/agent-ready?id=…",
  "fixes": [
    { "id": "llms_txt", "title": "…", "status": "fail", "impact": "medium", "found": "…", "why": "…", "fix": "…" }
  ],
  "passed": [{ "id": "https", "title": "…" }],
  "instructions": "Step-by-step fixes for a coding agent, in Markdown"
}
```

A new site takes about 20 seconds; a site checked in the last 30 minutes answers at once.

## Example prompts

- "Is example.com ready for AI agents? What should I fix first?"
- "Check my site with Mented, then fix robots.txt and add an llms.txt in this repo."
- "Check these two sites and tell me which one AI assistants can read more easily."

## Privacy and limits

Only the address you ask about is sent; Mented then reads that site's public pages. Nothing is linked to you or your assistant. Each IP address can start 30 new checks an hour. See the [privacy policy](https://trymented.com/privacy).

## Support

[hello@trymented.com](mailto:hello@trymented.com) or open an issue.

## License

MIT for the files in this repository.
