# Walkthrough: `deploy/Caddyfile` (M10)
- `{$MINIDB_DOMAIN} { ... }`: a site for the domain from the environment. Caddy gets a certificate for it from Let's
  Encrypt (via the HTTP or TLS challenge on ports 80/443), renews it, and redirects HTTP to HTTPS, all by default.
- `reverse_proxy minidb:8080 { flush_interval -1 }`: forward to the server by its compose service name; `-1` = flush
  every write immediately, so each Server-Sent Events tick reaches the browser at once instead of sitting in a buffer.
- Headers: HSTS (browsers use HTTPS only for a year), `nosniff`, and `-Server` removes the header that names the software.
- Caddy sets `X-Forwarded-For` for the server. By default it does not pass on a value the client sent (only proxies
  listed as `trusted_proxies` are believed), so the header's last entry, which the server reads (M7 fix), is the real
  client. Tested: 10 sessions from one client, then 429.
