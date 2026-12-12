# Feeef plugin for Claude Code

Connects Claude to the hosted Feeef MCP server (`https://mcp.feeef.org/mcp`, ~200 tools) and adds a store-operations skill.

## Install

```
/plugin marketplace add feeefapp/claude-plugin
/plugin install feeef --marketplace feeefapp/claude-plugin
```

On first use run `/mcp`, pick `feeef`, choose **Authenticate**, and sign in with your Feeef account in the browser (OAuth, PKCE). Installing the plugin does not open the sign-in page by itself.

Without the plugin, the server alone:

```bash
claude mcp add --transport http --scope user feeef https://mcp.feeef.org/mcp
claude mcp login feeef
```

Docs: https://feeef.dev
