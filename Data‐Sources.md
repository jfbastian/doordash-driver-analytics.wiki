# Data Sources

## Source 1 — Delivery CSV (dasher_delivery_information)
- Date range: Dec 2025 – Mar 2026
- How obtained: Downloaded from drive.doordash.com
- Columns: ORDER_CREATED_TIME, ACTUAL_PICKUP_TIME, ACTUAL_DELIVERY_TIME, STORE_NAME, TOTAL_ITEM_COUNT, SUBTOTAL_IN_CENTS, ORDER_STATUS
- Limitation: No earnings data — only customer subtotal, not my pay

## Source 2 — Weekly earnings email summaries
- Date range: Dec 15, 2025 – Mar 30, 2026 (~15 weeks)
- How obtained: DoorDash sends weekly email "summary of your earnings"
- Columns: engaged_minutes, engaged_km, work_earnings, mileage_pay, pay_adjustment, tips, deductions, net_pay
- Note: BC-specific mileage pay is a significant income component
  (approximately 20–22% of weekly net pay)

## Source 3 — Per-order earnings (Dasher app)
- Date range: Feb 23, 2026 – Mar 30, 2026
- How obtained: Manually collected from the Dasher app by navigating to Earnings → Earnings History → selecting the week → selecting individual dash sessions to view DoorDash offers.
- Columns: dash_date, store_name, doordash_pay, tip_amount, active_minutes, dash_minutes, idle_minutes
- Limitation: Only the most recent 5–6 weeks of earnings history are available in the Dasher app, resulting in a dataset of approximately 80–150 orders.
- Used for: Q3 restaurant efficiency, Q5 tip prediction ML model

## Source 4 — Monthly net totals
- Date range: Dec 2025 – Mar 2026 (4 months)
- How obtained: Manually noted from the monthly earnings summaries in the Dasher app.
- Used for: Validation — monthly totals should match sum of weekly emails

## Important note on BC mileage pay
DoorDash Canada pays dashers in BC a per-km mileage rate on top of base pay and tips.
My total earnings formula is:
total_earnings = work_earnings + mileage_pay + tips + pay_adjustment