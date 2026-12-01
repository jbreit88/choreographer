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

Docker publishes the app only on the MacServer loopback interface at `http://127.0.0.1:8081`.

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

## Public domain through Caddy

Caddy should proxy `choreographer.cc` to the local container port:

```caddy
choreographer.cc {
    reverse_proxy 127.0.0.1:8081
}

www.choreographer.cc {
    redir https://choreographer.cc{uri} permanent
}
```

The repository includes this configuration in `Caddyfile`.
