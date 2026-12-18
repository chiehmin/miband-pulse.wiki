# System Architecture & Self-Hosting Guide

> **English** · [繁體中文](Architecture-and-Self-Hosting-zh-TW) · [简体中文](Architecture-and-Self-Hosting-zh-CN)

This guide covers MiBand Pulse's system architecture, Docker / Node.js self-hosting, iPhone Safari PWA installation, Family Multi-User accounts, iOS Shortcuts → Apple Health HRV integration, Environment Variables, and local development/build commands.

---

## Architecture Overview

MiBand Pulse shares one pure TypeScript physiology engine (`@miband-pulse/core`) and React 19 UI (`@miband-pulse/web`) across two deployment modes:

```mermaid
flowchart LR
    Band["Xiaomi Mi Band\n(e.g. Mi Band 11)"] -->|Bluetooth| MiApp["Mi Fitness App"]
    MiApp -->|Sync| MiCloud["Mi Health Cloud\n(*.hlth.io.mi.com)"]

    subgraph Mobile["Mode 1: Standalone Mobile App (Zero Server)"]
        CapApp["Android APK / iOS IPA\n@miband-pulse/core + On-Device SQLite\nKeystore / Keychain"]
    end

    subgraph Server["Mode 2: Self-Hosted Server (Docker / Node.js)"]
        Backend["Hono API + Auto-Sync Scheduler\n@miband-pulse/core + SQLite (AES-256-GCM)\nBuilt-in Static PWA (:3000)"]
    end

    CapApp <-->|"Direct Native HTTPS"| MiCloud
    Backend <-->|"HTTPS"| MiCloud
    PWA["Browser / iPhone PWA\n+ Family Multi-User"] <-->|"HTTP / HTTPS"| Backend
    Shortcuts["Optional: iOS Shortcuts\nApple Health HRV"] -.->|"GET /api/export/hrv"| Backend
```

### Deployment Mode Comparison

| Mode | Best For | Storage & Security | Highlights |
|---|---|---|---|
| **Standalone Mobile App** | Individual Android / iOS users with **no server or NAS** | On-device **SQLite** + **Android Keystore (AES-256-GCM) / iOS Keychain** (excluded from cloud backups) | Direct APK & AltStore IPA install, pull-to-refresh, swipe-between-days, automatic update alerts |
| **Self-Hosted Server** | NAS / Raspberry Pi / Home Lab, **iPhone Safari PWA** (never expires) & **Family Multi-User** | Host **SQLite** with `AES-256-GCM` credential encryption | 24/7 background sync scheduler, isolated family accounts, optional password lock, iOS Shortcuts → Apple Health HRV export |

### Performance & Storage Architecture

- **SQLite Schema v3 & Zero-Sort Query Plans:** Both server and mobile SQLite databases use composite `(date, ts / start_ts)` indexes and covering `(date, steps / calories)` indexes to eliminate temporary B-tree sorts on range queries, plus single-query SpO₂ range fetches with binary search across 60-day trends. On mobile cold boot, DDL statements are skipped once `schema_version` is current, and `PRAGMA journal_mode = WAL` / `PRAGMA busy_timeout = 5000` run safely via row-returning queries.
- **Server HTTP Caching & Frontend Code-Splitting:** The Hono server enables gzip/brotli compression, immutable `Cache-Control` for hashed assets, per-user LRU dashboard/trends caching, and weak `ETag` / `304` responses. The React PWA code-splits `TrendsView`, `SettingsView`, and `UnlockScreen` via `React.lazy()`, uses per-user SWR caching + `AbortController`, and polls lightweight `GET /api/mi/status` (pausing automatically in background tabs).
- **Direct Native Networking (`MiHttpPlugin`):** Mobile apps connect directly to allowlisted Xiaomi HTTPS endpoints with 16 MiB streaming response guards and deadline timers on iOS (`URLSessionDataDelegate`), OkHttp connection pooling on Android, and locale-independent retry classification.

---

## Self-Hosted with Docker / Docker Compose

Supports `linux/amd64` and `linux/arm64` out of the box (Linux, macOS, Synology NAS, QNAP, Raspberry Pi).

```yaml
services:
  miband-pulse:
    image: ghcr.io/chiehmin/miband-pulse:latest
    pull_policy: always
    container_name: miband-pulse
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - TZ=Asia/Taipei
      - PORT=3000
      - DATA_DIR=/app/data
      # Optional: set a strong password if exposing outside your LAN
      - API_AUTH_PASSWORD=
      - SYNC_INTERVAL_MINUTES=60
    volumes:
      - ./data:/app/data
```

Start the container:

```bash
docker compose up -d
```

Open **`http://localhost:3000`** (or `http://<your-server-ip>:3000`) and link your Xiaomi account in **Settings**.

