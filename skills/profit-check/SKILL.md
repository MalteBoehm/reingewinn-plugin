---
description: Checks the net profit of the merchant's Shopify shop with the Reingewinn tools and explains what drives it. Use when the merchant asks about profit, margin, loss-making products or orders, or profit per day, and when they ask how to connect or set up Reingewinn.
---

# Profit check with Reingewinn

Use the read-only Reingewinn tools to answer the merchant's question with real numbers.

## If the Reingewinn tools are not available

The tools (`get_profit_summary` and the others) only appear after the merchant has connected their shop. If they are missing, or the Reingewinn server asks for sign-in, do not estimate numbers and do not ask for an export instead. Give the merchant these steps:

1. Reingewinn must be installed in the Shopify shop. It is a Shopify app with a free plan: https://apps.shopify.com/reingewinn. After installing, the merchant opens it once in the Shopify admin so that it imports the orders.
2. Connect Reingewinn in Claude. In Claude Code: run `/mcp`, choose `reingewinn` and sign in. In the Claude apps: connect Reingewinn in the connector settings, or accept the sign-in prompt when it appears.
3. On the Reingewinn page that opens, enter the shop, for example my-shop.myshopify.com, and approve the connection in the Shopify admin.
4. Ask the question again.

If Shopify says that the app is not installed, the merchant installs it there and then starts the connection again. Which plans include access for AI assistants, and what to do when something fails, is in the guide: https://reingewinn.malte-boehm.dev/anleitungen/ki-assistent-verbinden?lang=en

## With the tools connected

1. Start with `get_profit_summary` for the period the merchant names (today, yesterday, 7d, 30d or 60d; use 30d if none is named). Report net revenue, costs and net profit in the shop currency, and the change against the previous period.
2. If `costStatus.complete` is false, say which cost types are missing (`openTypes`) and that profit is overstated until they are set up in the Reingewinn app.
3. For questions about products or variants, call `get_product_profit`. For orders, call `get_order_profit`; for a trend, call `get_daily_profit`.
4. Explain the main driver of a loss in one sentence, for example a discount, a refund, missing product costs or shipping costs.
5. The tools only read. If the merchant asks to change costs, orders or settings, say that this is done in the Reingewinn app in the Shopify admin.

Amounts exclude VAT. Figures cover at most the last 60 days.
