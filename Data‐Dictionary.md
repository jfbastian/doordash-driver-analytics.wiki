# Data Dictionary

## Columns from DoorDash delivery CSV
| Column               | Type     | Description | Example |
|----------------------|----------|---------------------------------|---------------------|
| ORDER_CREATED_TIME   | datetime | When customer placed order      | 2025-12-23 00:02:18 |
| ACTUAL_PICKUP_TIME   | datetime | When I picked up the food       | 2025-12-23 00:15:46 |
| ACTUAL_DELIVERY_TIME | datetime | When I completed delivery       | 2025-12-23 00:27:20 |
| STORE_NAME           | text     | Restaurant name + location code | PC Express (SRY-51) |
| TOTAL_ITEM_COUNT     | integer  | Number of items in order        | 4                   |
| SUBTOTAL_IN_CENTS    | float    | Customer food total in cents    | 1250.0 = $12.50     |
| ORDER_STATUS         | text     | Final order status              | Order Delivered     |

## Columns from weekly earnings emails
| Column          | Type    | Description                   | Example    |
|-----------------|---------|-------------------------------|------------|
| week_start_date | date    | Monday of that week           | 2025-12-15 |
| engaged_minutes | integer | Total active delivery minutes | 346        |
| engaged_km      | float   | Total km driven on deliveries | 103        |
| work_earnings   | float   | DoorDash base pay             | 82.13      |
| mileage_pay     | float   | BC per-km compensation        | 36.12      |
| pay_adjustment  | float   | Pay corrections that week     | 41.64      |
| tips            | float   | All customer tips that week   | 2.00       |
| deductions      | float   | Any deductions                | 0.00       |
| net_pay         | float   | Actual take-home              | 161.89     |

## Columns added by cleaning script
| Column           | Formula                                   | Example    |
|------------------|-------------------------------------------|------------|
| active_minutes   | ACTUAL_DELIVERY_TIME − ACTUAL_PICKUP_TIME | 23         |
| restaurant_wait  | ACTUAL_PICKUP_TIME − ORDER_CREATED_TIME   | 14         |
| hour_of_day      | hour from ACTUAL_PICKUP_TIME              | 18         |
| day_of_week      | day name from ACTUAL_PICKUP_TIME          | Saturday   |
| time_bucket      | Morning/Lunch/Afternoon/Dinner/Late Night | Dinner     |
| week_number      | ISO week from ACTUAL_PICKUP_TIME          | 52         |
| month            | month name                                | December   |
| subtotal_dollars | SUBTOTAL_IN_CENTS ÷ 100                   | 12.50      |
| zone             | manually tagged neighbourhood             | Guildford  |
| zone_type        | in-zone or out-of-zone                    | in-zone    |
| brand_name       | store name with location code stripped    | PC Express |

