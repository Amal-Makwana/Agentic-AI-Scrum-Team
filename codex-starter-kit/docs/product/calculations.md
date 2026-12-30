# Calculation and validation rules

These are starting defaults. Change them at the backlog gate if you disagree.

## Valuation
- Valuation date = latest date in the price data.
- Value = quantity × close. Cost = quantity × cost_per_unit.
- Gain = value − cost. Gain % = gain ÷ cost × 100. If cost is zero, show "n/a".

## Allocation
- Group value = sum of values in the group. Share = group value ÷ total value × 100.
- Each share is rounded on its own, so shares may add to 99.99 or 100.01. Do not adjust them.

## Performance
- Version 1 assumes today's holdings were held, unchanged, for the whole period. The screen must say so.
- Portfolio value on a date = sum of quantity × close on that date.
- Return to a date = value on date ÷ value on first date − 1, as a %.
- Benchmark (`BENCH`) return uses the same formula on its price.
- Difference = portfolio return − benchmark return, in percentage points.

## Precision
`BigDecimal`. Do not round intermediate values. Divide with at least 10 decimal places. Round output to 2 places, HALF_UP.

## File validation
- quantity: number greater than 0. cost_per_unit: number, 0 or more.
- All columns required. A symbol appears once.
- Every symbol needs a price on the valuation date.
- A file with no holdings is rejected.
- If any row is bad, reject the whole file and list every problem with its row number.
