# Arena Breakout Mobile Live Market Prices

Automated snapshots of Arena Breakout Mobile in-game market prices, updated every 6 hours.

## Files
- `live_prices.json`: JSON object keyed by `item_id` containing `name`, `avg_price`, `real_avg_price`, `standard_price`, `on_the_shelf`, `min_price_scale`, `max_price_scale`, and `updated_at` (UTC ISO-8601).
- `prices.csv`: Flat CSV export sorted by `item_id`.
- `meta.json`: Last update timestamp, item counts, and server pricing cycle timestamps.

## Example (`live_prices.json`)
```json
{
  "301060024": {
    "avg_price": 18728,
    "item_id": "301060024",
    "max_price_scale": 1.5,
    "min_price_scale": 0.5,
    "name": "6B13 Body Armor",
    "on_the_shelf": 1,
    "real_avg_price": 28051,
    "standard_price": 9857,
    "updated_at": "2026-11-28T14:42:00+00:00"
  }
}
```
