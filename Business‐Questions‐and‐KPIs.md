Business Questions and KPIs
This project focuses on 5 questions that directly help me make better decisions as a self-employed delivery driver in Surrey, BC.

Question 1 — What is my real effective hourly rate?

Why this matters: Base pay looks good on screen but hides time spent waiting at restaurants, driving back from out-of-zone deliveries, and sitting idle between orders. The effective hourly rate is the single most honest number about how much my time is actually worth on any given shift.

Data source: Weekly earnings emails (Dec 15 – Mar 30, ~15 weeks)

KPIs:
KPI                          | Formula                          | Example
---------------------------- | -------------------------------- | ---------
Weekly effective hourly rate | net_pay ÷ (engaged_minutes ÷ 60) | $19.40/hr
Mileage pay contribution     | mileage_pay ÷ net_pay × 100      | 22% of income
True net after fuel          | net_pay − (engaged_km × $0.20)   | ~$139/week
Best week hourly rate        | MAX(weekly hourly rate)          | TBD
Worst week hourly rate       | MIN(weekly hourly rate)          | TBD

SQL query:
SELECT
    week_start_date,
    net_pay,
    engaged_minutes,
    engaged_km,
    ROUND(net_pay / (engaged_minutes / 60), 2) AS hourly_rate,
    ROUND(mileage_pay / net_pay * 100, 1) AS mileage_pct,
    ROUND(net_pay - (engaged_km * 0.20), 2) AS net_after_fuel
FROM weekly_earnings
ORDER BY week_start_date;

Visualization: Line chart of weekly hourly rate over time. Bar chart comparing work_earnings vs mileage_pay vs tips per week.
---------------------------------------------------------------------------------------------------------------------------------------
Question 2 — Which day and time combination earns the most per hour?

Why this matters: Not all busy hours are equal. Friday dinner may feel busy but Saturday lunch might pay more per hour. This tells me exactly which shifts are worth showing up for — turning a gut feeling into a data-backed schedule.

Data source: Delivery CSV (all 4 months) + weekly earnings emails

KPIs:
KPI                          | Formula                                    | Example
---------------------------- | ------------------------------------------ | --------------------------
Order volume by day+time     | COUNT(*) GROUP BY day_of_week, time_bucket | Saturday Dinner: 28 orders
Avg active mins by time slot | AVG(active_minutes) GROUP BY time_bucket   | Lunch: 19 min avg
Restaurant wait by time slot | AVG(restaurant_wait) GROUP BY time_bucket  | Dinner: 14 min wait
Busiest hour of day          | COUNT(*) GROUP BY hour_of_day              | 6pm–8pm most orders

SQL query:
SELECT
    day_of_week,
    time_bucket,
    COUNT(*) AS total_orders,
    ROUND(AVG(active_minutes), 1) AS avg_active_mins,
    ROUND(AVG(restaurant_wait), 1) AS avg_wait_mins,
    ROUND(AVG(subtotal_dollars), 2) AS avg_order_value
FROM deliveries
GROUP BY day_of_week, time_bucket
ORDER BY total_orders DESC;

Visualization: Heatmap — day of week (rows) × time bucket (columns), color = order volume. Darker = busier.
Shown in: Tableau dashboard and R Shiny heatmap tab.
---------------------------------------------------------------------------------------------------------------------------------------
Question 3 — Which restaurants are actually worth picking up from?

Why this matters: Some restaurants pay $14 but make me wait 25 minutes inside.Others pay $10 but I am in and out in 4 minutes. Raw earnings lie - earnings per active minute tells the truth about which restaurants are genuinely efficient.

Data source: Per-order earnings (Feb 23 – Mar 30) joined to delivery CSV

KPIs:
KPI                        | Formula                                  | Example
-------------------------- | ---------------------------------------- | ---------------------
Earnings per active minute | AVG(doordash_pay ÷ active_minutes)       | McDonald's: $0.52/min
Average tip by restaurant  | AVG(tip_amount) GROUP BY brand_name      | TBD
Tip rate                   | tipped_orders ÷ total_orders × 100       | TBD
Average restaurant wait    | AVG(restaurant_wait) GROUP BY brand_name | TBD
Total orders by restaurant | COUNT(*) GROUP BY brand_name             | TBD

SQL query:
SELECT
    brand_name,
    COUNT(*) AS total_orders,
    ROUND(AVG(p.doordash_pay), 2) AS avg_base_pay,
    ROUND(AVG(p.tip_amount), 2) AS avg_tip,
    ROUND(AVG(d.active_minutes), 1) AS avg_active_mins,
    ROUND(AVG(d.restaurant_wait), 1) AS avg_wait_mins,
    ROUND(AVG(p.doordash_pay / NULLIF(d.active_minutes, 0)), 3) AS earnings_per_min,
    ROUND(SUM(CASE WHEN p.tip_amount > 0 THEN 1 ELSE 0 END)
          * 100.0 / COUNT(*), 1) AS tip_rate_pct
