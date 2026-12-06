# Moving a Project from Render to the VPS — Step-by-Step Guide

This documents exactly how `astrodilipsharma.com` was moved off Render onto the shared
VPS, so the same steps can be repeated for other Render projects later. The VPS already
hosts other unrelated sites (angelequities.cloud, datingmet, shaadiwali, slot) — every
step below is written to add a new, fully isolated site without ever touching the
others.

## VPS details

- Host: `srv1404657.hstgr.cloud` — IP `76.13.243.165`
- OS: Ubuntu 24.04 LTS
- SSH port: **2222** (not 22 — sshd listens on both, but 22 has historically had
  connection resets; always use `-p 2222`)
- Web server: nginx, one server block per site in `/etc/nginx/sites-available/`,
  symlinked into `/etc/nginx/sites-enabled/`
- Each site gets its own low-privilege **deploy user** — never use `root` for CI

## One-time setup per new project

### 1. Create an isolated deploy user

Do this once per project, over SSH as root:

```bash
ssh -p 2222 -i ~/.ssh/astrodilip_vps root@76.13.243.165 '
set -e
useradd -m -s /bin/bash <project>-deploy
mkdir -p /home/<project>-deploy/.ssh
chmod 700 /home/<project>-deploy/.ssh
touch /home/<project>-deploy/.ssh/authorized_keys
chmod 600 /home/<project>-deploy/.ssh/authorized_keys
chown -R <project>-deploy:<project>-deploy /home/<project>-deploy/.ssh
mkdir -p /var/www/<project>/dist
chown -R <project>-deploy:<project>-deploy /var/www/<project>
echo "<project>-deploy ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx" > /etc/sudoers.d/<project>-nginx-reload
chmod 440 /etc/sudoers.d/<project>-nginx-reload
visudo -cf /etc/sudoers.d/<project>-nginx-reload
'
```

Generate a dedicated keypair on your own machine for this project's CI (never reuse
the root key for deploys):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<project>_deploy -N "" -C "github-actions-deploy-<project>"
```

Append the **public** key to that user's `authorized_keys` on the VPS (append, don't
overwrite — never touch other users' keys):

```bash
ssh -p 2222 -i ~/.ssh/astrodilip_vps root@76.13.243.165 \
  'echo "PASTE_PUBLIC_KEY_HERE" >> /home/<project>-deploy/.ssh/authorized_keys'
```

This user can **only** write to `/var/www/<project>/` and reload nginx — nothing else
on the box, even if the CI key ever leaked.

### 2. Add the nginx site config

```bash
ssh -p 2222 -i ~/.ssh/astrodilip_vps root@76.13.243.165 'cat > /etc/nginx/sites-available/<domain> <<EOF
server {
    listen 80;
    listen [::]:80;
    server_name <domain> www.<domain>;

    root /var/www/<project>/dist;
    index index.html;

    location / {
        try_files \$uri \$uri/ /index.html;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|woff|woff2|ttf|eot)\$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
EOF
ln -sf /etc/nginx/sites-available/<domain> /etc/nginx/sites-enabled/<domain>
nginx -t && systemctl reload nginx'
```

`nginx -t` **must** pass before reloading. This only creates a new file and a new
symlink — it never edits an existing site's config.

### 3. Test before touching DNS

Build locally and copy the build up manually once, then hit the VPS directly with a
`Host` header — this proves everything works while the live domain is still on Render:

```bash
npm run build
scp -P 2222 -i ~/.ssh/<project>_deploy -r dist/* <project>-deploy@76.13.243.165:/var/www/<project>/dist/
curl -H "Host: <domain>" http://76.13.243.165/
```

### 4. GitHub Actions auto-deploy

Add `.github/workflows/deploy.yml` (see the one in this repo for the working
template). It needs these repo secrets (Settings → Secrets and variables → Actions):

- Any `VITE_*` / build-time env vars the app needs
- `VPS_SSH_PRIVATE_KEY` — the **private** half of the deploy-only keypair from step 1

The workflow builds, then `rsync`s `dist/` to `/var/www/<project>/dist/` as the deploy
user, then runs `sudo systemctl reload nginx` (allowed only via the scoped sudoers
rule above).

### 5. Switch DNS over — read this carefully

This is the step that actually goes live and is the one most likely to go wrong.

**There are two different settings, easy to confuse:**

1. **Nameservers** — decides *which company's DNS system* the whole internet asks
   about the domain at all.
2. **DNS records (A / CNAME)** — the actual "which server" answer, only relevant if
   the nameservers above point to the system where you're editing those records.

**Check the nameservers first**, before touching any A/CNAME record:

```bash
nslookup -type=NS <domain> 8.8.8.8
```

If this doesn't show your registrar's own nameservers (e.g. `dns1-4.bigrock.in`), any
DNS record you edit in that registrar's panel is being made in a zone the internet
never actually looks at — you'll wait forever for "propagation" that will never
happen. Fix the nameservers first (registrar's domain settings, not the DNS-records
page), then move to step below. Nameserver changes can take several hours to
propagate on their own.

Once nameservers are confirmed correct, update:

- **A record**: `<domain>` → `76.13.243.165`
- **CNAME**: `www.<domain>` → `<domain>` (or another A record to the same IP)

**Do not** remove the domain from Render until DNS has actually finished propagating
everywhere (check with `nslookup <domain> 8.8.8.8` and `1.1.1.1` — both should show
`76.13.243.165`). Removing it too early means visitors still on cached old DNS will
hit Render and get an error, instead of just seeing the (still working) old site.

### 6. SSL — do this immediately, don't leave it for later

**Important gotcha we hit**: until a site has its own HTTPS server block, any `https://`
request to it falls through to whichever *other* site on the box happens to be the
default HTTPS server — meaning visitors could briefly see a **different project's
site** under your domain name. This isn't data mixing or any real compromise, it's
just nginx's default-vhost fallback behavior, but it looks alarming and should be
closed as soon as DNS points to the VPS, not left until "later":

```bash
ssh -p 2222 -i ~/.ssh/astrodilip_vps root@76.13.243.165 \
  'certbot --nginx -d <domain> -d www.<domain> --non-interactive --agree-tos -m <your-email> --redirect'
```

This only edits `/etc/nginx/sites-enabled/<domain>` (adding the SSL block Certbot
manages) — it doesn't touch any other site's certificate or config. Verify immediately:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://<domain>/
```

## Everyday workflow after setup

Once the above is done, day-to-day usage needs **no VPS/SSH access at all**:

1. Push to `main`
2. Check the **Actions** tab on GitHub — green check = deployed, red = failed (click
   in to see why)
3. Visit the live domain to confirm

## Quick reference: things to always check on a shared box like this

- `ls /etc/nginx/sites-enabled/` before and after any change — confirm nothing besides
  your own site's symlink was added/removed
- `nginx -t` before every `reload` — never `restart` (restart briefly drops all sites,
  reload doesn't)
- Never SSH in as `root` for routine deploys — only for one-time setup like this
- `systemctl status <service> --no-pager` and `pm2 list` are safe, read-only ways to
  see what else is running on the box without risk of changing anything
