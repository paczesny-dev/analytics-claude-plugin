# Paczesny Analytics — Claude Code plugin

Official Claude Code plugin for [Paczesny Analytics](https://analytics.blonie.cloud).
Installs the hosted MCP server so you can query your cookieless analytics
(heatmaps, funnels, journeys, goals, Web Vitals, JS errors — 17 tools total)
directly from Claude Code.

> **Staging note.** This directory is the future content of the public
> distribution repo [`paczesny-dev/analytics-claude-plugin`](https://github.com/paczesny-dev/analytics-claude-plugin).
> It lives inside the analytics monorepo only for development; for actual
> distribution its contents are extracted to that repo so users don't have to
> clone the full monorepo to install the plugin.

## What you get

A single MCP server registration (`paczesny-analytics`) pointing at
`https://analytics.blonie.cloud/api/mcp/streamable-http`, authenticated with a
per-site API key you generate from your dashboard.

## Install

1. **Generate an API key.** Log in to
   <https://analytics.blonie.cloud>, open the site you want to query, go to
   **Settings → API keys**, and create a key. Copy it once — it starts with
   `pak_` and is shown exactly one time.

2. **Set the key in your shell.** Add to `~/.zshrc` / `~/.bashrc`:

   ```bash
   export PACZESNY_API_KEY="pak_..."
   ```

3. **Add the marketplace and install the plugin.** In Claude Code:

   ```
   /plugin marketplace add paczesny-dev/analytics-claude-plugin
   /plugin install paczesny-analytics@paczesny
   ```

4. **Verify.** Run `/mcp` — `paczesny-analytics` should appear as
   *connected*. Ask Claude something like "what were the top pages on my site
   last week?" — it'll call the read tools and answer.

## Multi-site setup

A `pak_` key authorizes **one site**. The plugin's `.mcp.json` registers a
single MCP server bound to whichever key is in `PACZESNY_API_KEY`. Three ways
to handle multiple sites:

### Option A — Switch the env var (simplest)

Set `PACZESNY_API_KEY` to the site you're currently working on; restart
Claude Code to pick up the change. Good when you mostly work in one site at a
time.

### Option B — Register a second server manually (recommended for "always on" multi-site)

Keep this plugin installed for your primary site, and add additional sites
with one `claude mcp add` per site — each gets a distinct server name so all
of them show up under `/mcp` simultaneously. The dashboard's **Settings → API
keys** page generates the exact command for each site; it looks like:

```bash
claude mcp add --transport http --scope user paczesny-analytics-marketing \
  https://analytics.blonie.cloud/api/mcp/streamable-http \
  --header "Authorization: Bearer pak_..."
```

Use a unique server name per site (`paczesny-analytics-marketing`,
`paczesny-analytics-docs`, …) so Claude Code can tell them apart in `/mcp`.

### Option C — Project-scoped overrides

If a particular project should always talk to a specific site, drop a
`.mcp.json` at the project root with that site's key directly (or in a
project-specific env var). Claude Code merges project `.mcp.json` over the
plugin's, so the project-scoped server wins for that workspace.

## How auth works (and what the key sees)

- Auth model: static bearer token in the `Authorization` header. No OAuth,
  no browser redirect, no key copy-paste inside Claude Code itself.
- Each `pak_` key resolves server-side to **one site + one owner + one scope**
  (`read` or `read-write`). The MCP server enforces that scope on every tool
  call — write tools 403 for a read-only key.
- Keys are SHA-256 hashed at rest; the raw key is shown to you exactly once at
  creation. Lost it? Revoke and mint a new one.
- The key travels in the header, never the URL. The server returns 400 if it
  ever sees `?apiKey=` to keep keys out of access logs and history.

## Trust note

Claude Code plugins are trusted code — they can register MCP servers that
talk to remote endpoints. This plugin's payload is exactly `.mcp.json` plus
`plugin.json`; no scripts, hooks, or commands. Read the two files before
installing if you want to verify.

## Develop / validate

From the staging directory (this folder):

```bash
claude plugin validate ./paczesny-analytics
```

To test a local install before publishing:

```bash
/plugin marketplace add /absolute/path/to/this/claude-plugin
/plugin install paczesny-analytics@paczesny
```

## License

MIT
