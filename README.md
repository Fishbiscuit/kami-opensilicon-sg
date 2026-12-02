# Kami — OpenSilicon

Static landing page for **[https://kami.opensilicon.sg/](https://kami.opensilicon.sg/)**.

![Hi, I'm Kami — OpenSilicon](./og-image.png)

## Files

- `index.html` — Single-file landing page with Open Graph / Twitter Card metadata and mobile QR handoff
- `og-image.png` — 1200×630 social preview card
- `qr.svg` — Scannable vector QR code for `https://kami.opensilicon.sg/`
- `favicon.svg` — Kami orb vector favicon

## Deploy

The live site is served from `/var/www/html` by `nginx` (with Let's Encrypt TLS and `/chat/` reverse-proxied to the Kami chat gateway).
