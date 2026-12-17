# Quick VPS & Nginx Runbook

## 1. Check what is actually listening before changing configs
```bash
ss -tulpn
```

## 2. Verify syntax before reloading Nginx
```bash
nginx -t && systemctl reload nginx
```

## 3. Common 502 Bad Gateway checks
- Confirm the backend app is bound to `127.0.0.1` (or `0.0.0.0`) on the exact port set in `proxy_pass`.
- Check recent Nginx error logs:
```bash
tail -n 30 /var/log/nginx/error.log
```

## 4. Safe UFW firewall setup (check SSH port first)
```bash
# Verify custom SSH port in /etc/ssh/sshd_config before enabling UFW
ufw allow OpenSSH
ufw allow 'Nginx Full'
ufw enable
ufw status
```
