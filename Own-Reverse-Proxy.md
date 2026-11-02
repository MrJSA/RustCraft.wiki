Use this instead of the built-in HTTPS proxy when the server already runs nginx, Apache, Caddy or Traefik.

Keep `COMPOSE_PROFILES` empty and `PUBLISH_ADDR=127.0.0.1` in `.env`; the shop listens on `127.0.0.1:8080`, the admin on `127.0.0.1:4000`.
`SHOP_PUBLIC_URL` / `ADMIN_PUBLIC_URL` must be the exact public URLs. Port 8080 or 4000 already taken (e.g. by a website on the same
server)? Set `STOREFRONT_PORT` / `ADMIN_PORT` in `.env` and use those ports below. Change domains later on the server (see [[Domains]]),
not in the admin.

**Visitor IPs.** The shop limits logins and forms per visitor IP. With `PUBLISH_ADDR=127.0.0.1` it takes the IP from the
`X-Forwarded-For` header that your proxy sets (the last entry, the one the proxy added). The examples below set it already
(Caddy does it by itself). Runs the proxy on **another machine** and the shop ports must stay reachable for it? Set
`TRUST_PROXY=true` in `.env`, and make sure only the proxy can reach those ports (firewall): otherwise anyone could forge the
header. `TRUST_PROXY=false` never trusts the header.

## nginx

`/etc/nginx/sites-available/shop`, then `ln -s` to `sites-enabled` and `sudo certbot --nginx -d shop.example.com -d admin.example.com`:

```nginx
server {
    server_name shop.example.com;
    client_max_body_size 50M;
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    server_name admin.example.com;
    client_max_body_size 50M;
    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Caddy

`/etc/caddy/Caddyfile`:

```
shop.example.com {
    reverse_proxy 127.0.0.1:8080
}
admin.example.com {
    reverse_proxy 127.0.0.1:4000
}
```

Tip: restrict the admin domain further (VPN, IP allow-list or HTTP basic auth) if only a few people need it.
