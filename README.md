# Choreographer

A Preact/Vite choreographer app.

## Run locally

```sh
npm ci
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`).

## Run with Docker Compose on MacServer

Applications are located in `~/apps/<app_name>` on the MacServer, so use:

```bash
cd ~/apps/choreographer
docker compose up -d --build
```

Docker publishes the app only on the MacServer loopback interface at `http://127.0.0.1:8081`.

Useful commands:

```bash
# View status and logs
cd ~/apps/choreographer
docker compose ps
docker compose logs -f

# Pull and rebuild after pushing changes
git pull origin main
docker compose up -d --build

# Stop the app
docker compose down
```

## Caddy proxy

Caddy should proxy `choreographer.cc` to the local container port:

```caddy
choreographer.cc {
    reverse_proxy 127.0.0.1:8081
}

www.choreographer.cc {
    redir https://choreographer.cc{uri} permanent
}
```

The repository includes this configuration in `Caddyfile`. On MacServer:

```bash
cd ~/apps/choreographer
sudo cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.backup
cat Caddyfile | sudo tee -a /etc/caddy/Caddyfile >/dev/null
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

Caddy being active only confirms that the local web server is running. It does not create public DNS records or expose the server through Cloudflare.

Before a Cloudflare Tunnel can be used, verify the tunnel service and existing configuration:

```bash
cloudflared --version
sudo systemctl status cloudflared
sudo cloudflared tunnel list
```

Create a public hostname in the Cloudflare Zero Trust dashboard for `choreographer.cc`, route it to `http://127.0.0.1:8081`, and optionally add `www.choreographer.cc` as a separate redirect or CNAME record.

Then test DNS from the MacServer:

```bash
dig +short choreographer.cc
curl -I https://choreographer.cc
```
