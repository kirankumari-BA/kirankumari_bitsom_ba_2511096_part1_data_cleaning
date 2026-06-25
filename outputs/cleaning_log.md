# Cleaning Log — Order Data Cleaning & Validation

This log documents the cleaning and validation work done to transform
`data/raw_orders.xlsx` (932 records, 21 columns, unmodified) into
`data/cleaned_orders.xlsx`. All cleaning is formula-driven — every decision
below can be traced back to the original raw value and recalculates
automatically if the source data changes.

The log is organized into two parts: a summary against the seven required
reporting points, followed by a detailed step-by-step record of every
cleaning decision and the reasoning behind it.

---

# Part A — Summary

## 1. List of Issues Found

| # | Issue | Where |
|---|---|---|
| 1 | Inconsistent text formatting — extra spaces, double spaces, mixed casing | `customer_name`, `segment`, `region`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` |
| 2 | Four different date formats mixed within the same column | `order_date`, `ship_date` |
| 3 | Ship date earlier than order date | 22 rows |
| 4 | Missing values | `region` (26), `ship_mode` (22), `discount` (18) |
| 5 | Negative discount values | 16 rows |
| 6 | Unusually high discount values (above the normal range) | 15 rows |
| 7 | Discounts stored as percentage text instead of decimals (e.g. `"70%"`) | a handful of rows within issue #6 |
| 8 | Exact duplicate rows (every field identical) | 20 rows |
| 9 | Duplicate `order_id` values with conflicting data | 12 order_ids / 24 rows |
| 10 | Order/payment status combinations that should be excluded from completed-sales reporting | 312 rows |
| 11 | Recorded `sales`/`profit` not matching a fresh recalculation from `quantity`, `unit_price`, `discount`, and `cost` | 51 / 52 rows respectively |

## 2. Cleaning Actions Performed

- Trimmed leading/trailing spaces and collapsed internal double-spaces in
  all affected text fields; standardized casing to Title Case.
- Detected the date format of every cell (one of four known patterns) and
  converted all dates to a single consistent format.
- Filled missing `region` and `ship_mode` values with `"Unknown"`.
- Normalized discount values stored as percentage text (e.g. `"70%"` →
  `0.70`) so format issues didn't get confused with magnitude issues.
- Removed exact duplicate rows (kept the first occurrence only).
- Added 19 new calculated/flag columns (full list in Part B, §7) so every
  cleaning decision is visible and auditable directly in the spreadsheet,
  rather than hidden inside a one-off script.

## 3. Business Rules Applied

| Rule | Applied As |
|---|---|
| Missing `region` → fill as Unknown, flag in quality report | Done — `region_filled_flag` |
| Missing `ship_mode` → fill as Unknown, flag in quality report | Done — `ship_mode_filled_flag` |
| Missing `discount` → treat as 0 only if all other sales fields are valid, otherwise flag | Done — defaulted to 0 only where mathematically consistent (4 of 18 rows); the other 14 flagged |
| Negative / unusually high discount → flag as invalid | Done — `discount_validity_flag` |
| Cancelled / Failed / Refunded orders → excluded from completed-sales summary | Done — `is_completed_sale` requires `order_status = "Completed"` AND `payment_status = "Paid"` |
| Refunded orders → summarized separately | Done — `is_refunded_order` flag, reported separately in `pivot_summary.xlsx` |
| Ship date earlier than order date → flag as invalid shipping record | Done — `date_sequence_flag` |
| Exact duplicates → remove; conflicting duplicates → flag, never silently delete | Done — `is_exact_duplicate`, `duplicate_order_id_flag`, `record_action` |

## 4. Assumptions Made

- Slash-formatted dates are `MM/DD/YYYY` (US-style) — confirmed because the
  first number never exceeds 12 anywhere in the dataset.
- Dash-formatted dates are `DD-MM-YYYY` — confirmed because the first
  number goes up to 31 (impossible for a month).
- The maximum acceptable discount is **25%**, based on a clear, natural
  break in the data: legitimate discounts cluster at 0–25% (883 rows),
  while a separate, much smaller cluster (55–85%, 15 rows) has no business
  justification as a standard discount.
- A missing discount is defaulted to 0 only when `quantity × unit_price`
  already equals the recorded `sales` figure — never as a blanket default,
  since several rows had `sales` figures implying a discount had been
  applied even though the discount value itself was lost.
- "Completed sale" requires both `order_status = "Completed"` **and**
  `payment_status = "Paid"` — order status alone isn't a sufficient
  condition, because 2 rows in the data are "Completed" with a "Failed"
  payment.

## 5. Records Removed

**20 rows removed** — exact duplicates only (every one of the 21 original
fields identical to another row). Only the first occurrence of each was
kept; later identical copies are marked `"Remove - Exact Duplicate"` in the
`record_action` column.

No other records were removed. Rows with invalid discounts, sequence
errors, or conflicting duplicate data are **kept in the file** and flagged
instead (see §6) — nothing with ambiguous or disputed data was deleted.

## 6. Records Flagged

| Flag type | Count | Column |
|---|---|---|
| Conflicting duplicate order_id (kept, not deleted) | 24 | `record_action` = "Flag for Review - Conflicting Duplicate" |
| Invalid discount (negative, too high, or unresolvable missing) | 45 | `discount_validity_flag` ≠ "Valid" |
| Ship date before order date | 22 | `date_sequence_flag` = "Ship Before Order" |
| Missing region (filled, flagged) | 26 | `region_filled_flag` |
| Missing ship_mode (filled, flagged) | 22 | `ship_mode_filled_flag` |
| Sales calculation mismatch | 51 | `sales_calc_mismatch_flag` = "Mismatch" |
| Profit calculation mismatch | 52 | `profit_calc_mismatch_flag` = "Mismatch" |

**Overall per-row outcome** (`data_quality_flag`, which layers all of the
above by severity): **784 Clean**, **42 Warning**, **106 Invalid**, out of
932 total records.

## 7. Limitations of This Cleaning Process

- **14 rows have an unresolvable missing discount.** The recorded `sales`
  figure for these rows doesn't match `quantity × unit_price`, proving a
  non-zero discount was originally applied, but there is no way to recover
  what that discount actually was. `calculated_sales`, `calculated_profit`,
  and `profit_margin` are left blank for these rows rather than guessed at.
- **8 rows have a genuinely unexplained sales/profit mismatch** even after
  accounting for invalid discounts and conflicting duplicates — a data
  entry error is the most likely cause, but this cannot be confirmed or
  corrected from the data alone.
- **Conflicting duplicate order_ids (12 order_ids / 24 rows) are flagged,
  not resolved.** This cleaning process deliberately does not attempt to
  guess which of two conflicting versions of an order is "correct" — that
  decision requires access to the original source system and is left to a
  human reviewer.
- **The 25% discount threshold and the "Completed + Paid" sales
  definition are reasonable inferences from the data's own pattern, not
  values confirmed by the business.** If the company's actual discount
  policy or completed-sale definition differs from what was inferred here,
  the flagged counts in this log should be re-checked against that policy.
- **Date format detection assumes the four observed patterns are
  exhaustive.** All 932 dates in this file did match one of the four known
  formats, but a future data extract with a fifth, unseen format would not
  be parsed correctly without updating the detection logic.
- **This cleaning process validates internal consistency, not external
  truth.** For example, a row can pass every check in this log and still
  contain a typo in `unit_price` that happens to be internally consistent
  with `sales` — this process cannot catch errors that don't produce a
  detectable inconsistency.

---

# Part B — Detailed Cleaning Record

## B1. Text Field Standardization

**Fields cleaned:** `customer_name`, `segment`, `region`, `category`,
`sub_category`, `ship_mode`, `payment_status`, `order_status`.

**Issues found:** leading/trailing spaces, internal double-spaces (e.g.
`"Small  Business"`), and inconsistent casing (e.g. `"SMALL BUSINESS"`,
`"small business"`, `"  Small Business "` all referring to the same value).

**Decision:** Each field was trimmed, internal double-spaces collapsed to
single spaces, and the result converted to consistent Title Case using
`=PROPER(TRIM(SUBSTITUTE(value,"  "," ")))`.

**Fields checked but NOT modified:** `state` and `city` were inspected for
the same issues and found to already be clean and consistently formatted —
no transformation was applied to avoid introducing unnecessary changes.

---

## B2. Date Cleaning & Validation

**Fields cleaned:** `order_date`, `ship_date`.

**Issue found:** Dates were stored in four different text formats mixed
within the same column: `DD Mon YYYY` (e.g. `21 Jul 2024`), `MM/DD/YYYY`
(e.g. `08/31/2024`), `DD-MM-YYYY` (e.g. `28-11-2024`), and `YYYY-MM-DD`
(e.g. `2024-05-24`).

**Decision:** Format was identified deterministically per cell (using
delimiter and digit-position patterns — confirmed unambiguous by checking
that slash-format first values never exceed 12, while dash-format first
values range up to 31) and converted into a true Excel date, displayed as
`YYYY-MM-DD`.

**Validation added:**
- `order_date_valid` / `ship_date_valid` — flags any value that doesn't match
  one of the four known formats. Result: all 932 dates parsed successfully
  (0 invalid/unrecognized text values found).
- `date_sequence_flag` — flags rows where `ship_date` falls before
  `order_date` as `"Ship Before Order"` (an invalid shipping record). **22
  rows** were flagged this way; all other rows are marked `"OK"`.
- `shipping_delay_days` — calculated as `ship_date − order_date` for every
  row (range found: −4 to 8 days; negative values correspond exactly to the
  22 flagged rows above).

**Decision on invalid sequence rows:** these are flagged, not deleted or
auto-corrected, since we cannot know from the data alone whether the
order_date, the ship_date, or both are wrong.

---

## B3. Missing Value Handling

### Missing `region` (26 rows) and missing `ship_mode` (22 rows)
**Rule applied:** *Fill as Unknown and flag in quality report.*
**Decision:** Blank values were filled with the literal text `"Unknown"`.
A companion flag column (`region_filled_flag`, `ship_mode_filled_flag`)
records `"Filled - Was Missing"` for every row that was defaulted, so the
substitution is never silent or indistinguishable from genuine data.

### Missing `discount` (18 rows)
**Rule applied:** *Treat as 0 only if all other sales fields are valid;
otherwise flag.*
**Decision:** "Valid" was interpreted strictly — not merely "not blank," but
internally **consistent**: a missing discount is only defaulted to `0` if
`quantity × unit_price` already equals the recorded `sales` value (within a
rounding tolerance of ₹1), which is the mathematical signature of a true
zero-discount sale. Checking this was necessary because several rows with a
missing discount had a recorded `sales` figure that did **not** match
`quantity × unit_price`, meaning a non-zero discount was clearly applied
originally but the value was lost — defaulting those to 0 would have
silently understated the original discount and misrepresented the sale.
  - **4 of 18** rows were mathematically consistent with a 0% discount and
    were defaulted to `0` (`ORD-2024-10380`, `ORD-2025-10601`,
    `ORD-2024-10622`, `ORD-2024-10723`).
  - **14 of 18** rows were inconsistent and could not be safely defaulted;
    these are marked `"Missing - Cannot Default"` in `cleaned_discount` and
    `"Invalid - Missing - Cannot Default"` in `discount_validity_flag` for
    manual review.

---

## B4. Discount Validation

**Rules applied:** *Flag negative discounts and unusually high discounts as
invalid.*

**Decision on threshold:** The legitimate discount values in this dataset
cluster tightly at 0%, 5%, 10%, 15%, 20%, and 25% (883 of 932 rows). There is
a clear gap before the next group of values — 55%, 65%, 70%, 85% — which
appear in only 15 rows total and have no business justification as standard
order discounts. Based on this distribution, **25% was set as the maximum
allowed discount**, and any discount above that threshold is flagged as
unusually high.

**Additional cleaning:** A small number of discount values were stored as
text with a percent sign (e.g. `"70%"`) instead of a decimal — these were
normalized to decimal form (`0.70`) before validation so format differences
don't masquerade as separate issues from the magnitude issue.

**Results (`discount_validity_flag`):**
| Flag | Count | Meaning |
|---|---|---|
| Valid | 887 | Original 0–25% discounts (883) + 4 successfully defaulted to 0 |
| Invalid - Negative Discount | 16 | Negative discount values (e.g. −0.19) |
| Invalid - Unusually High Discount | 15 | Discounts above 25% (e.g. 0.55, 0.85) |
| Invalid - Missing - Cannot Default | 14 | Missing discount, not safely defaultable (see B3) |

Invalid discounts were **not corrected or removed** — they remain visible in
the data with their flag, since the correct value cannot be inferred and a
human (or upstream system owner) should review them.

---

## B5. Duplicate Handling

See `outputs/data_quality_report.xlsx` (sheet `2_Duplicate_Summary`) for
full counts and a row-by-row detail listing. Summary of the logic:

- **Exact duplicate rows** (all 21 original fields identical): only the
  first occurrence is kept; later copies are marked
  `"Remove - Exact Duplicate"`. **20 rows** were identified this way.
- **Duplicate order_id with conflicting data**: where the same `order_id`
  appears on rows that are *not* identical (e.g. different `sales` amount or
  `order_status`), every such row is marked
  `"Flag for Review - Conflicting Duplicate"` and **kept visible in the
  data** — conflicting records are never deleted automatically. **24 rows**
  were flagged this way.
- One order_id (`ORD-2024-10124`) had a mix of both situations — two rows
  that were exact copies of each other, plus a third row with genuinely
  different data. The exact-copy row was still marked for removal as
  redundant, while the two distinct rows were kept and flagged — removal and
  flagging are independent decisions, not mutually exclusive.

---

## B6. Order Status & Payment Status Rules

**Rules applied:** *Cancelled orders, failed payments, and non-completed
records should not contribute to the completed-sales summary. Refunded
orders must be summarized separately.*

**Decision:** A record is treated as a completed sale **only if**
`order_status = "Completed"` **and** `payment_status = "Paid"`. Both
conditions are required because the data contains 2 edge-case rows where
`order_status = "Completed"` but `payment_status = "Failed"` — a payment
that failed should not be counted as revenue regardless of how the order
itself was labeled. (Both of these edge-case rows also belong to the
conflicting-duplicate group flagged in B5, so they are already under review
for that reason as well.)

- `is_completed_sale` = `"Yes"` for **620 rows** (eligible for the completed
  sales summary); `"No"` for the remaining 312 rows (146 Cancelled, 164
  Returned, plus other Paid/Pending/Failed combinations that don't meet both
  conditions).
- `is_refunded_order` = `"Yes"` for **72 rows** (`payment_status = "Refunded"`),
  to be summarized separately from completed sales rather than excluded
  from the workbook entirely.

---

## B7. Calculated Fields Added

The following fields were added to `cleaned_orders.xlsx` as formulas (not
hardcoded values):

| Column | Description |
|---|---|
| `order_date_valid`, `ship_date_valid` | Format/parse validity check |
| `date_sequence_flag` | Flags `ship_date` earlier than `order_date` |
| `shipping_delay_days` | `ship_date − order_date`, in days |
| `is_exact_duplicate` | Marks redundant exact-copy rows |
| `duplicate_order_id_flag` | Classifies duplicate order_ids as exact-copy or conflicting |
| `record_action` | Final keep / remove / flag decision per row |
| `region_filled_flag`, `ship_mode_filled_flag` | Marks rows where a missing value was defaulted to "Unknown" |
| `cleaned_discount` | Standardized, validated discount value (numeric), or a text reason it couldn't be cleaned |
| `discount_validity_flag` | Valid / Negative / Unusually High / Missing-Unresolvable |
| `is_completed_sale` | Yes/No — eligible for completed-sales summary |
| `is_refunded_order` | Yes/No — eligible for the separate refunded-orders summary |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit ÷ calculated_sales` |
| `order_month` | Month number (1–12) extracted from the cleaned `order_date` |
| `order_year` | Year extracted from the cleaned `order_date` |
| `sales_calc_mismatch_flag` | Match / Mismatch / Cannot Check — compares recorded `sales` to `calculated_sales` |
| `profit_calc_mismatch_flag` | Match / Mismatch / Cannot Check — compares recorded `profit` to `calculated_profit` |
| `data_quality_flag` | Overall per-row status: Clean / Warning / Invalid (see B8) |

