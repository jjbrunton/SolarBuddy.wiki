# Prerequisites

Before installing SolarBuddy, make sure you have the following hardware, software, and accounts in place.

## Hardware

### Solar Assistant

SolarBuddy communicates with your inverter through [Solar Assistant](https://solar-assistant.io/), a monitoring tool that runs on a Raspberry Pi (or similar) and connects to your inverter via a serial cable.

You will need:

- A Solar Assistant device on your local network
- The MQTT broker enabled in Solar Assistant (Settings > MQTT)
- The broker's IP address, port (default `1883`), and credentials if authentication is enabled

SolarBuddy subscribes to Solar Assistant's MQTT topics for live telemetry (battery SOC, power flows, work mode) and publishes commands to control charging, discharging, and work modes.

### Host Machine

SolarBuddy needs a machine to run on. This can be:

- The same Raspberry Pi as Solar Assistant (if it has enough headroom)
- A separate Raspberry Pi, NAS, or home server
- Any machine that can run Docker or Node.js 22

The application is lightweight --- SQLite for storage, no external database needed.

## Accounts

### Octopus Energy (Agile Tariff)

SolarBuddy is designed for the [Octopus Energy Agile tariff](https://octopus.energy/smart/agile/), which has half-hourly pricing. You need:

- An active Octopus Energy account on the Agile tariff
- Your **API key** --- find it at [Octopus Developer Dashboard](https://octopus.energy/dashboard/new/accounts/personal-details/api-access)
- Your **account number** (format: `A-1234ABCD`) --- shown on your Octopus dashboard

SolarBuddy can also work with flat-rate tariffs using the tariff-based rate mode, but the automatic scheduling features are most useful with Agile's variable pricing.

## Network

- Solar Assistant's MQTT broker must be reachable from the machine running SolarBuddy
- SolarBuddy needs internet access to fetch rates from the Octopus Energy API and (optionally) PV forecasts from forecast.solar
- The web UI is served on port `3000` by default

## Software

Choose one:

| Method | Requirement |
|--------|-------------|
| **Docker** (recommended) | Docker Engine or Docker Desktop |
| **Node.js** | Node.js 22 (an `.nvmrc` file is included in the repo) |

## Next Step

Once you have everything in place, proceed to **[[Installation]]**.
