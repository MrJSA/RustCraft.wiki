After the [[Installation]], log in to the admin and work through these settings once.

1. **Settings → Store Identity & Legal** — shop name, address, legal texts (Impressum, AGB …).
2. **Settings → Email & Auth Policies** — SMTP server of your mail provider, then *Send test email*.
   Port 587 = STARTTLS, port 465 = SSL/TLS. Leave *From address* empty to send from the SMTP login.
3. **Settings → Payment Providers**
   - Stripe: publishable + secret key, choose payment methods, register `shop.example.com` for Apple Pay / Google Pay.
   - Webhook in the Stripe Dashboard → `https://shop.example.com/api/v1/payments/stripe/webhook`
     (events listed on the settings page), paste the `whsec_…` secret.
   - PayPal: Client ID + Secret of a REST app; turn *Sandbox* off for live credentials.
4. **Settings → Admin Users & Access** — create editors/admins and tick the sections each person may use.
5. **Settings → Export & Backups** — switch on automatic backups, see **[[Backups]]**.
