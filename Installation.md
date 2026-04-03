# Installation

SolarBuddy can be installed using Docker (recommended) or directly with Node.js.

## Option 1: Docker (Recommended)

### Using the Published Image

Pull the latest release image from GitHub Container Registry:

```bash
docker pull ghcr.io/jjbrunton/solarbuddy:latest
```

Run it with a persistent volume for the database:

```bash
docker run -d \
  --name solarbuddy \
  --restart unless-stopped \
  -p 3000:3000 \
  -e DB_PATH=/app/data/solarbuddy.db \
  -v solarbuddy-data:/app/data \
  ghcr.io/jjbrunton/solarbuddy:latest
```

### Building from Source

Clone the repository and build the Docker image:

```bash
git clone https://github.com/jjbrunton/SolarBuddy.git
cd SolarBuddy
docker build -t solarbuddy .
docker run -d \
  --name solarbuddy \
  --restart unless-stopped \
  -p 3000:3000 \
  -e DB_PATH=/app/data/solarbuddy.db \
  -v solarbuddy-data:/app/data \
  solarbuddy
```

## Option 2: Node.js

```bash
git clone https://github.com/jjbrunton/SolarBuddy.git
cd SolarBuddy
nvm use          # uses Node.js 22 from .nvmrc
npm install
npm run build
npm start
```

For development with hot-reload:

```bash
npm run dev
```

The database is created automatically at `data/solarbuddy.db` in the project directory.

## Environment Variables

SolarBuddy keeps configuration minimal. Most settings are managed through the web UI.

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `DB_PATH` | No | `data/solarbuddy.db` (local) or `/app/data/solarbuddy.db` (Docker) | SQLite database file path |
| `PORT` | No | `3000` | HTTP listen port |
| `HOSTNAME` | No | `0.0.0.0` (Docker) | HTTP bind address |

## Important: Single Instance Only

Run exactly **one instance** of SolarBuddy. Do not scale horizontally. The scheduler timers, watchdog, and MQTT connection are all process-local --- running multiple instances would cause duplicate commands to your inverter.

## Verifying the Installation

Once running, open `http://<your-host>:3000` in a browser. You should see the SolarBuddy dashboard.

You can also check the health endpoint:

```bash
curl http://localhost:3000/api/health
```

A `200 OK` response means the process is running and the database is accessible.

## Updating

### Docker

```bash
docker pull ghcr.io/jjbrunton/solarbuddy:latest
docker stop solarbuddy
docker rm solarbuddy
# Re-run with the same docker run command above
```

Your data is preserved in the `solarbuddy-data` volume.

### Node.js

```bash
cd SolarBuddy
git pull
npm install
npm run build
npm start
```

> Back up your database (`data/solarbuddy.db`) before upgrading, especially across major versions.

## Platform-Specific Deployment

For Dokploy, Docker Compose, or other container platform guidance, see the [Deployment docs](https://github.com/jjbrunton/SolarBuddy/blob/main/docs/deployment.md) in the repository.

## Next Step

With SolarBuddy running, head to **[[Initial Setup]]** to connect your MQTT broker and Octopus account.
