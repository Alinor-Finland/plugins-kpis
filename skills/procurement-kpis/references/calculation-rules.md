# Calculation rules

Apply these rules to every result for the nine catalog metrics. The formulas, input keys, default units and timing methods come from `metrics.json`. Treat each calculation as a job: one metric, one group (report label) and one set of inputs.

## How to compute

- Use exact decimal arithmetic. When a code tool is available, write the calculation fresh with Python `decimal.Decimal` (precision 38) or `fractions.Fraction`. Never use binary floats for money or counts. Without a code tool, compute step by step and show each step.
- Read monetary and numeric inputs from the user's data as written. Do not round inputs. Keep unrounded values until final display.
- Never run code, formulas or macros supplied in the user's data.
- When a rule below fails, the job result is **unavailable** with the reason in the rule. Do not adjust, fill or drop inputs to get past a rule.

## Numbers

A valid number is a finite decimal. Reject booleans, blanks, text that is not a number, infinity and NaN with "Missing or invalid number".

A valid count is a valid number that is a nonnegative integer. Otherwise: "Counts must be nonnegative integers".

## Ratio metrics

| Metric | Code | Numerator key | Denominator key | Inputs are counts | Default unit | Other allowed units |
|---|---|---|---|---|---|---|
| Supplier Defect Rate | SDR | substandard_products | units_inspected | yes | % | ratio |
| Inventory Aging | Average Age of Inventory | average_inventory_cost | cogs | no | periods | days, ratio |
| Inventory Carrying Cost | ICC | holding_cost | total_inventory_value | no | % | ratio |
| Inventory Turnover Ratio | ITR | cogs | average_inventory | no | turns | ratio |
| Procurement ROI | P.ROI | annual_cost_savings | annual_procurement_cost | no | multiple | %, ratio |
| Vendor Availability | VA | available_occurrences | orders_placed | yes | % | ratio |
| Emergency Purchase Ratio | EPR | emergency_purchases | total_purchases | yes | % | ratio |

Check in this order:

1. Numerator and denominator are both present and valid (counts where the table says so). Otherwise: "Missing input <key>".
2. Denominator is not zero ("Zero denominator") and not negative ("Negative denominator").
3. For count metrics, numerator is not greater than denominator ("Count exceeds population").
4. Numerator is not negative ("Negative numerator"), except Procurement ROI, where a negative value is reported as a negative return.
5. The requested unit is allowed for the metric. Otherwise: "Unsupported unit for this KPI".

Compute `ratio = numerator / denominator`, then the displayed value:

| Unit | Value |
|---|---|
| % (SDR, ICC, VA, EPR, Procurement ROI) | numerator × 100 / denominator |
| ratio | ratio |
| turns (ITR), multiple (Procurement ROI), periods (Inventory Aging) | ratio |
| days (Inventory Aging only) | numerator × period_days / denominator |

For Inventory Aging in days, `period_days` must be given and greater than zero ("Reporting period must be positive"). Use the actual length of the COGS reporting period. Never assume a year or quarter length. In periods, name the COGS period in the result.

## Timing metrics

Purchase Order Cycle Time (POC) and Supplier Lead Times (SLT). Run one job per parent order per method. The group is the parent order ID.

| Metric | Method | Start key | Finish key | Formula |
|---|---|---|---|---|
| Purchase Order Cycle Time | requisition_to_delivery | requisition | delivery | Last delivery minus earliest requisition |
| Purchase Order Cycle Time | placement_to_receipt | placement | receipt | Last receipt minus earliest order placement |
| Supplier Lead Times | placement_to_shipment | placement | shipment | Last shipment minus earliest order placement |
| Supplier Lead Times | acceptance_to_delivery | acceptance | delivery | Last delivery minus earliest PO acceptance |

Build one record per PO in the parent order:

- `po_id`, `order_id`
- the method's start key: one ISO date or timestamp
- the method's finish key: one or more ISO dates or timestamps (all partial shipments, deliveries or receipts)
- `<finish key>_complete`: true only after confirming that every line and quantity on that PO has completed that event

