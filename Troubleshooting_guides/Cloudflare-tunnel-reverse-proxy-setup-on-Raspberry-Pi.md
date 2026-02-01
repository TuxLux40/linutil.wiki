# Cloudflare Tunnel + Nginx on Raspberry Pi (Webmin + Nginx-UI)

This guide explains how to safely expose services running on a Raspberry Pi behind Cloudflare using Cloudflare Tunnel and Nginx. We specifically publish:

- Webmin on the root path: `https://rpi-hostname.example.com/`
- Nginx-UI on a subpath: `https://rpi-hostname.example.com/nginx/`

You'll see exactly what was done, why, and how to solve problems like Cloudflare errors 1016/1033/530 and cloudflared connection failures.

---

## Why this approach

- Security: Cloudflare Tunnel means no open inbound ports on your network router. Traffic goes out to Cloudflare and returns through a secure tunnel.
- Simplicity: Nginx terminates TLS (using a Cloudflare Origin Certificate) and reverse-proxies to local services.
- Compatibility: Some apps (like Webmin) don’t behave well under subpaths; serving Webmin at the root path avoids many redirect issues. Nginx-UI works fine under `/nginx/`.

---

## Prerequisites

- A Cloudflare account and a managed domain (e.g., `example.com`).
- Raspberry Pi running Linux (Arch/EndeavourOS used here, but the steps are generic).
- Nginx installed and running.
- Webmin installed.
- `cloudflared` installed.

Optional but recommended:
- Cloudflare Origin Certificate for “Full (strict)” SSL mode.

---

## High-level overview

1. Create a Cloudflare Tunnel (`cloudflared`) and configure it to route the hostname `rpi-hostname.example.com` to the local Nginx HTTPS port.
2. Configure Nginx with a Cloudflare Origin Certificate and two reverse proxy routes:
   - `/` → Webmin on `127.0.0.1:10000`
   - `/nginx/` → Nginx-UI on `127.0.0.1:9000`
3. Point DNS for `rpi-hostname.example.com` to the tunnel in Cloudflare.
4. Verify and troubleshoot if needed.

---

## Step 1 — Create the Cloudflare Tunnel

Create a tunnel and note the generated UUID and credentials file path.

```bash
cloudflared tunnel create <tunnel-name>
# Example output:
# Tunnel credentials written to /home/USER/.cloudflared/<UUID>.json
# Created tunnel rpi4 with id <UUID>
```

Copy the credentials to a system location and set safe permissions (so Nginx/cloudflared can read them):

```bash
sudo cp /home/USER/.cloudflared/<UUID>.json /etc/cloudflared/
sudo chmod 400 /etc/cloudflared/<UUID>.json
```

---

## Step 2 — Configure cloudflared (ingress)

Route `rpi-hostname.example.com` to local Nginx on HTTPS and instruct cloudflared not to verify the local TLS (since Nginx uses a Cloudflare Origin Certificate only valid for the public hostname).

Create `/etc/cloudflared/config.yml`:

```yaml
tunnel: <UUID>
credentials-file: /etc/cloudflared/<UUID>.json

ingress:
  - hostname: rpi-hostname.example.com
    service: https://127.0.0.1:443
    originRequest:
      noTLSVerify: true
  - service: http_status:404
```

Start and enable the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cloudflared
```

If the service is stuck in “activating” or hits timeouts, adjust the unit to a simpler startup type:

```bash
sudo sed -i 's/^Type=notify/Type=simple/' /etc/systemd/system/cloudflared.service
sudo sed -i 's/^TimeoutStartSec=.*/TimeoutStartSec=60/' /etc/systemd/system/cloudflared.service
sudo systemctl daemon-reload
sudo systemctl restart cloudflared
```

Check status and connections:

```bash
sudo systemctl status cloudflared --no-pager
cloudflared tunnel info <tunnel-name>
```

You should see “Registered tunnel connection” lines to multiple Cloudflare edge locations.

---

## Step 3 — Install Cloudflare Origin Certificate in Nginx

Obtain an Origin Certificate for your hostname (`rpi-hostname.example.com`) from the Cloudflare dashboard. Place it here:

```bash
sudo install -m 644 -D /path/to/cert.pem /etc/nginx/ssl/cloudflare/cert.pem
sudo install -m 640 -D /path/to/key.pem  /etc/nginx/ssl/cloudflare/key.pem
```

Note: Some systems require the key to be world-readable (`644`) if the Nginx worker runs under a different user/group. Prefer `640` with proper group ownership if possible.

---

## Step 4 — Configure Nginx (server block)

Create `/etc/nginx/sites-available/rpi-hostname.example.com.conf` (and symlink it to `sites-enabled` if your distro uses that pattern):

```nginx
server {
  listen 443 ssl http2;
  listen [::]:443 ssl http2;
  server_name rpi-hostname.example.com;

  ssl_certificate     /etc/nginx/ssl/cloudflare/cert.pem;
  ssl_certificate_key /etc/nginx/ssl/cloudflare/key.pem;

  proxy_http_version 1.1;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto https;
  proxy_set_header X-Forwarded-Host rpi-hostname.example.com;
  proxy_set_header X-Forwarded-Port 443;

  # Root path → Webmin
  location / {
    proxy_pass http://127.0.0.1:10000;
    proxy_set_header Host localhost:10000;
  }

  # Subpath → Nginx-UI
  location = /nginx { return 301 /nginx/; }
  location /nginx/ {
    proxy_pass http://127.0.0.1:9000/;
    proxy_redirect off;
  }
}

