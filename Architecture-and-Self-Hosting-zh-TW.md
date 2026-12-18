# 系統架構與自架部署指南

> [English](Architecture-and-Self-Hosting) · **繁體中文** · [简体中文](Architecture-and-Self-Hosting-zh-CN)

本頁說明 MiBand Pulse 的整體架構、Docker／Node.js 自架教學、iPhone Safari PWA 安裝、家庭多帳號管理、iOS 捷徑寫入 Apple Health HRV、環境變數列表，以及本機開發／編譯指令。

---

## 系統架構總覽

MiBand Pulse 在兩種部署模式中共用同一套 TypeScript 生理演算法核心（`@miband-pulse/core`）與 React 19 介面（`@miband-pulse/web`）：

```mermaid
flowchart LR
    Band["小米手環\n(如小米手環 11)"] -->|藍牙| MiApp["官方 Mi Fitness App"]
    MiApp -->|上傳| MiCloud["小米健康雲端\n(*.hlth.io.mi.com)"]

    subgraph Mobile["模式一：獨立手機 App（零伺服器）"]
        CapApp["Android APK / iOS IPA\n@miband-pulse/core + 本機 SQLite\nKeystore / Keychain 憑證加密"]
    end

    subgraph Server["模式二：自架伺服器（Docker / Node.js）"]
        Backend["Hono API + 背景自動排程\n@miband-pulse/core + SQLite (AES-256-GCM)\n內建靜態 PWA (:3000)"]
    end

    CapApp <-->|"原生 HTTPS 直連"| MiCloud
    Backend <-->|"HTTPS"| MiCloud
    PWA["瀏覽器 / iPhone PWA\n+ 家庭多帳號"] <-->|"HTTP / HTTPS"| Backend
    Shortcuts["選配：iOS 捷徑\nApple Health HRV"] -.->|"GET /api/export/hrv"| Backend
```

### 部署模式比較

| 模式 | 最適合對象 | 資料存放與安全性 | 特色亮點 |
|---|---|---|---|
| **獨立手機 App（推薦）** | 沒有 NAS／主機的 Android 與 iOS 個人使用者 | 手機本機 **SQLite** + **Android Keystore (AES-256-GCM) / iOS 僅限本機 Keychain**（排除雲端備份） | APK 直裝與 AltStore 軟體源、下拉更新同步、左右滑切日期、自動檢查新版 |
| **自架伺服器（選配）** | NAS／樹莓派／家用主機、**免續簽 iPhone PWA** 與 **家庭共用** | 自架主機 **SQLite**（`AES-256-GCM` 憑證加密） | 24 小時背景自動同步、家庭多帳號隔離、選配密碼鎖、iOS 捷徑寫入 Apple Health HRV |

### 效能與儲存架構設計

- **SQLite Schema v3 與零暫存排序查詢**：伺服器端與手機端 SQLite 皆採用 `(date, ts / start_ts)` 複合索引與 `(date, steps / calories)` 覆蓋索引，徹底消除區間查詢的 `TEMP B-TREE` 排序；60 天趨勢中的 SpO₂ 彙整改為單次區間查詢＋記憶體二分搜尋。手機冷啟動在版本號一致時跳過重複 DDL，並透過相容 Android SQLCipher 的查詢介面安全設定 `WAL` 與 `busy_timeout = 5000`。
- **HTTP 壓縮快取與前端按需載入**：Hono 伺服器啟用 gzip/brotli 壓縮、雜湊靜態檔長效快取、每使用者 LRU 計算快取與 weak `ETag`／`304` 回應；React 前端將 `TrendsView`、`SettingsView`、`UnlockScreen` 以 `React.lazy()` 拆包，搭配每使用者 SWR 快取、`AbortController` 與背景自動暫停的輕量 `GET /api/mi/status` 輪詢。
- **原生 HTTPS 直連（`MiHttpPlugin`）**：手機端僅直連白名單內的小米官方網域，iOS 採用 `URLSessionDataDelegate` 串流 16 MiB 上限與總逾時計時器，Android 啟用 OkHttp 連線池，並以語系無關前綴確保網路逾時重試正確生效。

---

## 使用 Docker / Docker Compose 自架

多架構映像（支援 `linux/amd64` 與 `linux/arm64`）適用於 Linux、macOS、Synology NAS、QNAP 與樹莓派：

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
      # 若有對外網開放連線，建議設定強密碼
      - API_AUTH_PASSWORD=
      - SYNC_INTERVAL_MINUTES=60
    volumes:
      - ./data:/app/data
```

啟動服務：

```bash
docker compose up -d
```

打開瀏覽器前往 **`http://localhost:3000`**（或 `http://<你的主機IP>:3000`），進入 **「設定」** 連結小米帳號即可。

> **Synology NAS（Container Manager）使用者：** 在 `docker/` 下建立 `miband-pulse/data` 資料夾，用上方 Compose 內容新增「專案」啟動後，可直接走 **Tailscale** 連線，或到 **控制台 → 登入入口網站 → 進階 → 反向代理伺服器** 設定 HTTPS 從外網連回。

---

## 本機直接以 Node.js 執行（免 Docker）

需要 **Node.js `22.13+` 或 `24 LTS`**（macOS / Linux / Windows 皆可）：

```bash
git clone https://github.com/chiehmin/miband-pulse.git
cd miband-pulse
cp .env.example .env
npm install
npm run build
npm start
```

