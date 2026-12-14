# Alinor Procurement KPIs

Ask procurement questions in plain language and get each KPI explained or calculated from data you provide. Compare suppliers, products or periods and see which records and measurement rules went into each result.

Example questions:

- "What's our defect rate?"
- "Which products have been sitting in the warehouse the longest?"
- "How long do suppliers take to ship after we place an order?"

## KPIs

| KPI | Formula | Default unit |
|---|---|---|
| Supplier Defect Rate | Total substandard products / Total units inspected | % |
| Inventory Aging (average age) | Average cost of inventory at its present level / Cost of goods sold | periods, or days with a known period length |
| Inventory Carrying Cost | Inventory holding cost / Total value of inventory | % |
| Inventory Turnover Ratio | Cost of goods sold / Average inventory | turns |
| Procurement ROI | Annual cost savings / Annual procurement cost | multiple, or % on request |
| Vendor Availability | Times items were available with the vendor / Total orders placed with that vendor | % |
| Purchase Order Cycle Time | Requisition to final delivery, or order placement to final receipt | days |
| Supplier Lead Times | Order placement to final shipment, or PO acceptance to final delivery | days |
| Emergency Purchase Ratio | Emergency purchases / Total purchases in the same fixed period | % |

For the two timing KPIs, when one order has several POs, the clock runs from the earliest start to the last completion across all POs. Partial shipments and deliveries leave the interval open until the last outstanding item ships or arrives.

If a calculation depends on a missing field or measurement rule, the plugin asks for that detail instead of assuming it.

## Components

- One skill, `procurement-kpis`, with a KPI catalog (`references/metrics.json`), calculation and validation rules (`references/calculation-rules.md`) and example requests (`references/prompts.json`).
- The plugin contains only Markdown, JSON and image files. It ships no scripts or executables.

## What the plugin runs, sends and stores

- The plugin runs nothing itself. To calculate a KPI, Claude follows the rules in `calculation-rules.md` and may write and run its own calculation code in the conversation's code tool, under the same permissions as any other request.
- The plugin makes no network requests and sends no data to Alinor or any other service.
- It has no MCP servers, hooks, agents or connectors, and no direct ERP or Alinor account connection.
- It stores nothing. It works only with data you upload or paste into the conversation.

## Setup

No configuration or credentials are needed.

## Support

https://alinor.ai/

## License

Proprietary. Copyright (c) 2026 Alinor. All rights reserved. See `LICENSE`.