FROM deliveries d
JOIN per_order_earnings p
    ON d.date = p.dash_date AND d.brand_name = p.store_name
GROUP BY brand_name
HAVING COUNT(*) >= 3
ORDER BY earnings_per_min DESC;

Note on data: Restaurant analysis covers Feb 23 – Mar 30 only (~5–6 weeks) because per-order earnings data is only available for that period. Results are based on repeated visits to the same stores during that window.

Visualization: Horizontal bar chart ranked by earnings per minute.
Scatter plot: avg wait time (x-axis) vs avg earnings (y-axis).
---------------------------------------------------------------------------------------------------------------------------------------
Question 4 — What is the true cost of out-of-zone deliveries?

Why this matters: When an order takes me outside Surrey, DoorDash does NOT send me an order on the way back. I drive back empty — dead kilometres with no pay. This question measures whether out-of-zone orders are actually worth it after accounting for the return trip.

How zone_type is defined:Added manually to delivery CSV during cleaning:
in-zone = delivery stays within Surrey neighbourhoods
out-of-zone = dropoff address outside Surrey

Data source: Delivery CSV with manually tagged zone and zone_type columns

KPIs:
KPI                         | Formula                                  | Example
--------------------------- | ---------------------------------------- | ---------------------
Avg active mins: in vs out  | AVG(active_minutes) by zone_type         | TBD
Avg subtotal: in vs out     | AVG(subtotal_dollars) by zone_type       | TBD
Order count by zone         | COUNT(*) GROUP BY zone                   | TBD
Busiest zone                | MAX(count) by zone                       | TBD 
Avg restaurant wait by zone | AVG(restaurant_wait) GROUP BY zone       | TBD

SQL query:
SELECT
    zone_type,
    zone,
    COUNT(*) AS total_orders,
    ROUND(AVG(active_minutes), 1) AS avg_active_mins,
    ROUND(AVG(restaurant_wait), 1) AS avg_wait_mins,
    ROUND(AVG(subtotal_dollars), 2) AS avg_order_value,
    ROUND(AVG(TOTAL_ITEM_COUNT), 1) AS avg_items
FROM deliveries
WHERE zone IS NOT NULL
GROUP BY zone_type, zone
ORDER BY zone_type, total_orders DESC;

Visualization: Side-by-side bar chart: in-zone vs out-of-zone by active minutes and order value.
Map: folium heatmap of delivery locations across Surrey zones.
---------------------------------------------------------------------------------------------------------------------------------------
Question 5 — Can I predict whether an order will have a good tip?

Why this matters: Tips are hidden before I accept an order. But patterns exist — certain zones, times, and restaurants tip more consistently. A machine learning model finds those patterns in my historical data.

Data source: Per-order earnings (Feb 23 – Mar 30) — ~80–150 orders

Note on dataset size: This is a small dataset for ML. The model will run and produce feature importance results, but R² may be modest. The notebook documents this limitation and explains what more data would enable.

Features used to predict tip:
Feature          | Type        | Why included
---------------- | ----------  | -------------------------------
brand_name       | categorical | Some restaurants tip better
zone             | categorical | Neighbourhood wealth patterns
time_bucket      | categorical | Dinner tips more than lunch 
day_of_week      | categorical | Weekend vs weekday 
hour_of_day      | numeric     | Finer time signal
subtotal_dollars | numeric     | Larger orders may tip more
TOTAL_ITEM_COUNT | numeric     | Order complexity
active_minutes   | numeric     | Longer delivery = bigger effort

Models compared:
Model             | Purpose
----------------- | -----------------------------------------
Linear Regression | Baseline — simple, interpretable
Random Forest     | Main model — captures non-linear patterns
Gradient Boosting | Alternative — compare to Random Forest

KPIs:
KPI                       | What it measures
------------------------- | ---------------------------------------
MAE (Mean Absolute Error) | Average dollar error in tip prediction
R² score                  | % of tip variation the model explains
Top feature importance    | Which factor predicts tip amount most

Summary Table:
Q | Question         | Primary KPI                      | Data source
- | ---------------- | -------------------------------- | -------------------------
1 | Real hourly rate | net_pay ÷ engaged_hours          | Weekly emails
2 | Best day + time  | Order volume by day × time       | Delivery CSV
3 | Best restaurant  | Earnings per active minute       | Per-order + delivery CSV
4 | Out-of-zone cost | Active mins and value: in vs out | Delivery CSV + zone tags
5 | Tip prediction   | Model MAE and R²                 | Per-order earnings





