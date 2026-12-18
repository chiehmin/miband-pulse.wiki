# 系统架构与自建部署指南

> [English](Architecture-and-Self-Hosting) · [繁體中文](Architecture-and-Self-Hosting-zh-TW) · **简体中文**

本页说明 MiBand Pulse 的整体架构、Docker／Node.js 自建教程、iPhone Safari PWA 安装、家庭多账号管理、iOS 快捷指令写入 Apple Health HRV、环境变量列表，以及本地开发／编译指令。

---

## 系统架构总览

MiBand Pulse 在两种部署模式中共用同一套 TypeScript 生理算法核心（`@miband-pulse/core`）与 React 19 界面（`@miband-pulse/web`）：

```mermaid
flowchart LR
    Band["小米手环\n(如小米手环 11)"] -->|蓝牙| MiApp["官方小米运动健康 App"]
    MiApp -->|上传| MiCloud["小米健康云端\n(*.hlth.io.mi.com)"]

    subgraph Mobile["模式一：独立手机 App（零服务器）"]
        CapApp["Android APK / iOS IPA\n@miband-pulse/core + 本地 SQLite\nKeystore / Keychain 凭证加密"]
    end

    subgraph Server["模式二：自建服务器（Docker / Node.js）"]
        Backend["Hono API + 后台自动定时同步\n@miband-pulse/core + SQLite (AES-256-GCM)\n内置静态 PWA (:3000)"]
    end

    CapApp <-->|"原生 HTTPS 直连"| MiCloud
    Backend <-->|"HTTPS"| MiCloud
    PWA["浏览器 / iPhone PWA\n+ 家庭多账号"] <-->|"HTTP / HTTPS"| Backend
    Shortcuts["可选：iOS 快捷指令\nApple Health HRV"] -.->|"GET /api/export/hrv"| Backend
```

### 部署模式对比

| 模式 | 最适合对象 | 数据存放与安全性 | 特色亮点 |
|---|---|---|---|
| **独立手机 App（推荐）** | 没有 NAS／主机的 Android 与 iOS 个人用户 | 手机本地 **SQLite** + **Android Keystore (AES-256-GCM) / iOS 仅限本地 Keychain**（排除云端备份） | APK 直装与 AltStore 软件源、下拉刷新同步、左右滑动切日期、自动检查新版 |
| **自建服务器（可选）** | NAS／树莓派／家用主机、**免续签 iPhone PWA** 与 **家庭共用** | 自建主机 **SQLite**（`AES-256-GCM` 凭证加密） | 24 小时后台自动同步、家庭多账号隔离、可选密码锁、iOS 快捷指令写入 Apple Health HRV |

### 性能与存储架构设计

- **SQLite Schema v3 与零临时排序查询**：服务器端与手机端 SQLite 均采用 `(date, ts / start_ts)` 复合索引与 `(date, steps / calories)` 覆盖索引，彻底消除区间查询的 `TEMP B-TREE` 排序；60 天趋势中的 SpO₂ 汇总改为单次区间查询＋内存二分查找。手机冷启动在版本号一致时跳过重复 DDL，并通过兼容 Android SQLCipher 的查询接口安全设置 `WAL` 与 `busy_timeout = 5000`。
- **HTTP 压缩缓存与前端按需加载**：Hono 服务器启用 gzip/brotli 压缩、哈希静态文件长效缓存、每用户 LRU 计算缓存与 weak `ETag`／`304` 响应；React 前端将 `TrendsView`、`SettingsView`、`UnlockScreen` 以 `React.lazy()` 拆包，搭配每用户 SWR 缓存、`AbortController` 与后台自动暂停的轻量 `GET /api/mi/status` 轮询。
- **原生 HTTPS 直连（`MiHttpPlugin`）**：手机端仅直连白名单内的小米官方域名，iOS 采用 `URLSessionDataDelegate` 流式 16 MiB 上限与总超时计时器，Android 启用 OkHttp 连接池，并以语言无关前缀确保网络超时重试正确生效。

---

## 使用 Docker / Docker Compose 自建

多架构镜像（支持 `linux/amd64` 与 `linux/arm64`）适用于 Linux、macOS、群晖 Synology NAS、威联通 QNAP 与树莓派：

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
      - TZ=Asia/Shanghai
      - PORT=3000
      - DATA_DIR=/app/data
      # 若面向公网开放连接，建议设置强密码
      - API_AUTH_PASSWORD=
      - SYNC_INTERVAL_MINUTES=60
    volumes:
      - ./data:/app/data
```

启动服务：

```bash
docker compose up -d
```

打开浏览器访问 **`http://localhost:3000`**（或 `http://<你的主机IP>:3000`），进入 **「设置」** 绑定小米账号即可。

> **群晖 Synology NAS（Container Manager）用户：** 在 `docker/` 下创建 `miband-pulse/data` 文件夹，用上方 Compose 内容新建「项目」启动后，可直接走 **Tailscale** 连接，或前往 **控制面板 → 登录门户 → 高级 → 反向代理服务器** 配置 HTTPS 从外网访问。

---

## 本地直接用 Node.js 运行（免 Docker）

需要 **Node.js `22.13+` 或 `24 LTS`**（macOS / Linux / Windows 均可）：

