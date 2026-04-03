# Dashboard Guide

The dashboard is SolarBuddy's main screen. It gives you an at-a-glance view of your solar system through five widgets, with live data streamed from your inverter via MQTT.

![Dashboard](https://raw.githubusercontent.com/jjbrunton/SolarBuddy/main/docs/images/dashboard.png)

## Dashboard Widgets

### Live Gauges

Shows real-time readings from your inverter:

- **Battery SOC** --- current state of charge as a percentage
- **PV Power** --- how much power your solar panels are generating right now
- **Grid Power** --- power being imported from or exported to the grid
- **Load Power** --- your household's current electricity consumption

### Energy Flow Diagram

A visual representation of where energy is flowing in your system right now:

- Solar panels to battery (solar charging)
- Solar panels to load (direct solar use)
- Battery to load (discharging)
- Grid to battery (grid charging)
- Grid to load (grid import)
- Battery/solar to grid (export)

Active flows are highlighted; inactive paths are dimmed.

### Current Rate Card

Shows your current Octopus Agile tariff information:

- **Active slot** --- the current half-hour rate in p/kWh
- **Next slot** --- what the rate will be in the next half-hour period
- **Low/Average benchmarks** --- reference points from the currently loaded rates

Click this card to jump to the full **Energy Rates** page.

### Rate Chart

A visual chart of Agile rates across the day, with colour-coded overlays showing:

- **Charge slots** (green) --- planned grid charging windows
- **Discharge slots** (red/orange) --- planned sell-back windows
- **Hold slots** (blue) --- periods where the battery is being preserved

Click the chart to jump to the full **Energy Rates** page for a more detailed view.

### Upcoming Charges

A list of the next scheduled charge or discharge windows, showing:

- Start and end times
- Expected action (charge, discharge)
- Average slot price

If no charge plan exists yet (for example, before rates have been published), this section will show an empty state.

### Solar Forecast (Optional)

If you have enabled PV forecasting (see [[Solar Forecast]]), this widget shows the predicted solar generation for the current and next day.

## Other Pages

Use the sidebar to navigate to other areas of SolarBuddy:

| Page | Purpose |
|------|---------|
| **Schedule** | Slot-by-slot charge plan with planner reasoning and manual override controls |
| **Energy Rates** | Full Agile tariff visualization with charge/discharge/hold overlays |
| **Savings** | Analytics showing your cost savings compared to flat-rate tariffs |
| **Simulation** | Test charging strategies without sending commands to your inverter |
| **Settings** | Configure MQTT, Octopus, charging strategies, and automation |
| **System** | System health, MQTT logs, and inverter configuration |

## The Status Banner

At the top of every page, SolarBuddy shows a status banner when:

- **MQTT is disconnected** --- the UI is showing the last known state, which may be stale
- **MQTT is reconnecting** --- the connection was lost and SolarBuddy is attempting to reconnect
- **State is being restored** --- after a page reload, the UI restores cached state while waiting for fresh MQTT data

Once live MQTT data is flowing, the banner disappears.

## Schedule Page

![Schedule](https://raw.githubusercontent.com/jjbrunton/SolarBuddy/main/docs/images/schedule.png)

The Schedule page shows your charge plan in detail:

- **Slot-by-slot view** --- every half-hour slot is shown with its action (`charge`, `discharge`, or `hold`) and the planner's reasoning
- **Day navigation** --- browse recent days to review past plans
- **Override controls** --- manually override individual slots (see [[Manual Overrides and Scheduled Actions]])

## Energy Rates Page

![Energy Rates](https://raw.githubusercontent.com/jjbrunton/SolarBuddy/main/docs/images/rates.png)

The Energy Rates page provides a detailed view of Agile tariff rates with plan overlays. Charge, discharge, and hold slots are colour-coded on the rate chart so you can see exactly when SolarBuddy plans to act and at what price.

## See Also

- [[Charging Strategies]] --- how SolarBuddy decides when to charge
- [[Smart Discharge and Peak Protection]] --- sell-back and peak avoidance
- [[Savings and Simulation]] --- track your savings and test configurations
