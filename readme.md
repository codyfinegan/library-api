# Library Backend

This is the PHP-based backend that holds library items.

## Local development

The dev stack runs in Docker Compose: FrankenPHP (PHP 8.5) serving `public/` over HTTPS on `https://api.library.test`, plus Postgres 17. It's built assuming Docker runs on a remote/headless host that you reach over SSH — the browser and hosts file steps below happen on your **local machine**, not on the remote host.

### On the remote host (where Docker runs)

1. Install Docker + Docker Compose v2.
2. `cp .env.example .env`
3. `docker compose up -d --build`
4. Extract the Caddy internal CA's root certificate so you can trust it locally:
   ```
   docker compose exec php cat /data/caddy/pki/authorities/local/root.crt > frankenphp-local-ca.crt
   ```

### On your local machine (where the browser runs)

5. Copy the cert down:
   ```
   scp <user>@<remote-host>:<path-to-repo>/frankenphp-local-ca.crt .
   ```
6. Trust it in your OS's trust store (one-time — redo only if the `caddy_data` volume is ever wiped):
   - **Linux**: copy it to `/usr/local/share/ca-certificates/`, then run `sudo update-ca-certificates`.
   - **macOS**: `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain frankenphp-local-ca.crt`
   - **Windows** (admin PowerShell): `certutil -addstore -f "ROOT" frankenphp-local-ca.crt`
7. Forward the remote host's web ports to your machine over SSH, so the domain resolves to a local port without opening anything up on the remote firewall:
   ```
   ssh -L 443:localhost:443 -L 80:localhost:80 <user>@<remote-host>
   ```
   Keep that session open (or add a `LocalForward` block to `~/.ssh/config`). Note HTTP/3 (QUIC over UDP) doesn't tunnel over plain `ssh -L` (TCP only) — that's fine, Caddy falls back to HTTP/1.1 or 2.
8. Add this to your **local** hosts file (`/etc/hosts` on Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows — not the remote one):
   ```
   127.0.0.1 api.library.test
   ```
9. Visit `https://api.library.test` in your local browser.

### Teardown (on the remote host)

- `docker compose down` stops the stack, keeping data.
- `docker compose down -v` also wipes the database and the Caddy CA — step 4-6 will need to be redone afterwards.