```bash
git clone https://github.com/chiehmin/miband-pulse.git
cd miband-pulse
cp .env.example .env
npm install
npm run build
npm start
```

打开浏览器访问 **`http://localhost:3000`**。

---

## 在 iPhone 上将自建版安装为 Safari PWA

与免费 Apple ID 侧载每 7 天需续签一次不同，**通过 Safari 添加到主屏幕的 PWA 永久有效、免续签**：

1. 若需在外网访问回家，建议将端口 `3000` 通过 **HTTPS** 暴露（Tailscale Serve、Cloudflare Tunnel、Caddy、Nginx 或群晖反向代理），并在 `.env` / Compose 中设置 `API_AUTH_PASSWORD`。
2. 用 **iPhone Safari** 打开你自己的服务器网址。
3. 点击底部 **分享按钮 → 添加到主屏幕**（`MiBand Pulse`）。
4. 若设置了密码，打开图标后输入密码解锁即可；内网 / Tailscale 未设密码时会直接进入仪表板。

---

## 多用户／家庭成员支持

只需运行一台服务器或一个 Docker 容器，全家人都能在同一个网址使用，每个人的小米账号、生理基线、运动记录、同步计划与快捷指令导出 Token 都完全独立隔离：

1. 用管理员账号进入 **「设置 → 家庭成员与多账号」**，点击 **「新增成员」** 填写显示名称、登录账号（英文/数字）、密码与角色。
2. 家人只需在手机浏览器打开同一个网址、输入各自的账号和密码登录（账号栏留空默认登录 `admin`），即可绑定自己的小米运动健康账号与手环。
3. 若服务器未启用密码锁，顶部右上角会出现成员切换菜单，可直接在界面切换不同家人查看。
4. 原有的单人版 SQLite 数据库会在启动时**自动无痛升级**，所有历史数据与小米登录凭证完整保留在默认 `admin` 账号下。

---

## 可选：用 iOS 内置「快捷指令」将 HRV 写入 Apple Health

使用自建服务器模式时，可将小米手环夜间测得的 HRV 自动写入 iPhone 健康 App：

1. 前往 **「设置 → iOS Shortcuts → Apple Health」** 复制你的 **个人 Shortcuts Bearer Token**（或在 `.env` 中设置默认管理员使用的 `API_ACCESS_TOKEN`）。
2. 在 iPhone 内置「**快捷指令**」中创建自动化：每天早上调用 `GET https://你的服务器/api/export/hrv?days=3`（请求头携带 `Authorization: Bearer <你的 TOKEN>`）。
3. 用循环把返回的 `hrvMs`（单位 `ms`）与 `isoTime` 接入苹果原生的「**记录健康样本 → 心率变异性**」即可。

---

## 环境变量一览

| 变量名称 | 默认值 | 说明 |
|---|---|---|
| `PORT` | `3000` | HTTP 服务监听端口 |
| `HOST` | `0.0.0.0` | 绑定网络接口 |
| `DATA_DIR` | `./data` | 数据库（`miband-pulse.db`）与密钥文件（`.secret`）存储目录 |
| `TZ` | `Asia/Taipei` | 统计每日睡眠、静息心率与步数使用的 IANA 时区（中国大陆建议设为 `Asia/Shanghai`） |
| `API_AUTH_PASSWORD` | *（空）* | 设置后即启用密码锁，前端解锁后会签发 30 天 HMAC Bearer Token |
| `API_ACCESS_TOKEN` | *（空）* | 可选的固定长效 Bearer Token（适合给 iOS 快捷指令或直接粘贴解锁） |
| `APP_SECRET` | *（自动生成）* | 32-byte 加密与签名密钥（留空时自动生成并写入 `${DATA_DIR}/.secret`） |
| `SYNC_INTERVAL_MINUTES` | `60` | 后台自动同步间隔分钟数（设 `0` 关闭） |
| `CORS_ORIGIN` | *（空）* | 跨域允许列表（默认留空仅允许同源；有跨站 API 需求时再填入逗号分隔的源地址） |
| `TRUST_PROXY` | `0` | 仅在可信反向代理后方设为 `1`，让登录限流正确采用 `X-Forwarded-For` |

---

## 本地开发与移动端编译指令

### Monorepo 常用指令

```bash
npm run dev           # 同时启动后端 API (:3000) 与 Vite 前端 (:5173) 热重载
npm run dev:mobile    # 在浏览器预览独立手机版界面 (:5174)
npm test              # 运行 Vitest 单元与集成测试（core / server / web / mobile / scripts）
npm run typecheck     # 全工作区 TypeScript 类型检查（core / server / web / mobile）
npm run version:check # 确认全工作区、Android 与 iOS 版本号同步
npm run build         # 编译生产版 core、PWA 静态文件与后端程序
npm run build:mobile  # 编译 core 与 Capacitor 手机版前端资源
npm run cap:sync      # 编译手机版并同步至 Android / iOS 原生工程
```

### 本地编译 Android Release APK

```bash
npm install
npm run build:mobile
npm run cap:sync:android -w @miband-pulse/mobile
cd packages/mobile/android && ./gradlew assembleRelease
```

### 本地通过 Xcode 编译 iOS App（macOS）

```bash
npm install
npm run build:mobile
npm run cap:sync:ios -w @miband-pulse/mobile
open packages/mobile/ios/App/App.xcworkspace
```
