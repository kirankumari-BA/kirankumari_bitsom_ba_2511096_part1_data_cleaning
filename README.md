# Retail Order Data Cleaning, Validation & Reporting

## Problem Summary

A retail company exports order-level sales data from multiple internal
systems, and the resulting file has the usual problems of merging several
systems together: inconsistent text formatting, mixed date formats,
duplicate records, missing values, invalid discounts, calculation
mismatches, and inconsistent order statuses. This project cleans that raw
export into an analysis-ready dataset, validates it against a defined set
of business rules, documents every cleaning decision made along the way,
and produces summary reports (a data quality report and a set of pivot
summaries) suitable for business review — all built with live Excel
formulas rather than one-off hardcoded numbers, so the workbooks stay
correct if the underlying data changes.

## Dataset Description

- **Source file:** `data/raw_orders.xlsx` — 932 order-level records, 21
  columns, exported from multiple internal systems.
- **Date range:** January 2024 – October 2025.
- **Scope:** 855 unique customers, 895 unique products, across 4 regions,
  3 product categories (13 sub-categories), 4 customer segments, and 4
  shipping modes.
- **Columns:** order identifiers and dates, customer details, product and
  category details, shipping mode, quantity/pricing/discount/sales/
  cost/profit figures, and payment/order status.
- **Known issues on arrival:** inconsistent text casing and spacing, four
  different date formats mixed within the same columns, missing values in
  `region`/`ship_mode`/`discount`, invalid discount values, duplicate
  records (both exact copies and conflicting versions of the same order),
  and sales/profit figures that don't always reconcile with quantity,
  price, discount, and cost.

## Tools Used

- **Microsoft Excel file format (.xlsx)** for every input/output file.
- **Excel formulas** (TRIM, SUBSTITUTE, PROPER, DATE/DATEVALUE, IF,
  COUNTIF/COUNTIFS, SUMIFS, MATCH) for all cleaning, validation, and
  summary logic — no value was hardcoded; everything recalculates from the
  raw data.
- **LibreOffice Calc** (headless) for formula recalculation and error
  checking, and for generating the screenshot previews in this README.
- **Python (pandas/openpyxl)** used only to construct the workbook
  structures and formulas programmatically and to independently verify
  every result against the formulas before publishing — not used to
  compute or hardcode any final reported number.

## Cleaning Steps Performed

1. **Text standardization** — trimmed leading/trailing spaces, collapsed
   internal double-spaces, and standardized casing across
   `customer_name`, `segment`, `region`, `category`, `sub_category`,
   `ship_mode`, `payment_status`, and `order_status`. (`state` and `city`
   were checked and found already clean — left untouched.)
2. **Date cleaning** — detected which of four mixed formats each
   `order_date`/`ship_date` value used and converted all of them to one
   consistent date format. Added validity checks, a ship-before-order
   sequence flag, and a `shipping_delay_days` column.
3. **Missing value handling** — filled missing `region`/`ship_mode` with
   `"Unknown"` (flagged); defaulted missing `discount` to 0 only where the
   math supported it, flagged the rest.
4. **Discount validation** — normalized percentage-text discounts to
   decimals, then flagged negative and unusually high (>25%) discounts as
   invalid.
5. **Duplicate handling** — removed exact duplicate rows (kept first
   occurrence); flagged — never silently deleted — duplicate `order_id`s
   with conflicting data.
6. **Order/payment status rules** — defined a "completed sale" as
   `order_status = Completed` AND `payment_status = Paid`; separated
   refunded orders into their own summary.
7. **Calculated fields** — added `cleaned_discount`, `calculated_sales`,
   `calculated_profit`, `profit_margin`, `order_month`, `order_year`,
   calculation-mismatch flags, and an overall `data_quality_flag`
   (Clean / Warning / Invalid) per row.

Full detail and reasoning for every step is in `outputs/cleaning_log.md`.

## Business Rules Applied

| Rule | Applied As |
|---|---|
| Missing `region` → fill as Unknown, flag in quality report | `region_filled_flag` |
| Missing `ship_mode` → fill as Unknown, flag in quality report | `ship_mode_filled_flag` |
| Missing `discount` → 0 only if other sales fields are valid, else flag | Checked against `quantity × unit_price` vs. recorded `sales` |
| Negative / unusually high discount → flag as invalid | `discount_validity_flag` (threshold: 25%) |
| Cancelled / Failed / non-completed → excluded from completed-sales summary | `is_completed_sale` requires Completed + Paid |
| Refunded orders → summarized separately | `is_refunded_order`, reported on its own in the pivot summary |
| Ship date earlier than order date → flag as invalid | `date_sequence_flag` |
| Duplicates → remove exact copies; flag (never silently delete) conflicts | `is_exact_duplicate`, `duplicate_order_id_flag`, `record_action` |

## Summary of Data Quality Issues Found

| Issue | Count |
|---|---|
| Missing `region` (filled as Unknown) | 26 |
| Missing `ship_mode` (filled as Unknown) | 22 |
| Missing `discount` — safely defaulted to 0 | 4 |
| Missing `discount` — could not be defaulted, flagged | 14 |
| Negative discount | 16 |
| Unusually high discount (>25%) | 15 |
| Exact duplicate rows (removed) | 20 |
| Duplicate `order_id` with conflicting data (flagged, kept) | 24 rows / 12 order_ids |
| Ship date before order date | 22 |
| Sales figure mismatch vs. recalculated value | 51 |
| Profit figure mismatch vs. recalculated value | 52 |

