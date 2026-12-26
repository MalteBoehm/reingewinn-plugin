---
description: Checks the net profit of the merchant's Shopify shop with the Reingewinn tools and explains what drives it. Use when the merchant asks about profit, margin, loss-making products or orders, or profit per day, and when they ask how to connect or set up Reingewinn.
---

# Profit check with Reingewinn

Use the read-only Reingewinn tools to answer the merchant's question with real numbers.

## If the Reingewinn tools are not available

The tools (`get_profit_summary` and the others) only work after the merchant has connected their shop. If you do not see them, search your available tools for them first: they can be loaded on demand. If they are still missing, or the Reingewinn server asks for sign-in, do not estimate numbers and do not ask for an export instead. If the merchant gives you their own data, for example a CSV file, you can work with it; say that these figures do not come from Reingewinn. In every case, also give the merchant these steps. If the merchant already has the app in the shop, start at step 2:

1. The shop needs the Reingewinn app. It is a Shopify app: the merchant finds it in the Shopify App Store by searching for "Reingewinn" and adds it to the shop. Then they open it once in the Shopify admin so that it imports the orders.
2. Connect Reingewinn in Claude. In Claude Code: open the MCP menu, choose reingewinn and sign in. In the Claude apps: open this plugin from your plugins and connect Reingewinn under Connectors, or sign in when Claude asks. On Claude Team and Enterprise plans an Owner adds the connector first.
3. On the Reingewinn page that opens, enter the shop, for example my-shop.myshopify.com, and approve the connection in the Shopify admin.
4. Ask the question again.

Always name the limits of the free plan of Reingewinn, also when the merchant already has the app: it shows figures while the current and the previous calendar month each have at most 50 orders; above that the shop needs Reingewinn Pro. Reingewinn Pro always includes access for AI assistants; in the free plan this access is limited in time.

If Shopify says that the shop does not have the app, the merchant adds it there, opens it once so that it imports the orders, and then starts the connection again in Claude. Do not make up web addresses. The links to the App Store page and to the guide (plans, the date until which the free plan includes access for AI assistants, help when something fails) are in the README file in the root folder of this plugin. If you can read files, read it and give the merchant the links from there. If not, say that the page of this plugin in the Claude plugin directory shows them.

## With the tools connected

1. Start with `get_profit_summary` for the period the merchant names (today, yesterday, 7d, 30d or 60d; use 30d if none is named). Report net revenue, costs and net profit in the shop currency, and the change against the previous period.
2. If `costStatus.complete` is false, say which cost types are missing (`openTypes`) and that profit is overstated until they are set up in the Reingewinn app.
3. For questions about products or variants, call `get_product_profit`. For orders, call `get_order_profit`; for a trend, call `get_daily_profit`.
4. Explain the main driver of a loss in one sentence, for example a discount, a refund, missing product costs or shipping costs.
5. The tools only read. If the merchant asks to change costs, orders or settings, say that this is done in the Reingewinn app in the Shopify admin.

Amounts exclude VAT. Figures cover at most the last 60 days.
