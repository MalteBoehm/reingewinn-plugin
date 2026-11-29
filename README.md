# Reingewinn plugin

Plugin package for the Reingewinn MCP server (read-only net profit of a Shopify shop).

- `plugin.json` – package identity (Agent Plugins format)
- `mcp.json` – remote MCP server `https://reingewinn.malte-boehm.dev/mcp`, OAuth with dynamic client registration, listing text and review test cases
- `assets/logo.png` – app icon, 512 × 512 px

Build the upload ZIP with `plugin.json` at the root:

```bash
zip -X -r ../reingewinn-plugin.zip plugin.json mcp.json assets/logo.png
```
