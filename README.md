# Ansible: acme-dns (Docker) + acme.sh wildcard certs for Nginx

This project installs and configures:
- Docker Engine + Docker Compose plugin
- acme-dns (in Docker Compose)
- acme.sh (ACME client)
- DNS-01 wildcard issuance via acme-dns (CNAME delegation pattern)
- Installs cert/key to paths you choose (e.g. /etc/letsencrypt/live/<name>/fullchain.pem)
- Reloads Nginx on install/renew

## Quick start

1) Edit `inventory.ini` with your VPS IP/user
2) Edit variables in `roles/tls_acmedns/defaults/main.yml`
3) Run:
```bash
ansible-playbook -i inventory.ini playbook.yml
```

## One-time DNS step per domain (Strato)
After the first run, this playbook will print the `fulldomain` values you must CNAME to.

For each apex domain (e.g. appsyou.de), create at Strato DNS:
- CNAME: `_acme-challenge.appsyou.de` -> `<fulldomain>` (example: `abc123.auth.example.com`)

Then re-run the playbook (or set `issue_cert_now: true` after DNS is set).

## Notes
- Wildcards require DNS-01, so the first issuance will fail until the CNAME is added.
- Once set, renewals are automatic (acme.sh installs a cron job by default).
