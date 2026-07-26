# Signing in

Apogee signs in to a **BookOrbit server** that you host (or have an account on). You need:

1. The **server URL** — e.g. `https://books.example.com`, `http://192.168.1.10:8080`, or a
   Tailscale address like `http://my-nas.tail1234.ts.net:8080`
2. Your **username and password** for that server

## Common sign-in failures (and fixes)

### "It works in Safari but not in Apogee" — the HTTPS/port footgun
The most common self-hosting mistake: typing **`https://`** for a server that only speaks
**plain HTTP** on that port (typical for local and Tailscale setups with no reverse proxy /
TLS termination). If your server has no TLS certificate, use `http://` with the correct port.

### Local servers: check the Local Network permission
iOS gates access to devices on your LAN. If your server is local (or reached via a LAN route)
and sign-in fails instantly:

**Settings → Apogee → Local Network** — make sure it's **on**.

### Tailscale
Tailscale addresses (`.ts.net`, `100.x` CGNAT range) are supported. Notes:

- Use `http://` unless you've set up Tailscale HTTPS certificates for the machine.
- The device running Apogee must be signed in to the same tailnet (Tailscale app running).

### `.lan` and other non-standard local TLDs
Apple's App Transport Security treats only certain names as "local". If your server uses a
custom local TLD (e.g. `http://nas.lan:8080`) and sign-in fails, try the server's **IP
address** or its **`.local`** (mDNS/Bonjour) name instead.

### Cloudflare Access (Zero Trust) in front of your server
If your BookOrbit server sits behind Cloudflare Access, interactive browser sign-in doesn't
work for an app. Apogee supports **service tokens** — create one in the Cloudflare Zero Trust
dashboard (*Access → Service Auth → Service Tokens*) and enter the **Client ID** and
**Client Secret** when adding the server in Apogee.

### Still failing?
- Confirm the URL loads from Safari **on the same device/network** first.
- Hotel/café Wi-Fi with a captive portal can make a dead server look "reachable" — try on
  cellular or home Wi-Fi.
- Post in [Q&A](https://github.com/briarrrn/apogee-issues/discussions/categories/q-a) with
  your setup (server version, URL *shape* — no need to share the real address — and the exact
  error you see).
