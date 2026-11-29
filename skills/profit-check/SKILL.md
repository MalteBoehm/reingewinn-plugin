---
description: Checks the net profit of the merchant's Shopify shop with the Reingewinn tools and explains what drives it. Use when the merchant asks about profit, margin, loss-making products or orders, or profit per day.
---

# Profit check with Reingewinn

Use the read-only Reingewinn tools to answer the merchant's question with real numbers.

1. Start with `get_profit_summary` for the period the merchant names (today, yesterday, 7d, 30d or 60d; use 30d if none is named). Report net revenue, costs and net profit in the shop currency, and the change against the previous period.
2. If `costStatus.complete` is false, say which cost types are missing (`openTypes`) and that profit is overstated until they are set up in the Reingewinn app.
3. For questions about products or variants, call `get_product_profit`. For orders, call `get_order_profit`; for a trend, call `get_daily_profit`.
4. Explain the main driver of a loss in one sentence, for example a discount, a refund, missing product costs or shipping costs.
5. The tools only read. If the merchant asks to change costs, orders or settings, say that this is done in the Reingewinn app in the Shopify admin.

Amounts exclude VAT. Figures cover at most the last 60 days.
