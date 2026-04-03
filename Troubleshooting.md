# Troubleshooting

Common problems and how to resolve them.

## MQTT Not Connecting

**Symptoms:** No live data on the dashboard, status banner shows "Disconnected" or "Reconnecting".

**Check:**

1. Verify your Solar Assistant device is running and on the same network
2. Confirm MQTT is enabled in Solar Assistant (Solar Assistant UI > Settings > MQTT)
3. Check the **Host** IP address and **Port** in SolarBuddy Settings > MQTT
4. If authentication is enabled on the broker, verify the **Username** and **Password**
5. Check the MQTT logs on the **System > Logs** page for specific error messages
6. Try connecting to the broker with another MQTT client (e.g., MQTT Explorer) to rule out network issues

**Common causes:**
- Wrong IP address (the Solar Assistant device may have a new DHCP lease)
- Firewall blocking port 1883
- Credentials mismatch
- Solar Assistant MQTT broker not enabled

## No Agile Rates Appearing

**Symptoms:** The Energy Rates page is empty, the planner cannot create a schedule.

**Check:**

1. Verify your Octopus API key and account number in Settings > Octopus Energy
2. Click **Verify Account** to confirm the credentials work
3. Check whether Octopus has published rates yet --- next-day rates are typically available from 4pm onwards
4. Try manually fetching rates: go to the Energy Rates page and trigger a refresh
5. Check the activity log for rate fetch errors

**Common causes:**
- Invalid or expired API key
- Rates not yet published (before ~4pm for the next day)
- Internet connectivity issue preventing the API call
- Account not on the Agile tariff

## Scheduler Not Creating Plans

**Symptoms:** The Schedule page shows no plan, or an outdated plan.

**Check:**

1. Confirm **Auto Schedule** is enabled in Settings > General
2. Verify rates are available for the relevant period (see above)
3. Check the activity log for planner messages --- it logs when no eligible slots are found
4. Review your price threshold --- if set too low, no slots may qualify

**Common causes:**
- Auto Schedule is disabled
- Price threshold is too restrictive for current rates
- No rates available for the target period
- The planner ran but found no slots matching your criteria (this is logged as a normal event)

## Inverter Not Responding to Commands

**Symptoms:** SolarBuddy shows a charge or discharge window as active, but the inverter is not changing mode.

**Check:**

1. Check MQTT logs (System > Logs) for `outbound` messages --- confirm commands are being sent
2. Look for response messages from the inverter in the logs
3. Check the inverter configuration read-back on the System page --- does the current mode match what SolarBuddy commanded?
4. Verify your Solar Assistant supports the command topics being used

**Common causes:**
- Solar Assistant firmware does not support the write topic
- The inverter is in a manual/locked mode that ignores MQTT commands
- Communication delay between Solar Assistant and the inverter
- Some inverters require specific settings to accept remote commands

**Watchdog note:** If the watchdog is enabled, it will retry commands every 30 seconds when it detects the inverter is not in the expected state. Check the activity log for watchdog correction entries.

## Stale or Missing Dashboard Data

**Symptoms:** Dashboard shows old values, or some widgets show placeholder/empty state.

**Check:**

1. Look for the status banner at the top --- it indicates MQTT connection state
2. If the banner says "Restoring state", the UI is loading cached data after a page reload. Wait for fresh MQTT data.
3. Check MQTT logs for inbound messages --- if none are arriving, the connection may have dropped
4. Some inverter values (Tier 2, Tier 3) may not be published by all Solar Assistant configurations

**Common causes:**
- MQTT disconnection (SolarBuddy auto-reconnects every 5 seconds)
- Solar Assistant not publishing all expected topics
- Browser tab was in background and missed SSE events (refresh the page)

## Database Issues

**Symptoms:** Errors in the console or health check returning 503.

**Check:**

1. Verify the database file exists at the configured `DB_PATH`
2. Check file permissions --- the SolarBuddy process needs read/write access
3. Ensure the disk is not full
4. Check that no other process has locked the database file

**Recovery:**
- If the database is corrupted, restore from a backup (see [Runbooks](https://github.com/jjbrunton/SolarBuddy/blob/main/docs/runbooks.md))
- If no backup exists, delete the database file and restart SolarBuddy --- it will create a fresh database, but you will lose historical data and need to reconfigure settings

## Charge Plan Times Look Wrong

**Symptoms:** Scheduled charge windows appear at unexpected times.

**Check:**

- SolarBuddy evaluates all charge window times in **UK local time** (`Europe/London`), including daylight saving changes
- If your server's system clock is wrong, the inverter time sync feature can drift
- Check that your charge window start/end times (Night Fill) are set correctly in Settings

## PV Forecast Not Loading

**Symptoms:** Solar Forecast widget is empty or shows stale data.

**Check:**

1. Confirm PV Forecast is **enabled** in Settings > Solar Forecast
2. Verify **Latitude**, **Longitude**, and **kWp** are filled in (all required)
3. Check internet connectivity --- forecast.solar is an external API
4. Try a manual refresh from the dashboard or API (`POST /api/forecast`)
5. forecast.solar's free tier has rate limits --- if you refresh too frequently, requests may be rejected

## Getting More Help

If your problem is not listed here:

1. Check the **activity log** (Events Log page) for relevant error messages
2. Check the **MQTT logs** (System > Logs) for communication issues
3. Review the [developer documentation](https://github.com/jjbrunton/SolarBuddy/tree/main/docs) for technical details
4. [Open an issue](https://github.com/jjbrunton/SolarBuddy/issues) on GitHub with:
   - What you expected to happen
   - What actually happened
   - Relevant log entries (from activity log or MQTT logs)
   - Your SolarBuddy version (shown in the sidebar)

## See Also

- [[System Monitoring]] --- where to find logs and diagnostics
- [[Initial Setup]] --- verifying your configuration
- [[Installation]] --- health check and environment variables