> **Synology Container Manager users:** Create a `docker/miband-pulse/data` folder, create a **Project** with the Compose file above, and access privately via **Tailscale** or expose HTTPS through **Control Panel → Login Portal → Reverse Proxy**.

---

## Run Directly with Node.js (No Docker)

Requires **Node.js `22.13+` or `24 LTS`** on macOS, Linux, or Windows:

```bash
git clone https://github.com/chiehmin/miband-pulse.git
cd miband-pulse
cp .env.example .env
npm install
npm run build
npm start
```

Open **`http://localhost:3000`** in your browser.

---

## Install Self-Hosted Mode on iPhone as a PWA

Unlike sideloaded iOS IPAs, a self-hosted **Safari PWA never requires a 7-day refresh**:

1. If accessing from outside your home network, put port `3000` behind **HTTPS** (Tailscale Serve, Cloudflare Tunnel, Caddy, Nginx, or Synology Reverse Proxy) and set `API_AUTH_PASSWORD` in `.env` / Compose.
2. Open your own server URL in **iPhone Safari**.
3. Tap **Share → Add to Home Screen** (`MiBand Pulse`).
4. If `API_AUTH_PASSWORD` is set, unlock once with your password (passwordless LAN/Tailscale setups open straight into the dashboard).

---

## Multi-User / Family Support

Share a single server container with family members — everyone keeps completely isolated Mi Fitness credentials, physiology baselines, sync schedules, and Shortcuts export tokens:

1. Open **Settings → Family Members** (visible to admin accounts) and click **Add Member** (`Display Name`, `Username`, `Password`, `Role`).
2. Family members open the same server URL on their phone, enter their `username` and `password` (leaving username blank defaults to `admin`), and link their own Xiaomi account & Mi Band.
3. On passwordless local/Tailscale setups, an active-member dropdown appears right in the header so household members can switch profiles directly.
4. Existing single-user SQLite databases are **migrated automatically** on startup into the default `admin` account with zero data loss.

---

## Optional: Sync HRV to Apple Health via iOS Shortcuts

When running Self-Hosted Mode, you can mirror overnight Mi Band HRV into Apple Health on iOS:

1. Open **Settings → iOS Shortcuts → Apple Health** to copy your **Personal Shortcuts Bearer Token** (or set `API_ACCESS_TOKEN` in `.env` for the default admin).
2. In Apple's built-in **Shortcuts** app, create an automation that calls `GET https://your-server/api/export/hrv?days=3` with header `Authorization: Bearer <YOUR_TOKEN>`.
3. Loop over `samples` and pass each `hrvMs` (`ms`) + `isoTime` into Apple's native **Log Health Sample → Heart Rate Variability** action.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | HTTP server port |
| `HOST` | `0.0.0.0` | Bind address |
| `DATA_DIR` | `./data` | Directory for `miband-pulse.db` and `.secret` |
| `TZ` | `Asia/Taipei` | IANA timezone used to bucket daily sleep, RHR, and steps |
| `API_AUTH_PASSWORD` | *(empty)* | Optional password to lock the web UI & mint 30-day Bearer session tokens |
| `API_ACCESS_TOKEN` | *(empty)* | Optional static Bearer token (for iOS Shortcuts or direct token unlock) |
| `APP_SECRET` | *(auto)* | 32-byte secret for AES-256-GCM + HMAC signing (auto-generated in `${DATA_DIR}/.secret` if omitted) |
| `SYNC_INTERVAL_MINUTES` | `60` | Background sync interval (`0` disables auto-sync) |
| `CORS_ORIGIN` | *(empty)* | Cross-origin allowlist (empty = same-origin only; comma-separated origins if exposing API cross-origin) |
| `TRUST_PROXY` | `0` | Set to `1` only behind a trusted reverse proxy so rate-limiting uses `X-Forwarded-For` safely |

---

## Local Development & Mobile Builds

### Monorepo Commands

```bash
npm run dev          # Run Hono API (:3000) + Vite React PWA (:5173) concurrently
npm run dev:mobile   # Preview standalone mobile wrapper in browser (:5174)
npm test             # Run Vitest unit & integration suites (core, server, web, mobile, scripts)
npm run typecheck    # TypeScript check across core, server, web & mobile
npm run version:check # Verify workspace, Android & iOS version sync
npm run build        # Production build for core, web PWA & Node.js server
npm run build:mobile # Production build for core + Capacitor mobile web bundle
npm run cap:sync     # Build mobile bundle and sync Android & iOS native projects
```

### Building Android APK Locally

```bash
npm install
npm run build:mobile
npm run cap:sync:android -w @miband-pulse/mobile
cd packages/mobile/android && ./gradlew assembleRelease
```

### Building iOS App on macOS (Xcode + CocoaPods)

```bash
npm install
npm run build:mobile
npm run cap:sync:ios -w @miband-pulse/mobile
open packages/mobile/ios/App/App.xcworkspace
```
