# Savings and Simulation

SolarBuddy helps you track how much money you are saving with optimised battery management and lets you test new configurations safely before applying them.

## Savings Page

Navigate to **Savings** in the sidebar to see your cost analytics.

### What It Shows

The Savings page compares your actual electricity costs (using Agile rates and your real consumption) against what you would have paid on a flat-rate tariff. This gives you a clear picture of the value SolarBuddy provides.

Key metrics include:

- **Total savings** for the selected period
- **Daily breakdown** of costs and savings
- **Cost vs flat-rate comparison** --- what you paid versus what you would have paid without battery optimisation
- **Export earnings** --- revenue from selling stored energy back to the grid (if applicable)

### Period Selection

Use the period selector to view savings across different time ranges. Daily breakdowns help you identify which days and strategies produced the best results.

### How Savings Are Calculated

SolarBuddy tracks:

1. **Actual consumption** from inverter telemetry readings (stored every minute while MQTT is connected)
2. **Agile rates** for each half-hour slot
3. **Grid imports and exports** during each slot
4. **Battery charge and discharge** activity

It then calculates what you would have paid at a flat comparison rate and shows the difference.

## Simulation Page

The **Simulation** page lets you test charging strategies without sending any commands to your inverter. This is the safest way to experiment with settings.

### How to Use It

1. Navigate to **Simulation** in the sidebar
2. Adjust the parameters you want to test:
   - Charging strategy (Night Fill / Opportunistic Top-up)
   - Price threshold
   - Max charge slots
   - SOC target
   - Smart Discharge settings
3. Run the simulation

SolarBuddy runs the planner with your test parameters against the currently stored rates and returns the resulting plan --- showing which slots would be selected for charging, discharging, and holding.

### What You See

The simulation output mirrors the Schedule page format:

- Slot-by-slot plan with actions and planner reasoning
- Total charge slots selected and average charge price
- Discharge slots (if Smart Discharge is simulated)
- Hold periods

### Important Notes

- **No commands are sent** --- the simulation only runs the planning algorithm, it does not touch the inverter
- **Uses real data** --- the simulation uses your actual stored rates and current battery state, so results are realistic
- **Does not persist** --- simulated plans are not saved or scheduled for execution

### When to Simulate

- Before changing your charging strategy
- Before enabling Smart Discharge for the first time
- When adjusting price thresholds to find the optimal level
- After a tariff change to see how the new rates affect planning
- To understand why the planner made certain decisions

## Tips

- **Compare before and after** --- run a simulation with your current settings, then change one parameter and simulate again to see the impact
- **Check the reasoning** --- the planner explains its decisions for each slot, which helps you understand whether a configuration change improves or worsens the plan
- **Start conservative** --- if a simulated plan looks too aggressive (many discharge slots, low SOC), dial back the settings before applying them to production

## See Also

- [[Charging Strategies]] --- how the planner selects slots
- [[Smart Discharge and Peak Protection]] --- discharge and peak settings to test
- [[Dashboard Guide]] --- monitoring real-time results after applying changes