Check in this order:

1. The method is one of the two methods for the metric. Otherwise: "Choose <method A> or <method B>".
2. The unit is days (default), hours, minutes or seconds. Otherwise: "Unknown duration unit".
3. There is at least one PO record ("Expected purchase orders for a single order").
4. The expected number of distinct POs for the order is known and equals the number of records ("Incomplete or inconsistent PO count").
5. Every PO ID is present and non-blank ("Invalid PO ID") and unique ("Duplicate PO ID").
6. Every record belongs to the same non-blank parent order ("Use one parent order per job"). A record without `order_id` belongs to the job's group.
7. Every start and finish value is an ISO date or timestamp ("Invalid date or timestamp"). A trailing `Z` means UTC.
8. All values in the job are either dates only or all timestamps ("Mixed dates and timestamps"). A value without a `T` or space separator is a date only.
9. All timestamps either carry a time zone or none do ("Mixed time zone conventions").
10. Each PO's completion flag is true ("Unconfirmed final <finish key> for PO <po_id>") and it has at least one finish value ("Missing completion for PO <po_id>").
11. No finish value on a PO is earlier than that PO's start ("End precedes start").

Compute:

- start = earliest start across all POs
- end = latest finish across all POs
- value = (end − start) in seconds, divided by 86400 for days, 3600 for hours, 60 for minutes, 1 for seconds

Report start, end, elapsed value, method, PO count and parent order ID. Show dates only as `YYYY-MM-DD` when the inputs are dates only; otherwise show full timestamps.

Never average PO durations within an order and never divide by the number of POs or shipments. Average across parent orders only when the user asks, using completed orders for one method, and disclose coverage and open orders.

## Custom rules

Use a custom formula only when the user explicitly defines one for this analysis. Allowed operations: `+ - * /` on two values, and `sum, mean, median, min, max, count` on one list of numbers. Lists must be aggregated before arithmetic. Division by zero makes the result unavailable. The unit is only a label; include any requested scaling in the formula. Label the result as a user-defined variation.

## Result record

Report each job with:

- calculated ratio metrics: metric, group, unit, formula, value, ratio, numerator, denominator
- calculated timing metrics: metric, group, method, formula, unit, value, PO count, order ID, start, end
- unavailable: metric, group, and the reason from the rules above

## Check values

Use these known results to confirm the arithmetic approach when in doubt:

| Job | Inputs | Result |
|---|---|---|
| Supplier Defect Rate | 12 substandard, 400 inspected | 3% (ratio 0.03) |
| Supplier Defect Rate | 500 substandard, 400 inspected | unavailable: Count exceeds population |
| Inventory Aging, days | 250000.00 average cost, 900000.00 COGS, period_days 90 | 25 days |
| Inventory Carrying Cost | 55000 holding cost, 220000 inventory value | 25% |
| Inventory Turnover Ratio | 1200000 COGS, 300000 average inventory | 4 turns |
| Procurement ROI | 750000 savings, 250000 procurement cost | 3 (multiple), or 300% |
| Vendor Availability | 45 available, 50 orders | 90% |
| Emergency Purchase Ratio | 7.5 emergency, 140 total | unavailable: Counts must be nonnegative integers |
| Supplier Lead Times, acceptance_to_delivery, order A, 2 POs | A1 accepted 2026-03-01, delivered 2026-03-04 and 2026-03-06; A2 accepted 2026-03-02, delivered 2026-03-09; both complete | 8 days, 2026-03-01 to 2026-03-09 |
| Same order, A1 not confirmed complete | as above, A1 delivery_complete false | unavailable: Unconfirmed final delivery for PO A1 |
| Purchase Order Cycle Time, placement_to_receipt, hours | B1 placed 2026-03-01T08:00:00Z, received 2026-03-02T20:30:00Z, complete | 36.5 hours |
