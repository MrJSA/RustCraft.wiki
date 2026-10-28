To change the shop or admin address after the [[Installation]]:

- **In the admin (superadmins only):** **Settings → System & Updates → Domains**. This writes `.env` and restarts the services for you.
  Only for the **built-in HTTPS proxy**. With your own reverse proxy ([[Own Reverse Proxy]], [[Installation with Podman]]) do not
  use it, because it would start the built-in proxy on ports 80/443; change the domains on the server instead.
- **On the server:** edit `.env` and run `docker compose up -d`.

Point the DNS records of the new (sub)domains to the server first. Shop and admin always need different (sub)domains.
