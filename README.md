# Choreographer

A Preact/Vite choreographer app.

## Run locally

```sh
npm ci
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`).

## Run with Docker Compose

Prerequisites: Docker Engine or Docker Desktop with the Compose plugin.

From the project directory:

```sh
cd /path/to/choreographer
docker compose up -d --build
```

The app is published on port `8081`:

- `http://localhost:8081` on the MacServer
- `http://SERVER-IP:8081` from another device on the network

Useful commands:

```sh
# View status and logs
docker compose ps
docker compose logs -f

# Rebuild and restart after pulling changes
git pull
docker compose up -d --build

# Stop the app
docker compose down
```
