# CustomerGauge test plugin

A test plugin to check that a client can add a plugin from a repository. It contains:

- `plugin.json`: the plugin manifest (ChatGPT and Codex format), with the CustomerGauge logo in `assets/logo.png`.
- `mcp.json`: one MCP server, the CustomerGauge test server. It signs in with OAuth (CIMD), so the first use opens the CustomerGauge sign-in page.
- `skills/customergauge-hello/SKILL.md`: one simple skill that checks the connection with the `getMe` tool.
- `.agents/plugins/marketplace.json`: lets this repository be added as a marketplace in Codex and ChatGPT.
- `customergauge-test-chatgpt.zip`: the same plugin packed for ChatGPT's "Upload plugin" (archive at the root, one plugin).

## Download the ChatGPT zip

Download `customergauge-test-chatgpt.zip` from this repository (the `main` branch) and upload it in ChatGPT: Plugins > Add > click to upload.

Direct link: `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test/raw/main/customergauge-test-chatgpt.zip`

## Claude zip

`customergauge-test-claude.zip` is the same test plugin in Claude's format (`.claude-plugin/plugin.json`, `.mcp.json`, skill). Download it and upload it in Claude: Customize > Plugins > upload (or Settings > Plugins, depending on the version).

Direct link: `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test/raw/main/customergauge-test-claude.zip`

Its source folder is `claude-plugin/`.

The zip is rebuilt from the files in this repository. If you change a file, rebuild it with `zip -qr customergauge-test-chatgpt.zip plugin.json mcp.json assets skills`.

The MCP server is a temporary test environment and will be removed. Do not rely on it.

**MCP URL:** `https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp`

Repository URL: `https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test`

## Add it

Each client has its own steps. The plugin files in this repository are in the ChatGPT and Codex format, so for the other clients you add only the MCP server by its URL.

### ChatGPT

1. Open Settings > Plugins (or Apps and connectors, depending on the version).
2. Add the repository as a plugin source, or add the MCP server by hand with Add custom MCP server and the URL above.
3. Install or enable `CustomerGauge (test)` and sign in when the CustomerGauge page opens.

### Codex

```
codex plugin marketplace add https://github.com/itorisaias/cg-mcp-chatgpt-plugin-test
```

Then install `customergauge-test` from the marketplace.

### Claude (claude.ai)

1. Open Settings > Connectors.
2. Choose Add custom connector and paste the MCP URL above.
3. Connect and sign in on the CustomerGauge page.

### Claude Code (terminal)

```
claude mcp add --transport http customergauge-test https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp
```

Then run `/mcp` inside Claude Code and authenticate `customergauge-test`.

### Cursor

Add this to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "customergauge-test": {
      "url": "https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp"
    }
  }
}
```

Then open Cursor Settings > Tools & MCP, find `customergauge-test`, and click Connect or Sign in.

### Kiro

Add the same server to Kiro's MCP configuration (`.kiro/settings/mcp.json` in the project, or `~/.kiro/settings/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "customergauge-test": {
      "url": "https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp"
    }
  }
}
```

Then reopen the MCP panel in Kiro and sign in when prompted.

## Test

Ask: "Test the CustomerGauge connection." The skill calls `getMe` and reports the signed-in user.
