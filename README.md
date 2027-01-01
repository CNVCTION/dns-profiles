# DNS Profiles

Simple browser-based DNS profile manager that generates `.mobileconfig` files for iOS/macOS. Classic list UI inspired by the original DNS Override app.

- Add/edit/delete custom profiles (IPs, DoH, DoT)
- Built-in popular starters (Cloudflare, Quad9, AdGuard, Control D, DNS4EU, etc.)
- One-tap `.mobileconfig` download
- Client-side DoH speed test

Everything runs in the browser. No backend required.

## Easy Deploy

### Option 1: Static file (fastest)

Just copy `index.html` somewhere and serve it.

```bash
# example with Python
python3 -m http.server 8080
```

Or drop it in any existing web root.

### Option 2: Nginx (recommended for VPS)

```bash
sudo apt update && sudo apt install -y nginx
sudo mkdir -p /var/www/dns
sudo cp index.html /var/www/dns/
sudo tee /etc/nginx/sites-available/dns << 'NGINX'
server {
    listen 80;
    server_name _;
    root /var/www/dns;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;
    }
}
NGINX
sudo ln -s /etc/nginx/sites-available/dns /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Then open `http://your-vps-ip`.

### Option 3: Caddy (auto HTTPS)

```bash
# install caddy (or use their official repo)
caddy file-server --root . --listen :80
```

Or with a Caddyfile:

```
yourdomain.com {
    root * /var/www/dns
    file_server
}
```

### Option 4: Docker (one-liner)

```bash
docker run -d --name dns-profiles -p 8080:80 -v $(pwd):/usr/share/nginx/html:ro nginx:alpine
```

### Option 5: Local only

Just open `index.html` in a browser. Works offline.

---

After deploying, open the page on your iPhone/iPad in **Safari**, generate a profile, and install it. Switch active DNS in Settings → General → VPN & Device Management → DNS.
