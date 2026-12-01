# Choreographer

A Preact/Vite choreographer app.

## Run locally

```sh
npm ci
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`).

## Run with Docker Compose on MacServer

Applications are in `~/apps/<app_name>` on the MacServer:

```bash
cd ~/apps/choreographer
docker compose up -d --build
docker compose ps
curl -I http://127.0.0.1:8081
```

Docker publishes the app only on the MacServer loopback interface at `http://127.0.0.1:8081`.

Useful commands:

```bash
cd ~/apps/choreographer
docker compose logs -f
git pull origin main
docker compose up -d --build
docker compose down
```

## Run through its own Cloudflare Tunnel

Caddy is not needed for this app. Choreographer will have a separate named tunnel from UrbanForager.

### 1. Start the container

```bash
cd ~/apps/choreographer
docker compose up -d --build
curl -I http://127.0.0.1:8081
```

The container must remain bound to loopback port `8081`.

### 2. Authenticate and create the tunnel

Run these commands on the MacServer:

```bash
cloudflared tunnel login
cloudflared tunnel create choreographer
cloudflared tunnel list
```

Save the UUID printed for tunnel `choreographer`, such as:

```text
0670c5a9-33e3-4a9c-885b-b2bb69f4ad7f
```

Then copy its credential file and set the variable to the actual UUID:

```bash
TUNNEL_ID="YOUR-TUNNEL-UUID"

sudo mkdir -p /etc/cloudflared
sudo cp "$HOME/.cloudflared/$TUNNEL_ID.json" /etc/cloudflared/
sudo chmod 600 "/etc/cloudflared/$TUNNEL_ID.json"
```

### 3. Create the tunnel configuration

Create `/etc/cloudflared/choreographer.yml` using the actual UUID:

```yaml
tunnel: YOUR-TUNNEL-UUID
credentials-file: /etc/cloudflared/YOUR-TUNNEL-UUID.json

ingress:
  - hostname: choreographer.cc
    service: http://127.0.0.1:8081
  - hostname: www.choreographer.cc
    service: http://127.0.0.1:8081
  - service: http_status:404
```

A safe way to write it is to open the editor:

```bash
sudo nano /etc/cloudflared/choreographer.yml
```

Validate the configuration:

```bash
cloudflared tunnel ingress validate --config /etc/cloudflared/choreographer.yml
```

### 4. Create Cloudflare DNS records

```bash
cloudflared tunnel route dns choreographer choreographer.cc
cloudflared tunnel route dns choreographer www.choreographer.cc
cloudflared tunnel list
```

These commands create CNAME records in the `choreographer.cc` zone that route the domain through the Choreographer tunnel.

### 5. Run the tunnel as its own service

Create the systemd unit:

```bash
sudo nano /etc/systemd/system/cloudflared-choreographer.service
```

Use this content, replacing `YOUR-TUNNEL-UUID`:

```ini
[Unit]
Description=Cloudflare Tunnel for Choreographer
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/cloudflared tunnel --config /etc/cloudflared/choreographer.yml run YOUR-TUNNEL-UUID
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Verify the executable path with `command -v cloudflared`; replace `/usr/local/bin/cloudflared` if it reports another path.

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cloudflared-choreographer.service
sudo systemctl status cloudflared-choreographer.service
journalctl -u cloudflared-choreographer.service -n 30 --no-pager
```

### 6. Test it

```bash
dig choreographer.cc
curl -I https://choreographer.cc
curl -I https://www.choreographer.cc
```

If DNS has not resolved, wait for Cloudflare propagation and retry. DNS resolution failure means the tunnel hostname has not yet been routed in the Cloudflare zone; it is separate from whether Caddy or Docker is running.
