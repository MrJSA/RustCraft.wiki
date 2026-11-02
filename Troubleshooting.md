With **Podman**, write `sudo docker-compose …` where this page says `docker compose …`, and see the Podman table in
[[Installation with Podman#troubleshooting]].

| Problem | Check |
|---|---|
| Something does not start | `docker compose ps`, `docker compose logs -f backend` (or `db`, `storefront`, `admin`, `proxy`, `updater`) |
| Shop offline after an update: only `db` and `updater` are running | Wait until the updater has finished (`docker compose logs --tail 5 updater`), then start the version that is checked out: `cat VERSION && docker compose up -d --build`. See [[Updates#when-something-goes-wrong]] |
| `db` stays *unhealthy*, `docker compose exec db pg_isready` says `no response` | With Podman on AppArmor systems: `NO_NEW_PRIVILEGES=true` blocks PostgreSQL. Set `NO_NEW_PRIVILEGES=false` in `.env` and start again. Otherwise `docker compose logs db` shows the reason |
| Backend log: `SECURITY: the database password is a published default or shorter than 16 characters` | Set a new password, see [Changing the database password](#changing-the-database-password) |
| Backend log: `Migration … failed and was rolled back, the database is unchanged` | The new version could not update the database. The updater goes back to the previous version by itself; report the message (see [[Reporting Issues]]) |
| No HTTPS certificate | DNS points to the server? Ports 80/443 open? `docker compose logs proxy` |
| `address already in use` on port 443 or 80 | Another web server (nginx, Caddy on the server) owns the ports, but `COMPOSE_PROFILES=proxy` starts the built-in proxy as well. With your own proxy set `COMPOSE_PROFILES=` (empty) in `.env` and don't use the admin's *Domains* button (see [[Domains]]) |
| Emails are not sent | *Send test email* shows the exact server answer; check host, port (587/465), login and that the sender address belongs to your mail account |
| Apple Pay / Google Pay buttons missing | Only on HTTPS with the domain registered in the Stripe settings, and only on supported devices |
| "Updater not reachable" | `docker compose ps updater`; the updater needs `/var/run/docker.sock` |
| Update refused: `not signed by a trusted key` | See [[Updates#when-something-goes-wrong]] |
| Backend log: `Permission denied` on `uploads` | Files copied in by hand belong to root: `docker compose exec -u 0 backend chown -R 10001:10001 /app/uploads` |
| Backup errors, *No age public key is set* | See the error table under [[Backups#is-it-working]] |
| *Too many attempts from your network. Please try again in …* for **everyone** | All visitors seem to come from one IP: the reverse proxy's. Behind a proxy on the same server set `PUBLISH_ADDR=127.0.0.1`; with a proxy on another machine set `TRUST_PROXY=true` (see [[Own Reverse Proxy]]). Then `docker compose up -d` |
| *Too many failed attempts for this account. Please wait N seconds* | Several wrong passwords in a row: wait the shown seconds, then log in normally. The account is not locked |
| `StopSignal SIGTERM failed to stop container …-backend-1 in 10 seconds` | Harmless: the backend is stopped after 10 seconds instead of at once. Fixed in a later release |
| Containers, networks and volumes are called `rustwebshop…`, not `rustcraft…` | Intended: the stack keeps its old name so existing data stays in place, see [[Installation#4-download-the-shop]] |

## Changing the database password

Change it in the database first, then in `.env`, then restart the backend:

```bash
cd /opt/rustwebshop
NEW=$(openssl rand -hex 24)
sudo docker compose exec -T db psql -U shop_user -d shop_db -c "ALTER USER shop_user WITH PASSWORD '$NEW';"
sudo sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=$NEW/" .env
sudo docker compose up -d backend
unset NEW
```

The `ALTER USER` command works without the old password (the database trusts local connections inside its container).
