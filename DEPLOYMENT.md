# Project Pantheon — Hostinger KVM 2 Deployment Guide

> **Architecture Summary:**
> - **Frontend:** Next.js 16 (multi-tenant whitelabel via subdomain + slug routing)
> - **Backend:** Node.js + Express + TypeScript
> - **Database:** MongoDB
> - **Whitelabel routing:** `orgslug.careerstudio.net` → Nginx wildcard → Next.js middleware → `/whitelabel/[slug]`
> - **Process manager:** PM2
> - **Reverse proxy:** Nginx
> - **SSL:** Let's Encrypt (wildcard cert for `*.careerstudio.net`)
> - **GitHub repo:** https://github.com/maitri0204/Project-Pantheon
> - **Server path:** `/var/www/Project-Pantheon/`

---

## Table of Contents

1. [Prerequisites & Hostinger KVM 2 Specs](#1-prerequisites)
2. [DNS Configuration](#2-dns-configuration)
3. [Server Initial Setup](#3-server-initial-setup)
4. [Install Required Software](#4-install-required-software)
5. [Install & Secure MongoDB](#5-install--secure-mongodb)
6. [Upload / Clone Your Code](#6-upload--clone-your-code)
7. [Configure Environment Variables](#7-configure-environment-variables)
8. [Build the Backend](#8-build-the-backend)
9. [Build the Frontend](#9-build-the-frontend)
10. [Seed the Platform](#10-seed-the-platform)
11. [Configure PM2 (Process Manager)](#11-configure-pm2-process-manager)
12. [Configure Nginx (Reverse Proxy + Wildcard Subdomain)](#12-configure-nginx)
13. [SSL Certificate (Wildcard via Let's Encrypt)](#13-ssl-certificate-wildcard)
14. [Set NEXT_PUBLIC_MAIN_DOMAIN for Whitelabel Middleware](#14-set-next_public_main_domain)
15. [Firewall Configuration](#15-firewall-configuration)
16. [Verify Everything Works](#16-verify-everything-works)
17. [Optional: Custom Domains per Organization](#17-optional-custom-domains-per-organization)
18. [Maintenance & Updates](#18-maintenance--updates)
19. [Troubleshooting](#19-troubleshooting)

---

## 1. Prerequisites

### What You Need Before Starting

| Item | Details |
|------|---------|
| Hostinger KVM 2 VPS | Ubuntu 22.04 LTS recommended |
| Domain name | `careerstudio.net` |
| SSH access | Root user (`root@srv908191`) |
| GitHub repo | https://github.com/maitri0204/Project-Pantheon |
| MongoDB Atlas (optional) | Alternatively run MongoDB locally on the VPS |
| SMTP credentials | For OTP + transactional emails (e.g., Gmail App Password, SendGrid, Brevo) |
| Razorpay keys | `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` |

### KVM 2 Specs (Hostinger)
- 2 vCPU, 8 GB RAM, 100 GB NVMe SSD
- This is sufficient to run both frontend + backend + MongoDB on a single VPS.

---

## 2. DNS Configuration

Configure these DNS records at your domain registrar (Hostinger DNS manager or wherever your domain is).

> Replace `YOUR_VPS_IP` with your actual Hostinger KVM 2 IP address (find it in the Hostinger VPS panel).
> Domain: **careerstudio.net**

### Required DNS Records

```
Type    Name          Value           TTL
------  ------------  --------------  -----
A       @             YOUR_VPS_IP     300
A       www           YOUR_VPS_IP     300
A       *             YOUR_VPS_IP     300   ← CRITICAL: wildcard for org subdomains
```

The `*` (wildcard) A record is the most important one. It ensures that any subdomain like:
- `techcorp.careerstudio.net`
- `acme.careerstudio.net`
- `school-xyz.careerstudio.net`

...all resolve to your VPS, where Nginx handles them.

> **Note:** DNS propagation can take 5–30 minutes. You can check propagation with `dig +short careerstudio.net` or https://dnschecker.org.

---

## 3. Server Initial Setup

SSH into your server:

```bash
ssh root@srv908191
```

> **Note:** You are already running as `root` on Hostinger KVM 2. You do not need to create a separate user. All commands below run as `root` directly (no `sudo` prefix needed, but it's included for clarity).

### 3.2 Update the system

```bash
apt update && apt upgrade -y
```

### 3.3 Set the server timezone

```bash
timedatectl set-timezone Asia/Kolkata
```

---

## 4. Install Required Software

### 4.1 Install Node.js 20 LTS

```bash
# Install Node.js 20 via NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node -v   # should be v20.x.x
npm -v
```

### 4.2 Install PM2 (process manager)

```bash
sudo npm install -g pm2
```

### 4.3 Install Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

### 4.4 Install Certbot for SSL

```bash
sudo apt install -y certbot python3-certbot-nginx
```

### 4.5 Install Git

```bash
sudo apt install -y git
```

### 4.6 Install build tools (needed for some npm packages)

```bash
sudo apt install -y build-essential
```

---

## 5. Install & Secure MongoDB

> **Option A (Recommended for production):** Use MongoDB Atlas free/paid tier and skip this section, just use the Atlas connection string in your `.env`.
>
> **Option B:** Install MongoDB locally on the VPS (shown below).

### 5.1 Install MongoDB 7.x

```bash
# Import MongoDB public GPG key
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor

# Add MongoDB repository
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] \
  https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

sudo apt update
sudo apt install -y mongodb-org

# Enable and start
sudo systemctl enable mongod
sudo systemctl start mongod

# Verify it's running
sudo systemctl status mongod
```

### 5.2 Create a MongoDB database user (Security)

```bash
mongosh
```

Inside the MongoDB shell:

```javascript
use admin
db.createUser({
  user: "pantheonAdmin",
  pwd: "STRONG_PASSWORD_HERE",
  roles: [{ role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase"]
})
exit
```

### 5.3 Enable MongoDB authentication

```bash
sudo nano /etc/mongod.conf
```

Find the `security` section and add:

```yaml
security:
  authorization: enabled
```

Restart MongoDB:

```bash
sudo systemctl restart mongod
```

### 5.4 Your MongoDB connection string will be:

```
mongodb://pantheonAdmin:STRONG_PASSWORD_HERE@localhost:27017/pantheon_db?authSource=admin
```

---

## 6. Upload / Clone Your Code

Choose one method:

### Method A: Git Clone (from GitHub)

```bash
cd /var/www
git clone https://github.com/maitri0204/Project-Pantheon.git
# This creates: /var/www/Project-Pantheon/
cd Project-Pantheon
```

### Method B: Upload via SCP (from your local machine)

Run this from your **local machine** (Windows PowerShell or WSL):

```bash
scp -r "C:\Users\aksha\Desktop\Kareer Studio\Project-Pantheon\backend" root@srv908191:/var/www/Project-Pantheon/
scp -r "C:\Users\aksha\Desktop\Kareer Studio\Project-Pantheon\frontend" root@srv908191:/var/www/Project-Pantheon/
```

### Final directory structure on the server:

```
/var/www/Project-Pantheon/
├── backend/
│   ├── src/
│   ├── package.json
│   └── tsconfig.json
└── frontend/
    ├── src/
    ├── package.json
    └── next.config.ts
```

---

## 7. Configure Environment Variables

### 7.1 Backend `.env`

```bash
cd /var/www/Project-Pantheon/backend
nano .env
```

Paste and fill in all values:

```env
# ─── Server ───────────────────────────────────────────────
PORT=5014
NODE_ENV=production

# ─── MongoDB ──────────────────────────────────────────────
# If using local MongoDB:
MONGODB_URI=mongodb://pantheonAdmin:STRONG_PASSWORD_HERE@localhost:27017/pantheon_db?authSource=admin
DB_NAME=pantheon_db

# If using MongoDB Atlas:
# MONGODB_URI=mongodb+srv://USER:PASS@cluster.mongodb.net/?retryWrites=true&w=majority
# DB_NAME=pantheon_db

# ─── JWT ──────────────────────────────────────────────────
JWT_SECRET=GENERATE_A_LONG_RANDOM_SECRET_HERE_64_CHARS_MIN
JWT_EXPIRES_IN=7d

# ─── Frontend URL (CORS) ──────────────────────────────────
# Comma-separated list of allowed origins
# Include your main domain AND wildcard won't work here — list them or use a broad rule
FRONTEND_URL=https://careerstudio.net,https://www.careerstudio.net

# ─── SMTP (Email) ─────────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-gmail-app-password

# ─── Razorpay ─────────────────────────────────────────────
RAZORPAY_KEY_ID=rzp_live_XXXXXXXXXXXXXXXX
RAZORPAY_KEY_SECRET=XXXXXXXXXXXXXXXXXXXXXXXX

# ─── Superadmin (used in bootstrap) ──────────────────────
SUPERADMIN_EMAIL=your-superadmin@email.com
SUPERADMIN_PASSWORD=StrongSuperAdminPassword123!
```

> **Generate a JWT secret:**
> ```bash
> node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
> ```

### 7.2 Frontend `.env.local`

```bash
cd /var/www/Project-Pantheon/frontend
nano .env.local
```

```env
# ─── API URL ──────────────────────────────────────────────
# This is the public URL of your backend API
NEXT_PUBLIC_API_URL=https://careerstudio.net/api

# ─── Main Domain (Whitelabel Middleware) ──────────────────
# CRITICAL: This tells the Next.js middleware what the "root" domain is
# so it can distinguish main domain traffic from whitelabel subdomain traffic
NEXT_PUBLIC_MAIN_DOMAIN=careerstudio.net

# ─── Razorpay Public Key ──────────────────────────────────
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_live_XXXXXXXXXXXXXXXX
```

> **IMPORTANT — NEXT_PUBLIC_MAIN_DOMAIN:**
> The frontend `middleware.ts` uses this value to detect whether an incoming request is on the main domain or a whitelabel organization subdomain. Without this set correctly, ALL traffic will be treated as main domain traffic, and whitelabel subdomains will not route to `/whitelabel/[slug]`.

---

## 8. Build the Backend

```bash
cd /var/www/Project-Pantheon/backend

# Install dependencies
npm install

# Compile TypeScript to JavaScript
npm run build

# Verify dist/ was created
ls dist/
# Should show: server.js, app.js, and all compiled files
```

---

## 9. Build the Frontend

```bash
cd /var/www/Project-Pantheon/frontend

# Install dependencies
npm install

# Build Next.js for production
npm run build
```

> The build will create a `.next/` directory with the production output.
>
> **Note:** `npm run build` reads `.env.local` at build time for `NEXT_PUBLIC_*` variables. Make sure `.env.local` is configured **before** running the build.

---

## 10. Seed the Platform

Run the seed scripts to initialize the superadmin, platform organization, and assessments:

```bash
cd /var/www/Project-Pantheon/backend

# Seed the platform (creates superadmin + platform org)
npm run seed:platform

# Seed the questions (populates the question bank)
npm run seed:questions
```

> Run these only **once** on first deployment. Re-running them on an already-seeded DB is generally safe (they check for existing records) but verify the seed scripts for idempotency.

---

## 11. Configure PM2 (Process Manager)

PM2 keeps your Node.js processes alive, restarts them on crash, and starts them automatically on server reboot.

### 11.1 Start the backend

```bash
# --cwd ensures dotenv finds the .env file regardless of where PM2 was invoked from
pm2 start /var/www/Project-Pantheon/backend/dist/server.js \
  --name pantheon-backend \
  --cwd /var/www/Project-Pantheon/backend
```

### 11.2 Start the frontend

```bash
# next start --port 3014 tells Next.js to listen on port 3014
pm2 start node_modules/.bin/next \
  --name pantheon-frontend \
  --cwd /var/www/Project-Pantheon/frontend \
  -- start --port 3014
```

### 11.3 Verify both are running

```bash
pm2 status
# Both pantheon-backend and pantheon-frontend should show: online
```

### 11.4 Save PM2 state and enable startup

```bash
pm2 save
pm2 startup
```

PM2 will print a command to run. Copy and run it. It looks like:

```bash
env PATH=$PATH:/usr/bin pm2 startup systemd -u root --hp /root
```

---

## 12. Configure Nginx

Nginx sits in front of both apps. It handles:
- SSL termination
- Routing `careerstudio.net` and `www.careerstudio.net` → Next.js frontend (port 3014)
- Routing `careerstudio.net/api/*` → Express backend (port 5014)
- **Wildcard subdomains** `*.careerstudio.net` → Next.js frontend (port 3014), which then uses `middleware.ts` to rewrite to `/whitelabel/[slug]`

### 12.1 Remove default Nginx config

```bash
sudo rm /etc/nginx/sites-enabled/default
```

### 12.2 Create main domain config

```bash
sudo nano /etc/nginx/sites-available/pantheon
```

Paste the following — already filled in with your domain `careerstudio.net`:

```nginx
# ─── WebSocket Connection upgrade map ────────────────────
# Sends "Connection: upgrade" only for real WebSocket requests;
# sends "" (empty) for regular HTTP — required for HTTP/2 compatibility.
map $http_upgrade $connection_upgrade {
    default  upgrade;
    ''       "";
}

# ─── Upstream Services ────────────────────────────────────
upstream pantheon_frontend {
    server 127.0.0.1:3014;
}

upstream pantheon_backend {
    server 127.0.0.1:5014;
}

# ─── HTTP → HTTPS redirect for main domain ────────────────
server {
    listen 80;
    listen [::]:80;
    server_name careerstudio.net www.careerstudio.net;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# ─── HTTP → HTTPS redirect for wildcard subdomains ────────
server {
    listen 80;
    listen [::]:80;
    server_name *.careerstudio.net;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# ─── Main domain HTTPS ────────────────────────────────────
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name careerstudio.net www.careerstudio.net;

    ssl_certificate     /etc/letsencrypt/live/careerstudio.net/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/careerstudio.net/privkey.pem;
    include             /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam         /etc/letsencrypt/ssl-dhparams.pem;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Increase body size limit (backend accepts up to 15mb for logo uploads)
    client_max_body_size 20m;

    # API routes → backend (Express on port 5014)
    location /api/ {
        proxy_pass         http://pantheon_backend;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 60s;
        # Prevent hop-by-hop headers from reaching the HTTP/2 client
        proxy_hide_header  Connection;
        proxy_hide_header  Keep-Alive;
    }

    # Everything else → Next.js frontend (port 3014)
    location / {
        proxy_pass         http://pantheon_frontend;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 60s;
        # Required for Next.js RSC streaming over HTTP/2
        proxy_buffering    off;
        # Strip hop-by-hop headers from Next.js response — required when
        # Nginx serves HTTP/2 clients; Connection/Keep-Alive in an HTTP/2
        # response is a protocol violation → ERR_HTTP2_PROTOCOL_ERROR
        proxy_hide_header  Connection;
        proxy_hide_header  Keep-Alive;
    }
}

# ─── Wildcard subdomains HTTPS (whitelabel orgs) ──────────
# e.g., techcorp.careerstudio.net → Next.js → middleware.ts → /whitelabel/techcorp
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name *.careerstudio.net;

    # Use the wildcard certificate
    ssl_certificate     /etc/letsencrypt/live/careerstudio.net/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/careerstudio.net/privkey.pem;
    include             /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam         /etc/letsencrypt/ssl-dhparams.pem;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    client_max_body_size 20m;

    # All requests go to Next.js — middleware.ts handles the subdomain detection
    # and rewrites the path to /whitelabel/[slug]/...
    location / {
        proxy_pass         http://pantheon_frontend;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        # Required for Next.js RSC streaming over HTTP/2
        proxy_buffering    off;
        # Strip hop-by-hop headers from Next.js response — required when
        # Nginx serves HTTP/2 clients; Connection/Keep-Alive in an HTTP/2
        # response is a protocol violation → ERR_HTTP2_PROTOCOL_ERROR
        proxy_hide_header  Connection;
        proxy_hide_header  Keep-Alive;
    }
}
```

### 12.3 Enable the config and test

```bash
sudo ln -s /etc/nginx/sites-available/pantheon /etc/nginx/sites-enabled/pantheon

# Test config syntax
sudo nginx -t

# If OK, reload Nginx
sudo systemctl reload nginx
```

---

## 13. SSL Certificate (Wildcard)

A wildcard certificate covers `*.careerstudio.net` (all subdomains) as well as `careerstudio.net`. This is **required** for whitelabel subdomains to work over HTTPS.

Wildcard certs require DNS challenge validation (Certbot cannot use HTTP challenge for wildcards).

### 13.1 Get wildcard certificate using DNS challenge

```bash
sudo certbot certonly \
  --manual \
  --preferred-challenges dns \
  -d careerstudio.net \
  -d "*.careerstudio.net"
```

Certbot will pause and ask you to create a DNS TXT record:

```
Please deploy a DNS TXT record under the name:
_acme-challenge.careerstudio.net

with the following value:
SOME_RANDOM_VALUE_HERE
```

1. Go to your DNS provider (Hostinger DNS manager)
2. Add a TXT record:
   - **Name:** `_acme-challenge`
   - **Value:** `SOME_RANDOM_VALUE_HERE` (the value Certbot shows)
   - **TTL:** 300
3. Wait ~60 seconds for DNS propagation, then press Enter in the terminal

### 13.2 If you use Hostinger DNS (API method — easier auto-renewal)

Install Certbot's Hostinger DNS plugin if available, or use Cloudflare to manage DNS for auto-renewal:

```bash
# Alternative: Use acme.sh which supports Hostinger via DNS API
# Check https://github.com/acmesh-official/acme.sh/wiki for DNS providers
```

For simplicity, manual renewal every 90 days works if you prefer not to set up DNS API.

### 13.3 Set up auto-renewal

```bash
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer

# Test renewal dry-run
sudo certbot renew --dry-run
```

> **Note:** For wildcard certs with manual DNS challenge, auto-renewal requires the DNS API. Consider using Cloudflare as your DNS provider — Certbot has a Cloudflare plugin that fully automates wildcard renewal.

### 13.4 Reload Nginx after cert creation

```bash
sudo systemctl reload nginx
```

---

## 14. Set NEXT_PUBLIC_MAIN_DOMAIN

This is the **most critical whitelabel-specific step**.

The frontend `middleware.ts` reads `process.env.NEXT_PUBLIC_MAIN_DOMAIN` to decide whether a request comes from a whitelabel subdomain. The logic is:

```typescript
// middleware.ts (simplified)
const mainDomains = [
  "localhost",
  "127.0.0.1",
  process.env.NEXT_PUBLIC_MAIN_DOMAIN || "pantheon.local"
];

if (hostname is NOT a main domain) {
  // Rewrite to /whitelabel/[subdomain]
}
```

**What this means for production:**

| Request | NEXT_PUBLIC_MAIN_DOMAIN | Result |
|---------|------------------------|--------|
| `careerstudio.net/dashboard` | `careerstudio.net` | Passes through normally |
| `techcorp.careerstudio.net/` | `careerstudio.net` | Rewritten to `/whitelabel/techcorp` |
| `school.careerstudio.net/student` | `careerstudio.net` | Rewritten to `/whitelabel/school/student` |

**This value must be set in `.env.local` BEFORE running `npm run build`:**

```env
NEXT_PUBLIC_MAIN_DOMAIN=careerstudio.net
```

If you change this after building, you must **rebuild the frontend**:

```bash
cd /var/www/Project-Pantheon/frontend
npm run build
pm2 restart pantheon-frontend
```

---

## 15. Firewall Configuration

```bash
# Install UFW if not present
sudo apt install -y ufw

# Allow SSH (IMPORTANT: do this first to avoid locking yourself out)
sudo ufw allow OpenSSH

# Allow HTTP and HTTPS
sudo ufw allow 'Nginx Full'

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

> **Do NOT open ports 3014, 5014, or 27017 to the public.** These run locally and are proxied by Nginx. Only ports 80 and 443 should be publicly accessible.

---

## 16. Verify Everything Works

### 16.1 Check backend health

```bash
curl https://careerstudio.net/api/health
# Expected: {"message":"Assessment Centre backend is running"}
```

### 16.2 Check frontend loads

```bash
curl -I https://careerstudio.net
# Expected: HTTP/2 200
```

### 16.3 Check PM2 processes

```bash
pm2 status
pm2 logs pantheon-backend --lines 20
pm2 logs pantheon-frontend --lines 20
```

### 16.4 Test whitelabel subdomain routing

1. Log in as superadmin → create or find an organization with slug `testorg`
2. Visit `https://testorg.careerstudio.net`
3. You should see the organization's branded portal (not a 404 or the main homepage)

### 16.5 Check Nginx logs if something is wrong

```bash
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

---

## 17. Optional: Custom Domains per Organization

Some organizations may want their own domain (e.g., `portal.acme.com`) instead of `acme.careerstudio.net`.

### Steps:

1. **Organization's DNS:** They add a CNAME record:
   ```
   portal.acme.com  CNAME  careerstudio.net
   ```

2. **Add a new Nginx server block** for that domain:

   ```bash
   sudo nano /etc/nginx/sites-available/acme-custom
   ```

   ```nginx
   server {
       listen 443 ssl;
       server_name portal.acme.com;

       ssl_certificate     /etc/letsencrypt/live/portal.acme.com/fullchain.pem;
       ssl_certificate_key /etc/letsencrypt/live/portal.acme.com/privkey.pem;

       location / {
           proxy_pass http://127.0.0.1:3014;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

3. **Issue a certificate** for `portal.acme.com`:
   ```bash
   sudo certbot --nginx -d portal.acme.com
   ```

4. **Update Next.js middleware** to recognize `portal.acme.com` as a whitelabel domain and map it to the correct slug. You would need a database lookup or a configuration map.

> The current `middleware.ts` handles this via the general "not main domain → extract subdomain" logic. For fully custom domains (non-subdomain), you need to extend the middleware to look up the domain in the Organization collection.

---

## 18. Maintenance & Updates

### Deploy a new backend version

```bash
cd /var/www/Project-Pantheon/backend
git pull origin main           # or re-upload files
npm install                    # in case of new dependencies
npm run build                  # recompile TypeScript
pm2 restart pantheon-backend
```

### Deploy a new frontend version

```bash
cd /var/www/Project-Pantheon/frontend
git pull origin main
npm install
npm run build                  # rebuilds .next/
pm2 restart pantheon-frontend
```

### View logs

```bash
pm2 logs                       # all logs
pm2 logs pantheon-backend      # backend only
pm2 logs pantheon-frontend     # frontend only
pm2 logs --lines 100           # last 100 lines
```

### Monitor resource usage

```bash
pm2 monit
```

### Restart all

```bash
pm2 restart all
```

### MongoDB backup

```bash
# Export database
mongodump --uri="mongodb://pantheonAdmin:PASSWORD@localhost:27017/pantheon_db?authSource=admin" \
  --out=/var/backups/pantheon-$(date +%F)

# Restore
mongorestore --uri="mongodb://pantheonAdmin:PASSWORD@localhost:27017/pantheon_db?authSource=admin" \
  /var/backups/pantheon-YYYY-MM-DD/pantheon_db
```

Set up a cron job for automated daily backups:

```bash
sudo crontab -e
```

Add:

```cron
0 2 * * * mongodump --uri="mongodb://pantheonAdmin:PASSWORD@localhost:27017/pantheon_db?authSource=admin" --out=/var/backups/pantheon-$(date +\%F) --quiet
```

---

## 19. Troubleshooting

### Problem: Whitelabel subdomain shows main homepage instead of org portal

**Cause:** `NEXT_PUBLIC_MAIN_DOMAIN` is not set or wrong.

**Fix:**
1. Edit `frontend/.env.local` → set `NEXT_PUBLIC_MAIN_DOMAIN=careerstudio.net`
2. Rebuild: `cd /var/www/Project-Pantheon/frontend && npm run build`
3. Restart: `pm2 restart pantheon-frontend`

---

### Problem: `techcorp.careerstudio.net` gives SSL error

**Cause:** Your SSL certificate doesn't cover the subdomain.

**Fix:** Make sure you requested a **wildcard** cert (`-d "*.careerstudio.net"`) in step 13. A cert for just `careerstudio.net` does **not** cover subdomains.

---

### Problem: Backend API returns 502 Bad Gateway

**Cause:** The backend process is down or crashed.

**Fix:**
```bash
pm2 status                    # check if pantheon-backend is running
pm2 logs pantheon-backend     # check for crash errors
pm2 restart pantheon-backend
```

---

### Problem: CORS errors in browser for API calls from subdomains

**Cause:** The backend `FRONTEND_URL` env var only lists the main domain.

**Fix:** The backend `app.ts` parses `FRONTEND_URL` as a comma-separated list. You can't easily list all org subdomains. Instead, extend the CORS config to allow all subdomains:

```typescript
// backend/src/app.ts — update the cors config:
app.use(
  cors({
    origin: (origin, callback) => {
      const allowed = process.env.FRONTEND_URL?.split(",").map(v => v.trim()) || [];
      const mainDomain = process.env.MAIN_DOMAIN || "careerstudio.net";
      if (
        !origin ||
        allowed.includes(origin) ||
        origin.endsWith(`.${mainDomain}`)
      ) {
        callback(null, true);
      } else {
        callback(new Error("Not allowed by CORS"));
      }
    },
    credentials: true,
  })
);
```

Add `MAIN_DOMAIN=careerstudio.net` to backend `.env`.

---

### Problem: Email OTPs not being sent

**Cause:** SMTP credentials are missing or incorrect.

**Fix:**
1. Check backend `.env` for `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`
2. If using Gmail, ensure you're using an **App Password** (not your regular password): https://myaccount.google.com/apppasswords
3. If credentials are missing, the backend falls back to logging OTPs to console — check `pm2 logs pantheon-backend`

---

### Problem: 413 Request Entity Too Large (logo upload fails)

**Cause:** Nginx body size limit.

**Fix:** Ensure `client_max_body_size 20m;` is in your Nginx config (already included in the config above).

---

### Problem: MongoDB connection refused

**Cause:** MongoDB is not running or auth is wrong.

**Fix:**
```bash
sudo systemctl status mongod
sudo systemctl start mongod

# Test connection
mongosh "mongodb://pantheonAdmin:PASSWORD@localhost:27017/pantheon_db?authSource=admin"
```

---

## Quick Reference: File Locations on Server

| What | Path |
|------|------|
| Backend source | `/var/www/Project-Pantheon/backend/` |
| Backend env | `/var/www/Project-Pantheon/backend/.env` |
| Backend build output | `/var/www/Project-Pantheon/backend/dist/` |
| Frontend source | `/var/www/Project-Pantheon/frontend/` |
| Frontend env | `/var/www/Project-Pantheon/frontend/.env.local` |
| Frontend build output | `/var/www/Project-Pantheon/frontend/.next/` |
| Nginx config | `/etc/nginx/sites-available/pantheon` |
| SSL certificates | `/etc/letsencrypt/live/careerstudio.net/` |
| MongoDB data | `/var/lib/mongodb/` |
| Nginx logs | `/var/log/nginx/` |
| PM2 logs | `~/.pm2/logs/` |

---

## Deployment Checklist

- [ ] DNS: A record for `@`, `www`, and `*` pointing to VPS IP
- [ ] Node.js 20 installed
- [ ] MongoDB running and secured with auth
- [ ] Code uploaded to `/var/www/Project-Pantheon/`
- [ ] Backend `.env` configured (MongoDB URI, JWT secret, SMTP, Razorpay)
- [ ] Frontend `.env.local` configured (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_MAIN_DOMAIN`)
- [ ] Backend built (`npm run build` in `/backend`)
- [ ] Frontend built (`npm run build` in `/frontend`)
- [ ] Platform seeded (`npm run seed:platform`, `npm run seed:questions`)
- [ ] PM2 started and saved (`pm2 start ...` for backend and frontend, then `pm2 save`)
- [ ] PM2 startup configured (`pm2 startup`)
- [ ] Nginx config created and enabled
- [ ] Wildcard SSL certificate obtained for `careerstudio.net` and `*.careerstudio.net`
- [ ] Nginx reloaded with SSL config
- [ ] Firewall enabled (UFW: SSH + Nginx Full only)
- [ ] Health check: `curl https://careerstudio.net/api/health` returns 200
- [ ] Whitelabel test: `https://testorg.careerstudio.net` shows org portal
