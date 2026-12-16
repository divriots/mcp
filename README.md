# ‹div›RIOTS MCP

Convert web pages, HTML and design or document files to editable Figma layers, PDF, PowerPoint, HTML, Photoshop and more, and preview them in the chat.

The ‹div›RIOTS MCP is a hosted server: there is nothing to install or run.

- **MCP address:** `https://mcp.divriots.com/` (streamable HTTP)
- **Sign-in:** OAuth with ‹div›RIOTS ONE. Conversions use the credits of the account you connect ([plans](https://divriots.com/one/)).
- **Setup for each app** (ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Gemini CLI…): https://divriots.com/mcp/

## Gemini CLI

```bash
gemini extensions install https://github.com/divriots/mcp
```

Then start `gemini`, run `/mcp auth divriots` and sign in with ‹div›RIOTS ONE.

## Cursor

Install it from the Cursor Marketplace once it is listed. Until then, copy this repository to `~/.cursor/plugins/local/divriots` and restart Cursor. It connects to `https://mcp.divriots.com/` and asks you to sign in with ‹div›RIOTS ONE.

## Codex

```bash
codex plugin marketplace add divriots/mcp
```

Then install **divRIOTS** from that marketplace in the Plugins Directory and sign in with ‹div›RIOTS ONE.

## Any other MCP client

Add `https://mcp.divriots.com/` as a remote (streamable HTTP) server and sign in when it asks.

## This repository

It holds the listing files the MCP directories read, not the server's code:

- `server.json`: the [MCP Registry](https://registry.modelcontextprotocol.io/) entry, `com.divriots/mcp`
- `gemini-extension.json`: the Gemini CLI extension
- `plugin.json`, `mcp_config.json`: the Antigravity plugin
- `.cursor-plugin/plugin.json`, `mcp.json`: the Cursor plugin
- `.agents/plugins/marketplace.json`, `plugins/divriots/`: the Codex marketplace and its plugin
- `assets/logo.png`: the icon

The [MIT license](LICENSE) covers this repository only, not the hosted service (see Terms below).

## Links

- Documentation: https://divriots.com/mcp/
- Privacy: https://divriots.com/legal/code.to.design/privacy/
- Terms: https://divriots.com/legal/code.to.design/terms/
- Support: support@divriots.com
