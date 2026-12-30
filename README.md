# Cherrybook Coffee Agent Skill

Official open-standard AI agent skill (`agentskills.io` / `SKILL.md`) for shopping specialty coffee and brewing gear on [Cherrybook Coffee](https://cherrybookcoffee.com) via its public, no-auth MCP server (`https://mcp.cherrybookcoffee.com/mcp`).

## Install

### Claude
Install from the [Claude Connector Directory](https://claude.ai/directory/cherrybook-coffee), or add `https://mcp.cherrybookcoffee.com/mcp` directly as a custom remote MCP connector.

### Google Gemini
Add `https://mcp.cherrybookcoffee.com/mcp` as a custom app in Gemini Connected Apps (step-by-step guide at [cherrybookcoffee.com/ai](https://cherrybookcoffee.com/ai)).

### Hermes Agent (Nous Research)
```bash
hermes skills install skills-sh/inkind79/cherrybook-skill/cherrybook-coffee
```
Or from ClawHub:
```bash
hermes skills install clawhub/cherrybook-coffee
```
Connect the live MCP server in Hermes (`~/.hermes/config.yaml`):
```yaml
mcp_servers:
  cherrybook:
    url: "https://mcp.cherrybookcoffee.com/mcp"
```

### Vercel `skills.sh` CLI (Claude Code, Codex, Cursor, OpenClaw, and more)
```bash
npx skills add inkind79/cherrybook-skill
```

### Direct Remote MCP (ChatGPT, Cursor, Windsurf, VS Code)
```json
{
  "mcpServers": {
    "cherrybook": {
      "url": "https://mcp.cherrybookcoffee.com/mcp"
    }
  }
}
```

## What It Connects To

- **Live Remote MCP Server:** `https://mcp.cherrybookcoffee.com/mcp` (8 read-only tools: `find_coffees` with `arrived_within_days`, `get_coffee`, `find_similar_coffees`, `find_free_shipping_pair`, `find_gear`, `get_brew_recipe`, `build_cart_link`, `get_shop_info`)
- **Browser-Only WebMCP Tools:** `cherrybook_get_product`, `cherrybook_add_to_cart`, `cherrybook_get_cart` when browsing `cherrybookcoffee.com` directly
- **Official MCP Registry:** `com.cherrybookcoffee/shop`
- **ClawHub:** `cherrybook-coffee`
- **UCP Discovery Profile (eligible returnable gear):** `https://cherrybookcoffee.com/.well-known/ucp`
- **Live JSON Catalog:** `https://cherrybookcoffee.com/catalog.json`
- **Setup Hub:** `https://cherrybookcoffee.com/ai`

## License

MIT
