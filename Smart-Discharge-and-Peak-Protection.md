# Smart Discharge and Peak Protection

These two features go beyond basic charging to actively manage when your battery discharges. Smart Discharge sells energy back at profitable rates. Peak Protection preserves battery for expensive peak periods.

Both are disabled by default and can be enabled independently in **Settings**.

## Smart Discharge

Smart Discharge identifies expensive slots in the Agile tariff where selling stored energy back to the grid is profitable, and automatically discharges your battery during those periods.

### How It Works

1. The planner simulates the published tariff horizon slot by slot
2. It identifies slots where the Agile rate is high enough to profit from exporting
3. It checks whether the battery has enough charge to discharge while still meeting future SOC targets
4. If discharging at an expensive slot would leave the battery too low for a later target, the planner adds extra cheap charge slots to compensate
5. During the discharge slot, SolarBuddy switches the inverter to sell-back mode (SBU output source priority)

### Settings

Configure in **Settings > Charging**:

| Setting | Description | Default |
|---------|-------------|---------|
| **Smart Discharge** | Enable/disable | Off |
| **Discharge Price Threshold** | Minimum rate (p/kWh) for automatic discharge. Set to `0` to let the planner decide. | `0` |
| **Discharge SOC Floor** | Minimum battery SOC to maintain during discharge --- the battery will not be drained below this level | `20%` |

### Export Rates

If your Octopus account has an export tariff (e.g., Agile Outgoing), configure your export MPAN and meter serial in **Settings > Export**. SolarBuddy will fetch export rates and use them for more accurate profit calculations.

If export details are not configured, the planner uses import rates as a proxy for discharge profitability.

## Peak Protection

Peak Protection ensures your battery has enough charge to avoid grid imports during the most expensive peak periods (typically 4pm--7pm on Agile).

### How It Works

1. Before the configured peak period, the planner checks the battery SOC
2. If SOC is below the peak target, it may schedule additional cheap charge slots to build up the battery
3. During the peak period, SolarBuddy holds the battery to prevent unnecessary discharge and ensures the home runs on stored energy rather than expensive grid power

### Settings

Configure in **Settings > Peak Protection**:

| Setting | Description | Default |
|---------|-------------|---------|
| **Peak Protection** | Enable/disable | Off |
| **Peak Period Start** | When the peak period begins | `16:00` |
| **Peak Period End** | When the peak period ends | `19:00` |
| **Peak SOC Target** | Minimum SOC to have before the peak period starts | `90%` |

## A Typical Day with Both Features

Here is how SolarBuddy might plan a day with both Smart Discharge and Peak Protection enabled:

| Time | Rate | Action | Reasoning |
|------|------|--------|-----------|
| 01:00 | 5p | **Charge** | Cheap overnight slot, building toward 80% SOC |
| 01:30 | 4p | **Charge** | Cheapest slot of the night |
| 02:00 | 6p | **Charge** | Still below target, affordable rate |
| 07:00--15:30 | 15--25p | **Hold** | Average rates, preserving battery for peak |
| 15:30 | 12p | **Charge** | Topping up before peak to reach 90% peak SOC target |
| 16:00--19:00 | 30--45p | **Hold** | Peak period --- running on battery, avoiding grid |
| 19:30 | 38p | **Discharge** | Still expensive post-peak, selling back profitably |
| 20:00 | 35p | **Discharge** | Above discharge threshold, exporting to grid |
| 20:30 | 22p | **Hold** | Rate dropped below threshold, preserving remaining charge |

## Interaction Between Features

- **Smart Discharge + Peak Protection**: The planner ensures discharge slots after peak do not drain the battery below the discharge SOC floor. It may charge extra cheap slots before peak to support both the peak hold and the post-peak discharge.
- **Smart Discharge + Charging Strategies**: Discharge slots are planned alongside charge slots. If a profitable discharge would reduce SOC too much, the planner may add an extra cheap charge slot to compensate (within the Max Charge Slots budget).
- **Overrides always win**: Manual overrides take priority over both Smart Discharge and Peak Protection decisions. See [[Manual Overrides and Scheduled Actions]].

## Tips

- Start with Smart Discharge alone before adding Peak Protection --- this lets you see the discharge behavior in isolation
- Check the **Schedule** page to see the planner's reasoning for each slot
- Use the **Simulation** page to test configurations without commanding the inverter (see [[Savings and Simulation]])
- A higher Discharge SOC Floor is safer but reduces export profit potential
- Watch your **Savings** page over a few days to verify the strategy is working

## See Also

- [[Charging Strategies]] --- how charge slots are selected
- [[Manual Overrides and Scheduled Actions]] --- override the planner
- [[Savings and Simulation]] --- track profitability
