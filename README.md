# CustomerGauge test plugin

One repository for all clients. Each client reads its own manifest from the root:

| Client | Files it reads | Upload file |
| --- | --- | --- |
| ChatGPT | `plugin.json`, `mcp.json`, `assets/`, `skills/` | `customergauge-test-chatgpt.zip` |
| Codex | `.agents/plugins/marketplace.json` (points at this repo) | none, add the repository |
| Claude (claude.ai) | `.claude-plugin/plugin.json`, `.mcp.json`, `skills/`, `assets/` | `customergauge-test-claude.zip` |
| Claude Code | `.claude-plugin/marketplace.json` (points at this repo) | none, add the repository |
| Cursor | `.cursor-plugin/plugin.json`, `mcp.json`, `skills/` | none, add from GitHub or the MCP URL |
| Kiro | `plugin.json`, `mcp.json`, `skills/` | none, add from GitHub or the MCP URL |

The skill `skills/customergauge-hello` and the logo `assets/logo.png` are shared by all of them.

The MCP server in these files is a temporary test environment (production EU, `getMe` only) and will be removed. Do not rely on it.

**MCP URL:** `https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp`

**Repository:** `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test`

## Download the zips

- ChatGPT: `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test/raw/main/customergauge-test-chatgpt.zip`
- Claude: `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test/raw/main/customergauge-test-claude.zip`

The zips are rebuilt from the files in this repository. To rebuild the ChatGPT one: `zip -qr customergauge-test-chatgpt.zip plugin.json mcp.json assets skills`. For Claude: `zip -qr customergauge-test-claude.zip .claude-plugin/plugin.json .mcp.json skills assets`.

## Add it

### ChatGPT

1. Upload `customergauge-test-chatgpt.zip` in Plugins > Add > click to upload, or add the MCP server by hand with Add custom MCP server and the URL above.
2. Sign in when the CustomerGauge page opens.

### Codex

```
codex plugin marketplace add https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test
```

Then install `customergauge-test` from the marketplace.

### Claude (claude.ai)

1. Upload `customergauge-test-claude.zip` in Customize > Plugins (or Settings > Plugins, depending on the version).
2. Or add the MCP server by hand: Settings > Connectors > Add custom connector, with the URL above.

### Claude Code (terminal)

```
/plugin marketplace add https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test
/plugin install customergauge-test@customergauge-test
```

Or add only the MCP server: `claude mcp add --transport http customergauge-test <MCP URL>`.

### Cursor

From GitHub: Plugins > Add > From GitHub Repository, and paste `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test`.

Or add only the MCP server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "customergauge-test": {
      "url": "https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp"
    }
  }
}
```

### Kiro

From GitHub: add the repository as a plugin. Or add the same MCP server to `.kiro/settings/mcp.json` (project) or `~/.kiro/settings/mcp.json` (all projects), then sign in from the MCP panel.

## Test

Ask: "Test the CustomerGauge connection." The skill calls `getMe` and reports the signed-in user.
