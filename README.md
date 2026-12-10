# 🎄 Discord Secret Santa Application

A self-setup, zero-exposure Secret Santa web application & Discord bot built with **Node 24 LTS**, **Express 5**, **React 19**, **Better-SQLite3**, and **Tailwind CSS**.

---

## 🔒 Security & Architecture Highlights

- **Zero Host Port Exposure**: Runs with 0 open host ports using **Cloudflare Tunnel (`cloudflared`)**. No Caddy or Nginx reverse proxies required!
- **Anti-Robot Shielding**: Includes `X-Robots-Tag: noindex, nofollow`, `robots.txt` Disallow: `/`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`.
- **Passcode Access Gate**: Web interface requires an Event Passcode (`santa2026`) before rendering signup forms or participant data. Passcodes are case-insensitive and ignore surrounding whitespace.
- **Discord Bot Slash Commands & Modals**: Native `/secret-santa signup`, `status`, `tracking`, `participants` and `info` interactions with ephemeral privacy (`flags: 64`); `participants-public` is the one command that posts visibly to the channel. Members can submit package tracking from Discord as well as the website. Discord signup needs no passcode: anyone who can run the command is in the drawing. Register the commands with the admin 1-Click Register button.
- **Cryptographic Matcher**: Fisher-Yates derangement algorithm guaranteeing no participant is assigned to themselves.

---

## 🚀 Quick Deployment Guide (Docker + Cloudflare Tunnel)

### Step 1: Create a Cloudflare Tunnel
1. Log into your [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/).
2. Navigate to **Networks** → **Tunnels** → **Create a Tunnel**.
3. Name your tunnel (e.g. `secret-santa`) and select Docker environment.
4. Copy your `CLOUDFLARE_TUNNEL_TOKEN`.
5. Under **Public Hostnames**, add:
   - **Subdomain**: `santa`
   - **Domain**: `lightmedia.club`
   - **Service**: `HTTP` → `secret-santa:3000`

### Step 2: Configure Environment
Copy `.env.example` to `.env` and paste your tunnel token:
```bash
cp .env.example .env
```

`ADMIN_PASSCODE` and `SIGNUP_PASSCODE` only seed a brand-new database; after first start, change passcodes in **Admin → Settings**.

### Step 3: Launch with Docker Compose
```bash
docker compose up -d
```

Your app will be live at `https://santa.lightmedia.club` with 0 exposed host ports!

---

## 🎅 Running the Event

- **Reopen Signups** (Admin dashboard) deletes the current matches and all submitted tracking info, and unlocks signups and profile edits. New signups still need an open signup deadline (in the future or unset); if it has passed, set a new one in Settings.
- **Redraw Secret Santa Matches** (shown once matches exist) replaces every assignment with a fresh draw, deletes submitted tracking info, and re-sends the Discord announcement if a webhook is configured.
- **Discord name changes**: Discord users are identified by their Discord account, not their username, so a rename is picked up automatically the next time they use a `/secret-santa` command. Web signups are linked to a Discord account the first time someone with the same name uses a command. No database migration is needed: existing participants keep working and are linked as they show up.
- **Incoming tracking**: After matches are drawn, `/secret-santa incoming-tracking` privately shows the last four characters of recognized tracking numbers submitted for you. It does not show live status. Re-register commands in Admin after updating the app.
- **Edit name** (Admin → Participants) corrects a participant's Discord name, for example a web signup who has since renamed. The change also updates their matches and tracking info, before or after the draw.

---

## 🧪 Testing & Verification

Run unit, integration, and E2E verification test suite:
```bash
npm test
```

Build production bundle:
```bash
npm run build
```
