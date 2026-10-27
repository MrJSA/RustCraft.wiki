To change the shop or admin address after the [[Installation]]:

- **In the admin (superadmins only):** **Settings → System & Updates → Domains**. This writes `.env` and restarts the services for you.
- **On the server:** edit `.env` and run `docker compose up -d`.

Point the DNS records of the new (sub)domains to the server first. Shop and admin always need different (sub)domains.