打開瀏覽器前往 **`http://localhost:3000`**。

---

## 在 iPhone 將自架版安裝為 Safari PWA

與免費 Apple ID 側載每 7 天需續簽一次不同，**透過 Safari 加入主畫面的 PWA 永久有效、免續簽**：

1. 若要在外面連回家，建議將 port `3000` 透過 **HTTPS** 開放（Tailscale Serve、Cloudflare Tunnel、Caddy、Nginx 或 Synology 反向代理），並於 `.env` / Compose 設定 `API_AUTH_PASSWORD`。
2. 用 **iPhone Safari** 打開你自己的伺服器網址。
3. 點底部 **分享按鈕 → 加入主畫面**（`MiBand Pulse`）。
4. 若有設定密碼，打開圖示後輸入密碼解鎖即可；內網 / Tailscale 未設密碼時會直接進入儀表板。

---

## 多使用者／家庭成員支援

只需要跑一台伺服器或一個 Docker 容器，全家人都能在同一個網址使用，每個人的小米帳號、生理基準線、運動紀錄、同步排程與捷徑匯出 Token 都完全獨立隔離：

1. 用管理員帳號進入 **「設定 → 家庭成員與多帳號」**，點擊 **「新增成員」** 填入顯示名稱、登入帳號（英文/數字）、密碼與角色。
2. 家人只需在手機瀏覽器打開同一個網址、輸入各自的帳號與密碼登入（帳號欄留白預設登入 `admin`），即可連結自己的小米運動健康帳號與手環。
3. 若伺服器未啟用密碼鎖，頂部右上角會出現成員切換選單，可直接在介面切換不同家人檢視。
4. 既有的單人版 SQLite 資料庫會在啟動時**自動無痛升級**，所有歷史數據與小米登入憑證完整保留在預設 `admin` 帳號底下。

---

## 選配：用 iOS 內建「捷徑」將 HRV 寫入 Apple Health

使用自架伺服器模式時，可把小米手環夜間測量到的 HRV 自動寫入 iPhone 健康 App：

1. 到 **「設定 → iOS Shortcuts → Apple Health」** 複製你的 **個人 Shortcuts Bearer Token**（或於 `.env` 設定預設管理員用的 `API_ACCESS_TOKEN`）。
2. 在 iPhone 內建「**捷徑**」建立自動化：每天早上呼叫 `GET https://你的伺服器/api/export/hrv?days=3`（Header 帶 `Authorization: Bearer <你的 TOKEN>`）。
3. 用迴圈把回傳的 `hrvMs`（單位 `ms`）與 `isoTime` 接進蘋果原生的「**記錄健康樣本 → 心率變異性**」即可。

---

## 環境變數一覽

| 變數名稱 | 預設值 | 說明 |
|---|---|---|
| `PORT` | `3000` | HTTP 服務監聽埠號 |
| `HOST` | `0.0.0.0` | 綁定網路介面 |
| `DATA_DIR` | `./data` | 資料庫（`miband-pulse.db`）與金鑰檔（`.secret`）儲存目錄 |
| `TZ` | `Asia/Taipei` | 統計每日睡眠、靜息心率與步數使用的 IANA 時區 |
| `API_AUTH_PASSWORD` | *（空）* | 設定後即啟用密碼鎖，前端解鎖會換發 30 天 HMAC Bearer Token |
| `API_ACCESS_TOKEN` | *（空）* | 選配的固定長效 Bearer Token（適合給 iOS 捷徑或直接貼入解鎖） |
| `APP_SECRET` | *（自動產生）* | 32-byte 加密與簽章金鑰（留空時自動產生並寫入 `${DATA_DIR}/.secret`） |
| `SYNC_INTERVAL_MINUTES` | `60` | 背景自動同步間隔分鐘數（設 `0` 關閉） |
| `CORS_ORIGIN` | *（空）* | 跨來源允許清單（預設留空僅允許同源；有跨站 API 需求時再填入逗號分隔來源） |
| `TRUST_PROXY` | `0` | 僅在可信反向代理後方設為 `1`，讓登入限流正確採用 `X-Forwarded-For` |

---

## 本機開發與行動端編譯指令

### Monorepo 常用指令

```bash
npm run dev           # 同時啟動後端 API (:3000) 與 Vite 前端 (:5173) 熱重載
npm run dev:mobile    # 於瀏覽器預覽獨立手機版介面 (:5174)
npm test              # 執行 Vitest 單元與整合測試（core / server / web / mobile / scripts）
npm run typecheck     # 全工作區 TypeScript 型別檢查（core / server / web / mobile）
npm run version:check # 確認全工作區、Android 與 iOS 版號同步
npm run build         # 編譯正式版 core、PWA 靜態檔與後端程式
npm run build:mobile  # 編譯 core 與 Capacitor 手機版前端資源
npm run cap:sync      # 編譯手機版並同步至 Android / iOS 原生專案
```

### 本機編譯 Android Release APK

```bash
npm install
npm run build:mobile
npm run cap:sync:android -w @miband-pulse/mobile
cd packages/mobile/android && ./gradlew assembleRelease
```

### 本機透過 Xcode 編譯 iOS App（macOS）

```bash
npm install
npm run build:mobile
npm run cap:sync:ios -w @miband-pulse/mobile
open packages/mobile/ios/App/App.xcworkspace
```