**Overall record outcome:** 784 Clean, 42 Warning, 106 Invalid — out of 932
total records. Full breakdown, logic, and detail rows are in
`outputs/data_quality_report.xlsx`.

## Summary of Final Pivot Reports

`outputs/pivot_summary.xlsx` contains 6 pivot-style summaries (completed
sales only, where revenue is involved):

1. **Sales & profit by region** — South leads on total sales (₹16.0L);
   East has the strongest margin among the four named regions (29.9%).
2. **Sales & profit by category/sub-category** — Technology is the largest
   category by both sales (₹21.8L) and profit (₹6.0L); Copiers is the
   single best-performing sub-category.
3. **Order count by ship mode** — Standard Class is the most-used mode
   (246 orders, 26.4% of all orders).
4. **Profit margin by segment** — Corporate customers have the best margin
   (29.3%); Consumer the lowest (25.9%).
5. **Refunded/cancelled/failed orders by region** — North has the most
   combined issues (90), driven mainly by cancellations (49).
6. **Monthly sales trend** — sales fluctuate month to month with no single
   dominant seasonal pattern across the Jan 2024–Oct 2025 window; February
   2025 was the strongest month on record (₹3.87L).

## Key Business Insights

- **Overall completed-sales profit margin is 28.3%**, on ₹59.97L in
  completed sales and ₹16.96L in profit.
- **South generates the most revenue, but East and West run more
  efficiently** — South's margin (24.5%) lags the other named regions
  (28–30%), worth investigating (possibly discount-driven).
- **Corporate and Home Office customers are the most profitable segments**
  by margin, while Consumer, despite being a meaningful volume driver, has
  the weakest margin of the four.
- **North has a disproportionate cancellation rate** relative to its order
  volume compared to other regions, and may be worth a closer operational
  look.
- **106 of 932 records (11.4%) need attention before being trusted in a
  report** — mostly invalid discounts and duplicate conflicts — so any
  number pulled directly from the raw file without this cleaning process
  would already be off by a measurable amount.

## Assumptions and Limitations

**Assumptions:**
- Slash-formatted dates are `MM/DD/YYYY`; dash-formatted dates are
  `DD-MM-YYYY` — both confirmed unambiguously from the numeric ranges
  present in the data.
- Maximum acceptable discount is 25%, based on a clear natural break
  between legitimate values (0–25%) and a separate, much smaller cluster
  of clearly anomalous ones (55–85%).
- A "completed sale" requires both `order_status = Completed` **and**
  `payment_status = Paid` — order status alone isn't sufficient.
- A missing discount is only defaulted to 0 when the math proves it (
  `quantity × unit_price` already equals the recorded `sales`) — never as
  a blanket default.

**Limitations:**
- 14 rows have a missing discount that cannot be recovered or safely
  assumed; their calculated sales/profit/margin are left blank rather than
  guessed at.
- 8 rows have a genuinely unexplained sales/profit mismatch even after
  accounting for invalid discounts and duplicate conflicts — most likely a
  data entry error that this process cannot confirm or correct.
- Conflicting duplicate order_ids (12 order_ids / 24 rows) are flagged for
  human review, not automatically resolved — deciding which version is
  correct requires access to the original source system.
- The 25% discount threshold and the "Completed + Paid" sales definition
  are reasonable inferences from the data's own pattern, not values
  confirmed directly by the business — they should be validated against
  actual company policy.
- This process checks internal consistency, not external truth — a row
  can pass every check here and still contain an error that happens not to
  produce a detectable inconsistency.

Full reasoning for every assumption and limitation is in
`outputs/cleaning_log.md`.

## Screenshots Included

| File | Shows |
|---|---|
| `screenshots/raw_data_preview.png` | The raw dataset before any cleaning — mixed date formats, inconsistent casing, etc. |
| `screenshots/cleaned_data_preview.png` | The cleaned dataset with calculated/flag columns, including examples of a filled-missing-value row, an invalid-discount row, a flagged duplicate, and a removed duplicate |
| `screenshots/pivot_summary_1.png` | Pivot summary 1 — Sales and Profit by Region |
| `screenshots/pivot_summary_2.png` | Pivot summary 5 — Refunded / Cancelled / Failed Orders by Region |

---

## Repository Structure

```text
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          # Original file, unmodified
│   └── cleaned_orders.xlsx      # Cleaned + validated + calculated columns
├── outputs/
│   ├── data_quality_report.xlsx # 8-sheet quality report
│   ├── pivot_summary.xlsx       # 8-sheet pivot summary report
│   └── cleaning_log.md          # Full cleaning decisions & reasoning
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

All files above are present and non-empty. `data/raw_orders.xlsx` is kept
byte-for-byte identical to the original source file; all cleaning work was
performed exclusively in `data/cleaned_orders.xlsx` and the two `outputs/`
workbooks, both of which are fully formula-driven and recalculate with
zero formula errors.
