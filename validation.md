# Validation results

| Test | Result |
|---|---|
| Source row count | 720 |
| Duplicate order IDs | 0 |
| Missing source values | 0 |
| Non-positive quantities | 0 |
| Discounts outside 0–100% | 0 |
| All-region KPI comparison to independent computation | All 6 match |
| North-region selector test | All 6 match |
| Source quantity +1 then restored | All 6 recomputed values match independently |
| Month, category, region and product aggregates | All 56 displayed values match independently |
| Checks sheet | 5/5 OK |
| Saved workbook formula cells | 3,600 transaction formula cells present |
| Cached formula errors | 0 |
| Workbook re-open, file integrity, table, charts, dropdown | Verified |
| Native desktop Excel | Not available; desktop-specific behavior not tested |

The screenshots are generated from the actual workbook. Notes: changes to data are checked against the fixed original baseline values. The workbook uses bounded formulas for the 720 rows and does not claim to automatically include appended rows.
