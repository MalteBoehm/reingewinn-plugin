# Reingewinn Profit Tracker for Claude

Reingewinn is a Shopify app that calculates the net profit of a shop from its orders. It starts from net revenue after discounts and refunds. It then subtracts product costs, shipping, payment fees, order costs, ad spend and fixed costs, all without VAT. This plugin lets Claude answer questions about those numbers.

## What the plugin contains

- One remote MCP server, run by Reingewinn (streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE). You sign in with your shop when you connect the server.
- The skill profit-check: instructions for Claude on how to use the four tools and explain the results.
- The app icon, an image file that no code uses.

The plugin runs no local code. The only network traffic is between Claude and the Reingewinn server above.

## Tools (all read-only)

- `get_profit_summary`: profit and loss for today, yesterday or the last 7, 30 or 60 days, compared with the previous period.
- `get_daily_profit`: net revenue, costs and net profit per day.
- `get_product_profit`: the most or least profitable products or variants.
- `get_order_profit`: profit per order for the last 60 days, for example orders that lost money and why.

The tools cannot change orders, products, costs or settings.

## Requirements

- The Reingewinn app in your Shopify shop. Get it first from the Shopify App Store: https://apps.shopify.com/reingewinn
- Reingewinn has a free plan. It shows figures while the current and the previous calendar month each have at most 50 orders; above that you need Reingewinn Pro.
- Reingewinn Pro always includes access for AI assistants. The free plan includes it through February 28, 2027.
- You approve every connection in the Shopify admin and can disconnect it there at any time.

## First steps

1. Add Reingewinn to your Shopify shop and open it once, so that it imports your orders.
2. Add this plugin and connect Reingewinn. In the Claude apps: open the plugin from your plugins and connect Reingewinn under Connectors. On Claude Team and Enterprise plans an Owner adds the connector first. In Claude Code: open the MCP menu, choose reingewinn and sign in.
3. Enter your shop on the Reingewinn page that opens, then approve the connection in the Shopify admin.
4. Ask one of the example questions below.

## Example questions

- What was my net profit in the last 30 days compared to the 30 days before?
- Which 5 products had the lowest contribution margin in the last 30 days?
- Which orders from the last 60 days made a loss, and why?

## Data

Reingewinn reads only its own database, which it fills from the Shopify data of your shop. Privacy policy: https://reingewinn.malte-boehm.dev/privacy

## Support

Guide and help: https://reingewinn.malte-boehm.dev/anleitungen/ki-assistent-verbinden?lang=en#hilfe. E-mail: kontakt@malte-boehm.dev

## License

MIT, see the LICENSE file.
