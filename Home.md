# SolarBuddy

SolarBuddy is a self-hosted dashboard for managing solar battery charging and discharging with **Octopus Energy Agile** tariff integration. It automatically plans battery actions across half-hour tariff slots, executes charge and discharge windows via your inverter, and monitors everything in real time.

![Dashboard](https://raw.githubusercontent.com/jjbrunton/SolarBuddy/main/docs/images/dashboard.png)

## What SolarBuddy Does

- Fetches Octopus Agile electricity rates as they are published
- Analyses rates and your battery state to build an optimal charge/discharge plan
- Sends commands to your inverter via Solar Assistant over MQTT
- Monitors your inverter in real time and corrects drift automatically
- Tracks your savings compared to flat-rate tariffs

## Quick Start

1. **[[Prerequisites]]** --- check you have the right hardware and accounts
2. **[[Installation]]** --- get SolarBuddy running with Docker or Node.js
3. **[[Initial Setup]]** --- connect your MQTT broker, verify your Octopus account, and choose a charging strategy

## Feature Guides

- **[[Dashboard Guide]]** --- understand the live dashboard widgets
- **[[Charging Strategies]]** --- Night Fill vs Opportunistic Top-up and how the planner works
- **[[Smart Discharge and Peak Protection]]** --- sell back at expensive rates and protect battery before peaks
- **[[Manual Overrides and Scheduled Actions]]** --- take manual control of individual slots or set up recurring actions
- **[[Solar Forecast]]** --- integrate PV generation forecasts into planning
- **[[Savings and Simulation]]** --- track your savings and test strategies without commanding the inverter

## Operations

- **[[System Monitoring]]** --- check system health, MQTT logs, and inverter configuration
- **[[Troubleshooting]]** --- common problems and how to fix them

## Links

- [GitHub Repository](https://github.com/jjbrunton/SolarBuddy)
- [Report an Issue](https://github.com/jjbrunton/SolarBuddy/issues)
- [Developer Documentation](https://github.com/jjbrunton/SolarBuddy/tree/main/docs)
