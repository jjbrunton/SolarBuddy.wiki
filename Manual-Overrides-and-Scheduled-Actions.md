# Manual Overrides and Scheduled Actions

SolarBuddy automates battery management, but sometimes you need manual control. Overrides let you take charge of individual slots, and Scheduled Actions let you set up recurring timed triggers.

## Priority Order

When multiple instructions apply to the same time slot, SolarBuddy follows this priority:

1. **Manual Override** (highest) --- your explicit slot-level instruction
2. **Scheduled Action** --- a recurring time-based trigger you configured
3. **Automatic Plan** (lowest) --- the planner's calculated charge/discharge/hold decision

An override always wins, even if the planner or a scheduled action would do something different.

## Manual Overrides

Overrides let you force a specific action on one or more half-hour slots for the current day.

### Creating an Override

1. Navigate to the **Energy Rates** page
2. Click on a slot (or select a range of slots) in the rate chart
3. Choose an action: **Charge**, **Discharge**, or **Hold**
4. Confirm the override

The override takes effect immediately. If the overridden slot is the current active slot, SolarBuddy triggers an instant inverter reconciliation --- it does not wait for the next 30-second watchdog cycle.

### What Overrides Do

| Action | Inverter Behaviour |
|--------|--------------------|
| **Charge** | Switches to Grid First mode and charges at your configured rate |
| **Discharge** | Switches to sell-back mode (SBU priority) to export to grid |
| **Hold** | Puts the inverter in a battery-preserving state to prevent discharge |

### Removing an Override

Delete the override from the **Schedule** page or the **Energy Rates** page. The planner's original action for that slot will resume.

### Override Scope

- Overrides apply to the **current day only** (UK local time)
- They are cleared at the end of each day
- They persist across SolarBuddy restarts (stored in the database)

## Scheduled Actions

Scheduled Actions are recurring triggers that fire at specific times on specific days. They are useful for patterns that repeat weekly, such as pre-charging before a regular high-usage period.

### Creating a Scheduled Action

1. Go to **Settings > Scheduled Actions**
2. Add a new action with:
   - **Name** --- a label for the action (e.g., "Evening pre-charge")
   - **Action** --- what to do (Charge, Discharge, Hold)
   - **Time** --- when to trigger (e.g., `15:30`)
   - **Days** --- which days of the week (e.g., Monday--Friday)
   - **SOC Condition** (optional) --- only trigger if battery SOC is below a threshold
   - **Enabled** --- toggle on/off without deleting

### Example Scheduled Actions

**Pre-charge before evening peak (weekdays):**
- Action: Charge
- Time: 15:00
- Days: Mon--Fri
- SOC Condition: Below 70%

This charges the battery starting at 3pm on weekdays, but only if the SOC has dropped below 70% during the day.

**Weekend discharge during high rates:**
- Action: Discharge
- Time: 17:00
- Days: Sat, Sun
- SOC Condition: Above 50%

This sells back stored energy during the expensive evening slot on weekends, as long as the battery has enough charge.

### How Scheduled Actions Are Evaluated

The watchdog evaluates scheduled actions every 30 seconds. When the current time matches a scheduled action's trigger time and day:

1. It checks the SOC condition (if set)
2. If the condition is met, it applies the action to the inverter
3. The action remains active until the next planner cycle or until a higher-priority instruction (override) takes effect

### Managing Scheduled Actions

- **Enable/Disable** --- toggle actions on and off without deleting them
- **Edit** --- change any parameter of an existing action
- **Delete** --- permanently remove an action

## When to Use Which

| Scenario | Use |
|----------|-----|
| One-off adjustment for today | Manual Override |
| Repeating weekly pattern | Scheduled Action |
| Regular daily optimisation | Automatic Plan (charging strategy) |
| Testing a new approach | Simulation page first (see [[Savings and Simulation]]) |

## See Also

- [[Charging Strategies]] --- how the automatic planner works
- [[Smart Discharge and Peak Protection]] --- automatic discharge and peak hold
- [[Dashboard Guide]] --- monitoring the current state
