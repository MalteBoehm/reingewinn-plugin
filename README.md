# Reingewinn Profit Tracker for Claude

Reingewinn is a Shopify app that calculates the net profit of a shop from its orders. It starts from net revenue after discounts and refunds. It then subtracts product costs, shipping, payment fees, order costs, ad spend and fixed costs, all without VAT. This plugin lets Claude answer questions about those numbers.

## What the plugin contains

- `.mcp.json`: one remote MCP server, `https://reingewinn.malte-boehm.dev/mcp` (streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE). The plugin contains no credentials. You sign in with your shop the first time Claude uses the server.
- `skills/profit-check`: instructions for Claude on how to use the four tools and explain the results.
- The app icon, an image file that no code uses.

The plugin runs no local code. The only network traffic is between Claude and the Reingewinn server above.

## Tools (all read-only)

- `get_profit_summary`: profit and loss for today, yesterday or the last 7, 30 or 60 days, compared with the previous period.
- `get_daily_profit`: net revenue, costs and net profit per day.
- `get_product_profit`: the most or least profitable products or variants.
- `get_order_profit`: profit per order for the last 60 days, for example orders that lost money and why.

The tools cannot change orders, products, costs or settings.

## Requirements

- The Reingewinn app installed in your Shopify shop with Reingewinn Pro: https://apps.shopify.com/reingewinn
- You approve every connection in the Shopify admin and can disconnect it there at any time.

## Example questions

- What was my net profit in the last 30 days compared to the 30 days before?
- Which 5 products had the lowest contribution margin in the last 30 days?
- Which orders from the last 60 days made a loss, and why?

## Data

Reingewinn reads only its own database, which it fills from the Shopify data of your shop. Privacy policy: https://reingewinn.malte-boehm.dev/privacy

## Support

Guide and help: https://reingewinn.malte-boehm.dev/anleitungen/ki-assistent-verbinden?lang=en#hilfe. E-mail: kontakt@malte-boehm.dev

## License

MIT, see `LICENSE`.