server {
  listen 80;
  listen [::]:80;
  server_name rpi-hostname.example.com;
  return 301 https://$host$request_uri;
}
```

Test and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## Step 5 — Webmin adjustments (behind Nginx)

Webmin often runs its own HTTPS and does redirects that don’t play nicely under subpaths. The simplest setup is:

- Serve Webmin at the root path (`/`) via Nginx.
- Run Webmin on HTTP locally (no public exposure) and let Nginx+Cloudflare handle TLS.

Edit `/etc/webmin/miniserv.conf` (values may differ by distro):

```
port=10000
ssl=0
allow=127.0.0.1
listen=127.0.0.1
```

Then restart Webmin:

```bash
sudo systemctl restart webmin
```

If you must use a subpath for Webmin (e.g. `/webmin`), set `webprefix=/webmin` and `relative_redir=1` in `miniserv.conf`. Note: This can still be brittle; root path is recommended.

---

## Step 6 — Route DNS to the tunnel

Tell Cloudflare that your hostname should resolve using the tunnel:

```bash
cloudflared tunnel route dns <tunnel-name> rpi-hostname.example.com
```

If you see error `code: 1003` about an existing record, delete or edit the DNS record in the Cloudflare dashboard (DNS → records) to use the new tunnel.

---

## Step 7 — Verify it works

Test from anywhere (curl, browser):

```bash
# Root path → Webmin
curl -I https://rpi-hostname.example.com/

# Subpath → Nginx-UI
curl -I https://rpi-hostname.example.com/nginx/
```

Expected: HTTP 200 responses (or a Webmin login page in a browser). If you get errors, see troubleshooting below.

---

## Troubleshooting (what broke and how we fixed it)

### Cloudflare Error 1016 (Origin DNS error)
- Meaning: DNS for `rpi-hostname.example.com` does not point to a valid tunnel target.
- Fix: Create or update the DNS route: `cloudflared tunnel route dns <tunnel-name> rpi-hostname.example.com`, or adjust the record in Cloudflare DNS.

### Cloudflare Error 1033 (Tunnel cannot be resolved)
- Meaning: Cloudflare cannot find an active tunnel for the hostname.
- Fix: Ensure `cloudflared` is running and connected. Check: `cloudflared tunnel info <tunnel-name>`. If no active connections, restart the service or recreate the tunnel.

### Cloudflare Error 530 (Cloudflare is up, origin not reachable)
- Meaning: Cloudflare received the request, but your origin isn’t serving it properly.
- Common causes & fixes:
  - Nginx only redirects HTTP→HTTPS on port 80 and does not serve content → Make sure cloudflared points to local HTTPS and `originRequest.noTLSVerify: true` is set.
  - Webmin running its own HTTPS and redirecting unexpectedly → Disable Webmin SSL (`ssl=0`) and proxy via Nginx.
  - Wrong local port for Nginx-UI → Use `9000` (works by default); `9001` may expect HTTPS and return “Client sent an HTTP request to an HTTPS server.”

### cloudflared logs: “control stream encountered a failure”, “failed to run the datagram handler”
- Meaning: The tunnel couldn’t establish a stable control connection.
- Fix:
  - Verify credentials file path and permissions.
  - If the tunnel was created long ago or credentials are suspect, delete and recreate the tunnel.
  - If the service keeps “activating”, set systemd `Type=simple` and increase `TimeoutStartSec`.

### Fish shell notes
- If you use `fish`, prefer `printf | sudo tee` over bash-style heredocs for creating files with sudo. Example:

```bash
printf "...file contents..." | sudo tee /etc/cloudflared/config.yml >/dev/null
```

---

## Security notes

- Cloudflare Origin Certificates are only valid between Cloudflare and your origin; browsers won’t trust them directly. That’s intended.
- Consider limiting Nginx to accept connections only through Cloudflare (using IP lists) for production.
- Keep services bound to `127.0.0.1` where possible so they are not exposed locally.

---

## Maintenance

- Check tunnel status periodically:

```bash
cloudflared tunnel info <tunnel-name>
sudo journalctl -u cloudflared -n 50 --no-pager
```

- Renew/replace certificates via Cloudflare dashboard when needed.
- Update Nginx config and reload when adding new reverse-proxy paths.

---

## Final result

- `https://rpi-hostname.example.com/` → Webmin (via Nginx + Cloudflare Tunnel)
- `https://rpi-hostname.example.com/nginx/` → Nginx-UI (via Nginx + Cloudflare Tunnel)

No router port forwards. Secure, simple, and works reliably.
