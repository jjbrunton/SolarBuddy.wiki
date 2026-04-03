# Initial Setup

After [[Installation]], open SolarBuddy at `http://<your-host>:3000` and navigate to **Settings** in the sidebar. Work through each section below in order.

## Step 1: MQTT Connection

Connect SolarBuddy to your Solar Assistant MQTT broker.

1. Enter your Solar Assistant device's **Host** IP address (e.g., `192.168.1.50`)
2. Set the **Port** (default: `1883`)
3. If your broker requires authentication, enter the **Username** and **Password**
4. Click **Save Settings**

Once saved, SolarBuddy will attempt to connect. Check the status banner at the top of the dashboard --- it shows the MQTT connection state. You can also check **System > Logs** for detailed MQTT traffic.

**Tip:** If you are not sure whether MQTT is enabled on your Solar Assistant device, log into the Solar Assistant web UI and check Settings > MQTT.

## Step 2: Octopus Energy Account

Link your Octopus Energy account so SolarBuddy can fetch Agile tariff rates.

1. Enter your **API Key** (from the [Octopus Developer Dashboard](https://octopus.energy/dashboard/new/accounts/personal-details/api-access))
2. Enter your **Account Number** (format: `A-1234ABCD`)
3. Click **Verify Account**

Verification auto-detects and saves your:
- **Region** (based on your postcode)
- **Tariff product code** (e.g., `AGILE-24-10-01`)
- **MPAN** (meter point reference)
- **Meter serial number**

You do not need to enter these manually. If verification succeeds, you will see the detected values populated in the form.

> If you later change any Octopus values manually, click **Save Settings** to persist them.

## Step 3: Battery Settings

Tell SolarBuddy about your battery so it can calculate how many charge slots are needed.

| Setting | Description | Default |
|---------|-------------|---------|
| Battery Capacity | Total usable capacity in kWh | `5.12` |
| Max Charge Power | Maximum grid charge rate in kW | `3.6` |
| Estimated Consumption | Typical household draw in watts (used by the planner) | `500` |

## Step 4: Charging Configuration

Choose how SolarBuddy plans your battery charging.

| Setting | Description | Default |
|---------|-------------|---------|
| Strategy | `Night Fill` or `Opportunistic Top-up` (see [[Charging Strategies]]) | Night Fill |
| Max Charge Slots | Maximum half-hour slots to charge per cycle (the planner may use fewer if the battery is already partially charged) | `4` (= 2 hours) |
| Price Threshold | Only charge in slots at or below this price in p/kWh. Set to `0` to disable. | `0` (disabled) |
| Min SOC Target | Target battery state of charge after charging | `80%` |
| Charge Window Start | Start of the overnight window (Night Fill only) | `23:00` |
| Charge Window End | End of the overnight window (Night Fill only) | `07:00` |
| Default Work Mode | Inverter mode outside charge/discharge windows | `Battery first` |
| Charge Rate | Grid charge current as a percentage of max | `100%` |

For most users, starting with **Night Fill** at default settings is a good baseline. You can fine-tune after observing a few days of scheduling.

## Step 5: General Automation

Enable the background automation that makes SolarBuddy work hands-free.

| Setting | Description | Default |
|---------|-------------|---------|
| Auto Schedule | Automatically build and execute charge plans when new rates arrive | On |
| Watchdog | Monitor the inverter and re-apply the active schedule if it drifts (runs every 30 seconds) | On |
| Time Sync | Sync the inverter clock daily at 3am via MQTT | Off |
| Tariff Monitor | Check daily for tariff product code changes | On |

With **Auto Schedule** and **Watchdog** both enabled, SolarBuddy will:
- Fetch new Agile rates when Octopus publishes them (typically around 4pm)
- Build a charge plan for the upcoming period
- Execute charge windows at the planned times
- Correct the inverter if it drifts from the planned state

## Verification Checklist

After completing setup, confirm everything is working:

- [ ] **MQTT connected** --- the dashboard shows live battery SOC and power flow values
- [ ] **Rates loaded** --- the Energy Rates page shows Agile tariff data
- [ ] **Schedule generated** --- the Schedule page shows a charge plan (once rates are available for the next overnight period)
- [ ] **System healthy** --- `GET /api/health` returns `200 OK`

If any of these are not working, see [[Troubleshooting]].

## Optional Features

Once the basics are running, you can explore:

- **[[Smart Discharge and Peak Protection]]** --- sell back energy at expensive rates and protect battery before peak periods
- **[[Solar Forecast]]** --- integrate PV generation predictions into planning
- **[[Manual Overrides and Scheduled Actions]]** --- override individual slots or set up recurring timed actions

## Next Step

Head to the **[[Dashboard Guide]]** to learn what each widget shows you.