### Why `calculated_sales` is sometimes blank
For the 14 rows where the missing discount could not be safely defaulted
(see B3), there is no usable discount value to calculate from, so
`calculated_sales`, `calculated_profit`, and `profit_margin` are left blank
for those rows rather than guessing. This is intentional — silently
treating them as a 0% discount would understate the true discount that
was clearly applied (the recorded `sales` figure for those rows does not
match `quantity × unit_price`), and any other assumed discount value would
be fabricated. The original `sales`, `cost`, and `profit` columns from the
raw file remain untouched and available for these rows.

---

## B8. Overall Data Quality Flag

**Column:** `data_quality_flag` — a single per-row summary of every check
performed above, with three tiers:

- **Invalid** — the row has at least one issue serious enough that it
  should not be used in standard reporting without review: it's an exact
  duplicate marked for removal, part of a conflicting duplicate group, has
  an invalid discount (negative, unusually high, or an unresolvable missing
  value), an unparseable date, or a ship date before its order date.
- **Warning** — the row has no issue from the Invalid list, but at least
  one field (`region` or `ship_mode`) was missing and had to be filled with
  "Unknown." The row is usable, but the substitution should be kept in mind.
- **Clean** — none of the above; the row passed every check applied.

**Results:** 784 Clean, 42 Warning, 106 Invalid (out of 932 total).

