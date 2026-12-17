# ubuntu-nginx-ssl-kit

Personal baseline configs and quick-reference notes I use when setting up Nginx reverse proxies, Let's Encrypt SSL, and basic UFW rules on fresh Ubuntu VPS instances.

- `reverse-proxy.conf` — Standard HTTP reverse proxy block (ready for `certbot --nginx`) with WebSocket support and upload size limits.
- `troubleshooting.md` — Quick commands for checking `502 Bad Gateway` errors, port conflicts, and firewall rules without getting locked out.
