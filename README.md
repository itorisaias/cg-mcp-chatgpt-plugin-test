# CustomerGauge test plugin for ChatGPT

A test plugin to check that ChatGPT can add a plugin from a repository. It contains:

- `plugin.json`: the plugin manifest.
- `mcp.json`: one MCP server, the CustomerGauge test server. It signs in with OAuth (CIMD), so the first use opens the CustomerGauge sign-in page.
- `skills/customergauge-hello/SKILL.md`: one simple skill that checks the connection with the `getMe` tool.
- `.agents/plugins/marketplace.json`: lets the repository be added as a marketplace as well.

The MCP server is a temporary test environment and will be removed. Do not rely on it.

## Add it

- **ChatGPT:** add this repository as a plugin source in the Plugins settings, or add the MCP URL by hand with Add custom MCP server: `https://wujclowdcuwhcwwj4aq7xq6nxe0wrkfd.lambda-url.eu-west-1.on.aws/mcp`.
- **Codex:** `codex plugin marketplace add <this repository URL>`, then install `customergauge-test`.

Then ask: "Test the CustomerGauge connection."
