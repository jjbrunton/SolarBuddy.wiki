# System Monitoring

The **System** page gives you visibility into SolarBuddy's health, background tasks, MQTT communication, and inverter configuration.

## System Status

The status tab shows:

- **Uptime** --- how long the SolarBuddy process has been running
- **Database size** --- current size of the SQLite database on disk
- **MQTT connection state** --- whether the broker connection is active
- **Last rate fetch** --- when Agile rates were last retrieved from Octopus
- **Watchdog status** --- whether the inverter watchdog is running

### Health Check

SolarBuddy exposes a health endpoint for monitoring:

```
GET /api/health
```

- **200 OK** --- the process is running and can query the database
- **503 Service Unavailable** --- the process is up but the database is not accessible

The health check intentionally does not require MQTT or Octopus connectivity. Those are operational concerns, not process-health signals, and should not trigger a container restart.

For richer diagnostics:

```
GET /api/system
```

This returns extended information including database stats, uptime, version, and watchdog state.

## MQTT Logs

The **Logs** tab shows a live stream of MQTT traffic between SolarBuddy and your Solar Assistant broker. This is invaluable for debugging connection and command issues.

Each log entry shows:

- **Timestamp** --- when the message was sent or received
- **Direction** --- `inbound` (from Solar Assistant), `outbound` (command sent to inverter), or `system` (connection lifecycle)
- **Topic** --- the MQTT topic (e.g., `solar_assistant/inverter_1/battery_state_of_charge/state`)
- **Payload** --- the message content

### What to Look For

| Symptom | What to Check in Logs |
|---------|----------------------|
| No live data on dashboard | Look for `system` entries showing connection attempts and errors |
| Commands not working | Look for `outbound` entries --- if present, the command was sent but the inverter may not be responding |
| Stale data | Check if `inbound` messages are arriving --- if not, the broker may have disconnected |
| Unexpected mode changes | Look for `outbound` work mode commands to see if SolarBuddy or something else is changing the inverter |

## Inverter Configuration Read-Back

The System page shows the current configuration values read back from your inverter via Solar Assistant MQTT topics. These include:

- Battery first charge rate
- Stop charge SOC percentage
- Discharge rates
- Work mode

These values help you verify that commands sent by SolarBuddy were actually applied by the inverter. If a read-back value does not match what SolarBuddy commanded, it may indicate a communication issue or an inverter that is not accepting the command.

> Not all inverters publish all read-back values. SolarBuddy handles missing fields gracefully and shows an "unavailable" state rather than incorrect data.

## Background Tasks

SolarBuddy runs several background tasks on schedules:

| Task | Schedule | Purpose |
|------|----------|---------|
| Rate fetch (afternoon) | 4:05pm--8pm, every 5 min | Fetch next-day Agile rates |
| Rate fetch (evening) | 11:05pm--12:05am | Catch late publications |
| Replan | Every 30 min (:02, :32) | Re-evaluate plan with latest SOC |
| Watchdog | Every 30 seconds | Reconcile inverter state |
| Time sync | 3:00am daily | Sync inverter clock (if enabled) |
| Tariff check | 6:00am daily | Detect tariff product changes |
| PV forecast refresh | On demand / when stale | Update solar generation forecast |

These tasks run automatically when Auto Schedule and Watchdog are enabled (see [[Initial Setup]]).

## Activity Log

The **Events Log** page (`/api/events-log`) records operator-facing activity:

- Scheduler decisions (plan created, no eligible slots, etc.)
- MQTT lifecycle events (connected, disconnected, reconnecting)
- Command executions (charge started, discharge started, mode changed)
- Watchdog corrections (inverter drift detected and corrected)
- Override and scheduled action triggers

Use the activity log to understand what SolarBuddy has been doing and why. Each entry includes a timestamp, severity level, category, and human-readable message.

## Database Maintenance

SolarBuddy's SQLite database grows over time as it stores telemetry readings, event history, and MQTT logs.

- **Readings** are stored once per minute while MQTT is connected
- **MQTT logs** are kept within a bounded window (older entries are pruned)
- **Events** accumulate over time

The database size is shown on the System page. If it grows large, you can back it up and consider pruning old readings manually. See the [Runbooks](https://github.com/jjbrunton/SolarBuddy/blob/main/docs/runbooks.md) in the repository for backup and restore procedures.

## See Also

- [[Troubleshooting]] --- common problems and solutions
- [[Initial Setup]] --- configuring automation toggles
- [[Dashboard Guide]] --- the MQTT status banner