The tiers are deliberately layered by severity (Invalid takes priority over
Warning) so that a row is never understated as merely a "Warning" if it
also has a more serious issue elsewhere.

---

## B9. Sales/Profit Calculation Mismatch Findings

`sales_calc_mismatch_flag` and `profit_calc_mismatch_flag` compare the
originally recorded `sales`/`profit` figures against the freshly
recalculated `calculated_sales`/`calculated_profit`. Results:

- **867 of 932** rows have a recorded `sales` that matches the recalculated
  value; **51** do not; **14** can't be checked (unresolvable discount).
- **866** rows match on profit; **52** do not; the same 14 can't be checked.

Tracing the mismatches: the great majority are simply downstream of the
invalid-discount rows already documented in B4 — once a negative or
unusually high discount feeds into the formula, the recalculated figure
naturally disagrees with whatever was originally recorded. A further 12 of
the remaining mismatches are explained by the conflicting duplicate
order_ids in B5 (one of the two conflicting versions of an order typically
carries the figure that doesn't reconcile).

After accounting for both of those explanations, **8 rows** remain as
genuinely unexplained mismatches — a valid discount, no duplicate conflict,
yet the recorded sales figure still doesn't equal
`quantity × unit_price × (1 − discount)`. These are listed in
`outputs/data_quality_report.xlsx` (sheet `6_Calc_Mismatch_Summary`) for
manual review, since the discrepancy is more likely a data entry error in
the original `sales` column than something this cleaning process can
correct with confidence.

---

## B10. Pivot Summary Notes

`outputs/pivot_summary.xlsx` (Task 8) uses `calculated_sales` /
`calculated_profit`, restricted to `is_completed_sale = "Yes"`, for all
revenue-based pivots (region, category/sub-category, segment) — consistent
with the business rule that non-completed records should not contribute to
completed-sales reporting. Order-count and refund/cancel/fail pivots
intentionally use all records, since they measure operational volume, not
revenue.
