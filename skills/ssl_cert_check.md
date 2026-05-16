---
name: ssl_cert_check
description: "Check SSL certificate expiry, validity, and chain for any domain or local cert file"
triggers:
  - ssl certificate
  - cert expiry
  - certificate expired
  - https not working
  - ssl error
  - tls cert
  - certificate check
tools:
  - run_command
  - notify
---

# SSL Certificate Check

## Overview

Check certificate validity, expiry date, and chain before users notice the outage. Also useful for debugging HTTPS errors.

## Strategy

### Step 1 — Check a live domain

```bash
# Expiry date and subject
echo | openssl s_client -connect <domain>:443 -servername <domain> 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer

# Days until expiry (one-liner)
echo | openssl s_client -connect <domain>:443 -servername <domain> 2>/dev/null \
  | openssl x509 -noout -enddate \
  | sed 's/notAfter=//' \
  | xargs -I{} date -d "{}" +%s \
  | xargs -I{} sh -c 'echo $(( ($1 - $(date +%s)) / 86400 )) days remaining' _ {}
```

### Step 2 — Inspect a local cert file

```bash
# Full cert info
openssl x509 -in /path/to/cert.pem -noout -text

# Just expiry dates
openssl x509 -in /path/to/cert.pem -noout -dates

# Subject and issuer
openssl x509 -in /path/to/cert.pem -noout -subject -issuer
```

### Step 3 — Check the full chain

```bash
openssl s_client -connect <domain>:443 -servername <domain> 2>/dev/null \
  | openssl x509 -noout -text | grep -A2 "Issuer\|Subject\|Not"
```

### Step 4 — Verify cert matches private key

```bash
# These should output the same hash
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa -noout -modulus -in key.pem | openssl md5
```

### Step 5 — Check nginx/apache config uses the right cert

```bash
nginx -T 2>/dev/null | grep ssl_certificate
apachectl -S 2>/dev/null | grep -i ssl
```

### Step 6 — Renew with Certbot (Let's Encrypt)

```bash
# Dry run first
certbot renew --dry-run

# Actual renew
certbot renew

# Force renew a specific domain
certbot certonly --force-renew -d <domain>

# Check timer
systemctl status certbot.timer
```

## Rules

- Alert when < 30 days remaining — Let's Encrypt auto-renews at 30 days, but auto-renewal can fail
- A cert mismatch (cert doesn't match key) causes immediate HTTPS failure — check this first when HTTPS suddenly breaks
- If the chain is incomplete, some clients (mobile) will reject it even if browsers accept it
- Never restart nginx/apache after cert change without testing with `nginx -t` or `apachectl -t` first

## Quick Reference

| Task | Command |
|------|---------|
| Check live domain | `openssl s_client -connect <domain>:443` |
| Check local file | `openssl x509 -in cert.pem -noout -dates` |
| Days remaining | see Step 1 one-liner |
| Match cert + key | compare `openssl md5` of both |
| Renew Let's Encrypt | `certbot renew` |
| Test nginx config | `nginx -t` |
