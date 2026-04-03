# Charging Strategies

SolarBuddy offers two core charging strategies that determine how it selects slots for grid charging. Both strategies work with the Octopus Agile tariff's half-hourly pricing to charge your battery at the cheapest times.

## Night Fill

**Best for:** Most users. Charges overnight when rates are typically lowest.

Night Fill restricts slot selection to a configured overnight window (default `23:00` to `07:00`). Within that window, it picks the cheapest slots needed to reach your target SOC.

**How it works:**

1. At scheduling time, SolarBuddy looks at all Agile rates within the overnight window
2. It calculates how many 30-minute slots are needed based on your current SOC, target SOC, battery capacity, and charge power
3. It selects the cheapest slots (up to the Max Charge Slots cap)
4. If a Price Threshold is set, it only considers slots at or below that price

**Example:** With a 5.12 kWh battery at 30% SOC, a target of 80%, and a 3.6 kW charge rate, SolarBuddy might need 3 slots (1.5 hours). If the overnight window has 16 slots, it picks the 3 cheapest.

## Opportunistic Top-up

**Best for:** Users who want SolarBuddy to find cheap slots at any time of day.

Opportunistic Top-up ignores the overnight window and looks at all current and future slots in the published Agile tariff horizon (typically up to 11pm the next day). It uses live battery telemetry to avoid forcing a grid charge when the battery is already charging from solar.

**How it works:**

1. SolarBuddy examines every available slot in the published rate horizon
2. It calculates slots needed based on live SOC and target
3. It picks the cheapest slots across the entire horizon
4. If solar is already charging the battery, it may skip grid charging for that slot

## Settings Reference

Configure these in **Settings > Charging**:

| Setting | Description | Default |
|---------|-------------|---------|
| **Strategy** | `Night Fill` or `Opportunistic Top-up` | Night Fill |
| **Max Charge Slots** | Cap on the number of half-hour slots per cycle. The planner may use fewer if the battery is already partially charged. | `4` |
| **Price Threshold** | Only charge at or below this price (p/kWh). Set to `0` to disable. | `0` |
| **Min SOC Target** | Target battery SOC after charging | `80%` |
| **Charge Window Start** | Start of overnight window (Night Fill only) | `23:00` |
| **Charge Window End** | End of overnight window (Night Fill only) | `07:00` |
| **Charge Rate** | Grid charge current as % of maximum | `100%` |
| **Default Work Mode** | Inverter mode outside charge/discharge windows | `Battery first` |

## Negative Price Charging

When Agile rates go negative (you are paid to use electricity), SolarBuddy can automatically take advantage:

- **Negative Price Charging** (default: on) --- automatically charges the battery during negative-price slots, even if they are outside the normal charge plan
- **Negative Price Pre-Discharge** (default: off) --- discharges the battery before a predicted negative period to make room for cheap energy

These can be toggled in **Settings > Charging**.

## How the Planner Builds a Schedule

When SolarBuddy runs a scheduling cycle (either automatically when new rates arrive, or manually via the Schedule page):

1. **Fetch rates** --- gets the latest Agile rates from Octopus (or uses cached rates)
2. **Read live state** --- checks current battery SOC, charge power, and consumption
3. **Calculate need** --- determines how many slots are required to reach the target SOC
4. **Select slots** --- picks the cheapest eligible slots based on the chosen strategy
5. **Apply smart discharge** --- if enabled, identifies profitable discharge opportunities (see [[Smart Discharge and Peak Protection]])
6. **Build plan** --- creates a slot-by-slot plan marking every slot as `charge`, `discharge`, or `hold`
7. **Schedule execution** --- sets timers to send inverter commands at the start and end of each window

The planner re-runs every 30 minutes (at :02 and :32 past the hour) to adjust the plan based on the latest SOC and any new rate data.

## Hold Slots

Slots marked `hold` mean SolarBuddy actively prevents the battery from discharging during that period. This is used to:

- Preserve energy for a more profitable discharge later
- Avoid discharging before a cheap charge window
- Keep the battery above a minimum SOC

During a hold, SolarBuddy puts the inverter in a battery-preserving state.

## Example Configurations

### Conservative Night Charger

Charge overnight, only at cheap rates, high SOC target:

| Setting | Value |
|---------|-------|
| Strategy | Night Fill |
| Max Charge Slots | 6 |
| Price Threshold | 10 (p/kWh) |
| Min SOC Target | 90% |
| Window | 23:00 -- 07:00 |

### Aggressive Saver

Charge any time rates are very cheap:

| Setting | Value |
|---------|-------|
| Strategy | Opportunistic Top-up |
| Max Charge Slots | 4 |
| Price Threshold | 5 (p/kWh) |
| Min SOC Target | 80% |

## Rate Publishing Schedule

Octopus typically publishes the next day's Agile rates between 4pm and 8pm. SolarBuddy has two fetch windows:

- **Afternoon** (4:05pm -- 8pm): Primary fetch, retries every 5 minutes
- **Evening** (11:05pm -- 12:05am): Catches late publications or corrections

If you notice your schedule is missing for the next day, rates may not have been published yet. Check the **Energy Rates** page to see what rate data is available.

## See Also

- [[Smart Discharge and Peak Protection]] --- selling back and peak avoidance
- [[Manual Overrides and Scheduled Actions]] --- override the automatic plan
- [[Solar Forecast]] --- how PV forecasts improve planning
- [[Savings and Simulation]] --- test strategies without commanding the inverter
