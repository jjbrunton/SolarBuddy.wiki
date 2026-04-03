# Solar Forecast

SolarBuddy can integrate PV generation forecasts from [forecast.solar](https://forecast.solar/) to improve charge/discharge planning. When the planner knows how much solar energy to expect, it can make smarter decisions about when to charge from the grid and when to rely on solar.

## How It Helps

Without a PV forecast, the planner only considers tariff rates and current battery SOC. With a forecast:

- The planner can skip a cheap charge slot if solar is expected to fill the battery for free later
- Smart Discharge can time sell-back windows more accurately, knowing when solar will recharge the battery
- The SOC projection throughout the day becomes more accurate

## Setup

1. Go to **Settings > Solar Forecast**
2. Enable **PV Forecast**
3. Enter your solar panel details:

| Setting | Description | Default | How to Find |
|---------|-------------|---------|-------------|
| **Latitude** | Your location's latitude | (empty) | Search your address on Google Maps, right-click for coordinates |
| **Longitude** | Your location's longitude | (empty) | Same as above |
| **Declination** | Panel tilt angle in degrees (0 = flat, 90 = vertical) | `35` | Check your installation docs or measure the roof pitch |
| **Azimuth** | Panel compass direction (-180 to 180, where 0 = south, -90 = east, 90 = west) | `0` (south) | Check which direction your panels face |
| **kWp** | Total installed peak power in kilowatts | (empty) | Check your installation certificate or inverter specs |

4. Click **Save Settings**

## How It Works

SolarBuddy fetches forecasts from the free [forecast.solar API](https://forecast.solar/), which requires no account or API key.

- Forecasts are fetched automatically when data becomes stale (older than 2 hours)
- The forecast provides hourly watt estimates, which SolarBuddy interpolates to 30-minute slots to match the Agile tariff grid
- Three confidence levels are available: **P10** (pessimistic), **Estimate** (mean), and **P90** (optimistic)
- The confidence level used for planning can be set in Settings (default: Estimate)

### Confidence Levels

| Level | Meaning | Use Case |
|-------|---------|----------|
| **P10** | 90% chance of at least this much generation | Conservative planning --- minimises risk of under-charging |
| **Estimate** | Expected average generation | Balanced approach (default) |
| **P90** | Only 10% chance of this much generation | Aggressive --- may skip grid charging in favour of optimistic solar predictions |

## Forecast on the Dashboard

When enabled, the **Solar Forecast** widget appears on the dashboard showing predicted generation for the current and next day as a chart. This lets you see at a glance whether to expect a sunny or cloudy day and how that affects your plan.

## Manual Refresh

You can force a forecast refresh from the **Dashboard** or via the API:

```bash
curl -X POST http://localhost:3000/api/forecast
```

The API will only fetch new data if the current forecast is older than 2 hours, unless you add `?force=true`.

## Tips

- **Start with the Estimate confidence level** --- P10 is very conservative and may lead to more grid charging than necessary
- **Check accuracy over a few days** --- compare the forecast widget to your actual PV generation on the Live Gauges to see how well forecast.solar works for your location and panel setup
- **Azimuth matters** --- an incorrect azimuth will shift the predicted generation curve relative to the actual peak, reducing planning accuracy
- **Multi-array systems** --- if you have panels on multiple roof faces, enter the combined kWp and an average azimuth. For more accuracy, forecast.solar's paid tiers support multi-plane configurations, but SolarBuddy currently uses the single-plane free API

## See Also

- [[Charging Strategies]] --- how forecasts improve slot selection
- [[Smart Discharge and Peak Protection]] --- how forecasts improve discharge timing
- [[Dashboard Guide]] --- the Solar Forecast dashboard widget
