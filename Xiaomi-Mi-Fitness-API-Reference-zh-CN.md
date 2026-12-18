# 小米运动健康（Mi Fitness）API 与登录协议完整参考手册

> **Language:** [English](Xiaomi-Mi-Fitness-API-Reference) · [繁體中文](Xiaomi-Mi-Fitness-API-Reference-zh-TW) · **简体中文**
>
> **适用对象：** 未来负责开发新功能、扩展数据流或排查登录／同步问题的开发者与 AI Coding Agent。
> **数据验证基础：** 本文件整理自 `packages/core/src/miclient/` 实现、自动化测试向量，以及对真实小米云端（`sg.hlth.io.mi.com` / Xiaomi Smart Band 11）执行只读 schema 探测后的实测结果。

---

## 目录

- [1. 总览、源码地图与隐私安全红线](#1-总览源码地图与隐私安全红线)
- [2. 区域分片（Regional Shards）与自动探测](#2-区域分片regional-shards与自动探测)
- [3. 小米账号（Xiaomi Passport）完整登录、OTP 与续期流程](#3-小米账号xiaomi-passport完整登录otp-与续期流程)
- [4. 云端加密通信与签名协议（hlth.io.mi.com）](#4-云端加密通信与签名协议hlthiomicom)
- [5. 云端 API 端点规格总览](#5-云端-api-端点规格总览)
- [6. 健康数据 Key 与字段格式（已使用 vs 未使用完整盘点）](#6-健康数据-key-与字段格式已使用-vs-未使用完整盘点)
- [7. 运动记录（Sport Records）字段格式](#7-运动记录sport-records字段格式)
- [8. 设备来源列表（Source List）与型号解析](#8-设备来源列表source-list与型号解析)
- [9. 同步引擎策略与 Agent 排错速查表](#9-同步引擎策略与-agent-排错速查表)

---

## 1. 总览、源码地图与隐私安全红线

### 核心源码位置

| 文件 | 职责 |
| --- | --- |
| `packages/core/src/miclient/auth.ts` | Xiaomi Passport 密码登录、图形验证码、双通道 OTP（Email / SMS）、STS 换 token、`refreshSession`、`discoverRegion`、`SimpleCookieJar` |
| `packages/core/src/miclient/crypto.ts` | 纯 JS（零 Node 专属依赖）实现：MD5、SHA-1、SHA-256、Skipped-RC4（跳过前 1024 bytes）、`buildEncryptedRequest`、`decryptMiResponseText`、`computeClientSign` |
| `packages/core/src/miclient/client.ts` | `MiDataClient`：并发排队（≤ 6）、HTTP 429/5xx 指数退避 + `Retry-After`、加密 POST、分页／时间分块拉取 |
| `packages/core/src/miclient/http.ts` | 可替换 `MiHttpTransport` 抽象接口、RFC-6265 `splitSetCookieHeaders`、Node/Browser `fetchHttpTransport` |
| `packages/core/src/miclient/parsers.ts` | 各数据流解析、手机镜像（`sid`）过滤、重复睡眠／运动聚类合并、时区标准化、设备型号清洗 |
| `packages/core/src/miclient/deviceModels.ts` | 官方型号代号（如 `miwear.watch.q66gln`）对应市售名称对照表与系列前缀规则 |
| `packages/core/src/miclient/types.ts` | `MiCredentials`、所有数据结构类型、区域代码映射（`normalizeMiRegion`、`miHealthHost`） |
| `packages/core/src/sync/engine.ts` | 增量／全量同步窗口计算、关键流 vs 非关键流容错、自动 `passToken` 刷新与区域切换 |
| `packages/mobile/src/native/capacitorHttpTransport.ts` | Android / iOS 原生 `MiHttp` Capacitor 插件桥接 |

### 为什么手机版必须使用原生 `MiHttp` 插件（而非直接用 WebView `fetch`）

1. **绕过 WebView CORS 限制**（直连 `account.xiaomi.com` 与 `*.hlth.io.mi.com`）。
2. **保留原始文本与 64-bit 整数 `nonce`**：小米返回 `&&&START&&&{...}` 且含超过 `Number.MAX_SAFE_INTEGER` 的 64-bit `nonce`，绝不能被中间层自动 `JSON.parse`。
3. **精确控制 `redirect: 'manual'` 与独立 `SimpleCookieJar`**：必须逐跳提取 `Location`、`Set-Cookie` 与 `extension-pragma` 请求头，避免系统 WebView Cookie 污染。

### 隐私与安全红线（所有 Agent 必守）

- **绝不记录、打印或回传机密与个人信息**：`passToken`、`serviceToken`、`ssecurity`、`userId`、`cUserId`、密码、邮箱、手机号、设备 `did`、`sn`、`mac`、`random_mac`、`beaconkey`、`encrypt_key`、`irq_key`、`token`、`alias`（用户自定义设备名称）、GPS 坐标。
- **公开型号白名单**：所有匿名遥测用的手环型号必须经过 `sanitizeDeviceModel()`（仅允许 `[a-z]...` 三段公开代号如 `miwear.watch.q66gln`，并排除虚拟手机来源）。
- **绝不直接修改 `data/`**：排查真实数据时，一律复制到仓库外的临时目录以只读模式操作，结束后立即删除。

---

## 2. 区域分片（Regional Shards）与自动探测

小米运动健康按数据中心分成 **6 个区域分片**：

| Region Code | Health API Host | 覆盖常见国家／地区（`normalizeMiRegion`） |
| --- | --- | --- |
| `cn` | `hlth.io.mi.com` | 中国大陆（`cn`） |
| `sg` | `sg.hlth.io.mi.com` | 台湾（`tw`）、香港（`hk`）、澳门（`mo`）、新加坡（`sg`）、日本（`jp`）、韩国（`kr`）、东南亚、澳新（默认 fallback） |
| `us` | `us.hlth.io.mi.com` | 美国（`us`）、加拿大（`ca`）、墨西哥（`mx`）、巴西（`br`） |
| `de` | `de.hlth.io.mi.com` | 欧洲各国（`de`, `gb`/`uk`, `fr`, `es`, `it`, `nl`, `pl`, `se` 等） |
| `ru` | `ru.hlth.io.mi.com` | 俄罗斯（`ru`） |
| `i2` | `i2.hlth.io.mi.com` | 印度（`in` / `i2`） |

### 区域判断与常见坑

1. **STS URL 参数优先级（`extractRegionFromUrl`）**：
   - 优先读取 `p_idc`（实际数据中心，如 `Singapore` → `sg`、`China` → `cn`、`Germany`/`Europe` → `de`、`Russia` → `ru`、`India` → `i2`、`US`/`Oregon` → `us`）。
   - 其次才读取 `p_ur`（账号注册国家），最后看 hostname。
2. **重要注意点**：许多海外／港澳台用户的账号注册地区仍是 `cn`（且 `cn` 分片可能还留有几年前的旧数据），但当前手环的实时数据都在 `sg`。
3. **并行探测机制（`discoverRegion`）**：
   - 同时对全部 6 个分片调用 `fetchLatest(['sleep', 'heart_rate', 'steps'], 3)`，单分片超时设为 `5s`。
   - 一旦有分片命中「7 天内新鲜数据」，开启 `1s` 宽限期（`freshGraceMs`）让其他快速分片回报，最后取 `maxTime` **最新** 的分片。
   - 若所有分片均无数据或超时，**绝不随意切到空分片**，保留原 `loginRegion`。
   - **性能注意**：日常 `refreshSession` 换 token 时直接沿用已知 `region`，仅在「全量同步返回 0 条近期数据」时才重新触发 `discoverRegion`。

---

## 3. 小米账号（Xiaomi Passport）完整登录、OTP 与续期流程

### 共用常量与格式

- **Service ID (`sid`)**：`miothealth`
- **STS Callback**：`https://sts-hlth.io.mi.com/healthapp/sts`
- **Passport Domain**：`https://account.xiaomi.com`
- **User-Agent**：
  ```text
  APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
  ```
- **JSON 防劫持前缀**：几乎所有 Passport JSON 响应开头都带有 `&&&START&&&`，解析前必须先以 `stripXiaomiJsonPrefix()` 去除。
- **Device ID**：`wb_` + 12 bytes 随机 hex（如 `wb_a1b2c3d4e5f6a1b2c3d4e5f6`），存放在 `.xiaomi.com` Cookie `deviceId`。

### 登录与 2FA 流程图

```mermaid
sequenceDiagram
    participant App as MiBand Pulse
    participant Pass as account.xiaomi.com
    participant STS as sts-hlth.io.mi.com

    App->>Pass: 1. GET /pass/serviceLogin?sid=miothealth&_json=true
    Pass-->>App: _sign, qs, callback

    App->>Pass: 2. POST /pass/serviceLoginAuth2 (user, hash=MD5_UPPER(pwd), _sign, qs, callback[, captCode])
    alt 直接成功 (code=0, location, ssecurity, nonce)
        App->>STS: 4. GET location + &clientSign=...&_userIdNeedEncrypt=true (独立 stsJar)
        STS-->>App: 302 + Set-Cookie: miothealth_serviceToken
    else 需要图形验证码 (code=87001, captchaUrl)
        App->>Pass: GET captchaUrl (记录 header/cookie ick)
        App->>Pass: 重发 Step 2 (带 captCode 与 ick cookie)
    else 需要 2FA OTP (notificationUrl)
        App->>Pass: 3a. GET notificationUrl (跟随最多 6 跳 redirect -> authStart)
        App->>Pass: 3b. GET /identity/list?sid=miothealth&context=... (整个 session 仅调用一次!)
        Pass-->>App: flag (4=Phone / 8=Email), options[], Set-Cookie: identity_session
        App->>Pass: 3c. GET /identity/auth/verify{Phone|Email}?_flag={4|8}&_json=true
        Pass-->>App: maskedPhone / maskedEmail
        App->>Pass: 3d. POST /identity/auth/send{Phone|Email}Ticket (_flag, retry, icode, ick)
        Note over App,Pass: 若返回 code=87001，可自动 fallback 另一通道或拉取图形验证码重发
        App->>Pass: 3e. POST /identity/auth/verify{Phone|Email} (_flag, ticket, trust=true, ick)
        Pass-->>App: code=0, location (/identity/result/check)
        App->>Pass: 3f. 跟随 location -> /pass/serviceLoginAuth2/end
        Pass-->>App: 302 + Header: extension-pragma={ssecurity} + STS location
        App->>STS: GET STS location -> Set-Cookie: miothealth_serviceToken
    end
```

### 关键实现细节与踩坑记录（必读！）

#### 1. 64-bit `nonce` 精度丢失问题（`extractRawNonce`）
- `/pass/serviceLoginAuth2` 与 `/pass/serviceLogin` 返回的 `nonce` 是 64-bit 有符号整数（例如 `1077953830783154176`），超过 JavaScript `Number.MAX_SAFE_INTEGER`（`9007199254740991`）。
- 若直接用 `JSON.parse()` 后再 `String(obj.nonce)`，尾数会被四舍五入，导致 `clientSign` 校验失败。
- **解法**：永远先从原始文本用正则表达式 `/"nonce"\s*:\s*"?(-?\d+)"?/` 提取原始字符串，再计算：
  ```text
  clientSign = Base64(SHA-1("nonce=" + rawNonceString + "&" + ssecurity))
  ```

#### 2. `SimpleCookieJar` 单值 Auth Cookie 遮蔽问题
- 小米在 redirect 过程中常先在 host-only `account.xiaomi.com` 写入旧的 `identity_session` / `ick` / `step1Token` / `passToken` / `userId` / `cUserId`，下一跳再在 `.xiaomi.com` 写入新值。
- 按 RFC-6265 排序，host-only Cookie 权重高于 domain Cookie，若不清掉旧的 host-only Cookie，就会发送过期值导致 **OTP 验证永远返回 `code 2`**！
- **解法**：对上述 6 个 `SINGLE_VALUED_AUTH_COOKIES`，只要在 `*.xiaomi.com` 收到新值，就通过 `setOverride()`／`ingestSetCookies()` 清除所有 `*.xiaomi.com` 下同名的旧条目；同时若值为空或 `"EXPIRED"`（不区分大小写）或 `Max-Age <= 0`，直接删除。

#### 3. 绝不可重复调用 `/identity/list`（`sessionWarmed` 锁定）
- `warmOtpSession()` 进入 `notificationUrl` 并调用 `/identity/list` 获取 `identity_session` 与可用通道（`flag: 4` 手机短信、`flag: 8` 邮箱）。
- **重要坑点**：若在重发 OTP 或提交验证码前再次调用 `/identity/list`，小米服务器会直接轮换 `identity_session`，导致用户刚刚收到的 6 位验证码立刻作废（返回 `code 2`）。因此每个 `PendingSession` 仅预热一次。

#### 4. 手机号登录与「强制绑定安全邮箱」中转页
- 某些纯手机号注册的账号，`/identity/list` 会返回 `{ code: 0, flag: 0, options: [], retrieveType: "bind", location: ".../identity/set/security/info/strat" }`。
- **解法**：
  - `parseSupportedOtpFlags()` 检测到 `options` 为空且登录账号为手机号格式（或 URL 含 `flag=4`）时，优先走手机 SMS（`[4, 8]`）而非盲试邮箱。
  - OTP 验证通过后若 redirect 落到 `/fe/service/setEmail`、`/pass2/userinfo/start` 或 `/identity/set/security/info`，代表小米强制要求先前往 `account.xiaomi.com` 绑定安全邮箱，此时直接返回明确引导信息而非含糊错误。

#### 5. 发送 OTP 时的图形验证码（`code 87001`）与自动通道兜底
- `POST /identity/auth/sendPhoneTicket` 或 `sendEmailTicket`（特别是 SMS 或重发时）常返回 `{ code: 87001, captchaUrl: "/pass/getCode?icodeType=identity" }`。
- **处理策略**：
  - 首次自动发送时（`allowChannelFallback: true`）：若主通道触发 `87001`，先尝试另一个可用通道（例如 SMS 触发验证码就先改发邮箱）。
  - 若所有通道都需要验证码（或用户主动切换到 SMS）：拉取 `captchaUrl` 图片并保存该响应的 `ick`，待用户输入后携带 `icode` + `ick` cookie 重发。
  - 若通道不可用（如返回 `code 66108`），将该 flag 从 `availableFlags` 移除。
  - 若尚未成功发出任何验证码（`ticketSent === false`），`verifyEmailOtp()` 直接在本地拒绝，避免发送必败请求。

#### 6. 验证 OTP 后的 5 段式凭证换取 Fallback（`verifyEmailOtp`）
小米不同账号类型在验证 `verifyPhone` / `verifyEmail` 成功（`code === 0`）后返回格式不一，因此实现 5 层接力：
- **Attempt 0（最常见）**：跟随 `obj.location`（或 `/identity/result/check`），`stopOnServiceToken = false` 走完到 `/pass/serviceLoginAuth2/end`。
  - **Tips 页面坑点**：`/pass/serviceLoginAuth2/end` 首次 GET 偶尔会返回 HTTP 200 HTML（内含 `Xiaomi Account - Tips`），立即重 GET 同一 URL 一次即会正常返回 `302` + `extension-pragma: {"ssecurity":"..."}` + STS URL！
  - 若 body 内嵌 STS URL 且已拿到 `ssecurity`，也会自动抽取跟进。
- **Attempt 1**：若响应携带 `step1Token` 与 `_sign`/`qs`/`callback`，调用 `POST /pass/loginStep2`（携带 `trust=true`）。
- **Attempt 2**：直接用信任后的 Cookie Jar 调用 `GET /pass/serviceLogin?sid=miothealth&_json=true&...`。
- **Attempt 3**：用 Attempt 2 拿到的新 `_sign`/`qs`/`callback` 重发 `POST /pass/serviceLoginAuth2`。
- **Attempt 4**：若 Cookie Jar 已含 `passToken` 与 `userId`，直接调用 `refreshSession()`。

#### 7. OTP 常见错误码
| Code | 含义 | 建议处理 |
| --- | --- | --- |
| `0` | 成功 | 继续后续换取凭证流程 |
| `70014` | 验证码错误或已过期 | 保留 `PendingSession`，让用户重填或点击重发 |
| `2` | 验证码被拒、限流或 `identity_session` 失效 | 保留 `PendingSession`，引导重发或重新登录 |
| `87001` | 需要先解图形验证码（附 `captchaUrl`） | 拉取图片 + 记录 `ick`，携带 `icode` 重发 |
| `66108` | 该验证通道不可用（未绑定或暂不支持） | 从可用通道列表移除，改用另一通道 |

#### 8. 凭证自动续期（`refreshSession`）
- `serviceToken` 与 `ssecurity` 属短期凭证，过期时会返回 HTTP 401/403 或 `code: 401/403/-1` 或 HTML 登录页。
- 使用长期凭证 `passToken` + `userId` + `deviceId` 设为 `.xiaomi.com` Cookie，发送：
  ```http
  GET https://account.xiaomi.com/pass/serviceLogin?sid=miothealth&_json=true&callback=https%3A%2F%2Fsts-hlth.io.mi.com%2Fhealthapp%2Fsts&d={deviceId}
  ```
- 若响应携带 `re-pass-token` 请求头，须校验 `re-pass-token.toUpperCase() === MD5_UPPER(oldPassToken)` 才接受新的 `passToken`。
- 换回新凭证后保留原有的 `region` 与 `cUserId`，并立刻通过 `onCredentialsRefreshed` 持久化。

---

## 4. 云端加密通信与签名协议（`hlth.io.mi.com`）

所有对 `https://{healthHost}/app/v1/...` 的请求一律为加密的 `POST` 表单。

### Request Headers & Cookies

```http
POST https://sg.hlth.io.mi.com/app/v1/data/get_fitness_data_by_time
Content-Type: application/x-www-form-urlencoded
User-Agent: APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
Cookie: serviceToken=<serviceToken>; cUserId=<cUserId>; PassportDeviceId=<deviceId>; locale=en; auth_key=rwelJuWBFJxmbMKD
```

> 若无 `cUserId`，改送 `userId=<userId>`。固定 `auth_key = rwelJuWBFJxmbMKD`。

### 加密与签名算法（`packages/core/src/miclient/crypto.ts`）

给定请求路径 `path`（例如 `/app/v1/data/get_fitness_data_by_time`）、Base64 编码的 `ssecurity`，与 JSON 字符串 `plaintext = JSON.stringify(payload)`：

1. **生成 12-byte `_nonce`**：
   - 前 8 bytes：密码学随机字节
   - 后 4 bytes：`uint32` Big-Endian 表示的 `Math.floor(nowSec / 60)`（Unix 分钟数）
   - `nonce = Base64(12 bytes)`
2. **计算 `signedNonce`**：
   ```text
   signedNonce = Base64(SHA-256(Base64Decode(ssecurity) || Base64Decode(nonce)))
   ```
3. **Skipped-RC4 算法**：
   - 使用标准 RC4 KSA（密钥为 `Base64Decode(signedNonce)`），初始化后**先丢弃前 1024 bytes keystream**，再对数据进行 XOR。
4. **计算表单字段**：
   ```text
   rc4_hash_plain = Base64(SHA-1("POST&" + path + "&data=" + plaintext + "&" + signedNonce))
   rc4_hash__     = Base64(SkippedRC4(signedNonce, UTF8(rc4_hash_plain)))
   data           = Base64(SkippedRC4(signedNonce, UTF8(plaintext)))
   signature      = Base64(SHA-1("POST&" + path + "&data=" + data + "&rc4_hash__=" + rc4_hash__ + "&" + signedNonce))
   ```
5. **发送 `application/x-www-form-urlencoded` Body**：
   `_nonce`, `data`, `rc4_hash__`, `signature`
6. **响应解密**：
   - 正常加密响应为纯 Base64 字符串：`plaintext = UTF8(SkippedRC4(signedNonce, Base64Decode(responseText.trim())))`，再 `JSON.parse(plaintext)`。

### 响应错误与重试边界条件（`MiDataClient`）

- **HTTP 200 未加密纯 JSON 错误**：部分凭证错误（例如无效 `serviceToken`）会直接以 HTTP 200 返回未加密的 `{"code": ...}`，**不可**盲目丢给 RC4 解密，应先检查 `bodyText.startsWith('{')` 并调用 `checkMiApiCode()`。
- **Session 过期信号**：HTTP `401`/`403`、JSON `code` 为 `401`/`403`/`-1`、消息含 `auth|token|login|expired`，或解密失败且响应为 HTML (`<...`) → 统一抛出 `MiAuthExpiredError`。
- **限流与瞬断重试**：HTTP `408`/`429`/`500`/`502`/`503`/`504`、空响应或网络超时最多重试 3 次（区域探测 `timeoutMs <= 5s` 仅 1 次）；HTTP `429` 会解析 `Retry-After`（秒数或 HTTP Date，上限 10s）并加随机 jitter；同时全局限制最多 `6` 个并发连接。

---

## 5. 云端 API 端点规格总览

所有端点返回解密后的顶层结构均为：
```json
{
  "code": 0,
  "message": "ok",
  "result": { ... }
}
```

### 1. `POST /app/v1/data/get_fitness_data_by_time`
拉取指定时间区间的单一健康数据流（最主要端点）。

- **Request Payload**：
  ```json
  {
    "key": "heart_rate",
    "start_time": 1765000000,
    "end_time": 1765086400,
    "reverse": true,
    "next_key": "optional_pagination_cursor"
  }
  ```
- **Response `result`**：
  ```json
  {
    "data_list": [
      {
        "sid": "900123456",
        "key": "heart_rate",
        "time": 1765086000,
        "zone_offset": 28800,
        "update_time": 1765086060,
        "value": "{\"time\":1765086000,\"bpm\":68,\"type\":0}"
      }
    ],
    "has_more": false,
    "next_key": ""
  }
  ```
- **实测特性与注意点**：
  - 单页上限约 **~2,200 条**，串行翻页每页约 8–10 秒；对高频流（`heart_rate` / `spo2` / `stress` / `steps` / `calories`）改用 `fetchAllByTimeChunked()` 切 1–3 天并发拉取可提速约 4 倍。
  - 小米端 `start_time` 过滤偶尔会切掉边界开头几分钟，因此小时聚合流（`steps`、`calories`）会提前多查 1 小时再滤掉 `< alignedHourlyStartSec` 的 bucket。
  - 翻页结束条件必须同时防呆 `!has_more || !next_key || next_key === prevNextKey`。

### 2. `POST /app/v1/data/get_latest_fitness_data`
一次批量查询多个 `key` 最新 N 条数据（用于 `discoverRegion` 探测与 `resting_heart_rate` 补抓）。

- **Request Payload**：
  ```json
  {
    "params": [
      { "key": "sleep", "limit": 3 },
      { "key": "heart_rate", "limit": 3 },
      { "key": "resting_heart_rate", "limit": 60 }
    ]
  }
  ```
- **Response `result`（两种已知外层格式）**：
  - 可能是 `{ "data_list": [ ... ] }` 或直接为数组 `[ ... ]`。
  - 数组内每个元素可能直接是单条 `{ key, time, value, sid, zone_offset }`，或是包含嵌套 `data_list: [...]` 的分组对象；`client.ts` 两者均有兼容解析。

### 3. `POST /app/v1/data/get_sport_records_by_time`
拉取运动记录（跑步、骑行、健走、游泳、自由训练等）。

- **Request Payload**：
  ```json
  {
    "start_time": 1760000000,
    "end_time": 1765086400,
    "limit": 50,
    "next_key": "optional_cursor"
  }
  ```
- **Response `result`**：
  ```json
  {
    "sport_records": [
      {
        "sid": "900123456",
        "key": "outdoor_running",
        "category": "running",
        "time": 1765030688,
        "zone_offset": 28800,
        "update_time": 1765032400,
        "watermark": 1765032400,
        "value": "{...}"
      }
    ],
    "has_more": false,
    "next_key": ""
  }
  ```

### 4. `POST /app/v1/source/get_source_list`
拉取账号下绑定的所有硬件穿戴设备与虚拟来源。

- **Request Payload**：`{ "page_size": 20 }`
- **Response `result`**：`{ "list": [ ... ] }`（详见[第 8 节](#8-设备来源列表source-list与型号解析)）。

### 5. 实测确认不存在（HTTP 404）的端点
以下端点在 `sg.hlth.io.mi.com` 实测返回 **HTTP 404**，未来 Agent 开发时请勿猜测使用：
- `POST /app/v1/user/get_user_info` → `404`
- `POST /app/v1/data/get_sport_report` → `404`

---

## 6. 健康数据 Key 与字段格式（已使用 vs 未使用完整盘点）

### 共用外层 Envelope 与共通规则

每条 `data_list` 元素均包含：
- `sid` (`string`)：数据来源 ID。**硬件穿戴设备**多为数字 DID 或设备 model（如 `xiaomi.watch.*`）；**手机／App 虚拟镜像**为 `hlth.gen_*`、`mihlth.xiaomi.fitness.*`、`xiaomiwear_app`、`xiaomiwear_app_manually`，或以 `.phone` / `.app` / `.manually` 结尾。解析时一律以硬件穿戴优先，避免步数、睡眠、压力或运动双重计算。
- `key` (`string`)：数据流键名。
- `time` (`number`)：Unix 秒数时间戳。
- `zone_offset` (`number`, optional)：UTC 偏移**秒数**（例如 `28800` = `UTC+8`、`-28800` = `UTC-8`；`resting_heart_rate` 与 `vitality` 外层通常不含此字段）。
- `update_time` (`number`)：云端最后更新时间戳（未使用）。
- `value` (`string`)：**双重编码的 JSON 字符串**（须再 `JSON.parse(item.value)`）。

> **时区标准化规则（`normalizeTzOffsetMin`）**：
> - Envelope 或 JSON 内的 `zone_offset` 单位是**秒**（须为 900 秒的倍数，范围 `-43200..50400` → 转成分钟 `-720..+840`）。
> - JSON 内的 `timezone` / `tz` 单位是 **15 分钟刻度**（整数 `-48..+56`，例如 `32` = `32 × 15 = +480 分钟 = UTC+8`）。
> - 若其中一个为 `0`（固件默认零值 bug）而另一个为有效非零值，优先采用非零值。

---

### Part A：目前已接入使用的数据流（含未使用字段完整列表）

#### A1. `heart_rate` & `single_heart_rate`（全天心率 & 单次测量）
- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 字段**：

| 字段 | 类型 | 状态 | 说明与注意事项 |
| --- | --- | --- | --- |
| `time` | `number` | ✅ 已用 | 采样 Unix 秒数（缺省时 fallback 外层 `entry.time`） |
| `bpm` / `hr` | `number` | ✅ 已用 | 心率（bpm），过滤范围 `25..240` |
| `type` | `number` | ⚪ 未用 | 测量来源类型代码（如常规连续监测 vs 运动／手动） |

#### A2. `resting_heart_rate`（每日静息心率）
- **外层**：`sid`, `key`, `time`, `update_time`（**注意：实测外层无 `zone_offset`**）
- **同步方式**：同时拉取 `get_fitness_data_by_time` 与 `get_latest_fitness_data`（避免区间查询偶发漏日）。
- **内部 `value` 字段**：

| 字段 | 类型 | 状态 | 说明与注意事项 |
| --- | --- | --- | --- |
| `date_time` / `time` | `number` | ✅ 已用 | 记录对应日期的 Unix 秒数 |
| `bpm` / `hr` | `number` | ✅ 已用 | 静息心率（bpm），过滤范围 `30..130`；同日以硬件穿戴优先于手机流 |

#### A3. `sleep` / `watch_night_sleep` / `watch_daytime_sleep`（睡眠、夜间 HRV、血氧与呼吸）
> **机型差异**：Xiaomi Smart Band 11 等新款设备将夜间睡眠全部写入 `sleep`（`watch_night_sleep` 与 `watch_daytime_sleep` 为 0 条）；较旧机型或午睡记录会分散在 `watch_night_sleep` / `watch_daytime_sleep`，因此同步引擎三者皆拉，再按时间重叠聚类去重并互相补全信号（`donateSignals`）。

- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 完整实测字段（共 40 栏）**：

| 字段 | 类型 | 状态 | 说明与注意事项 |
| --- | --- | --- | --- |
| `bedtime` / `start_time` | `number` | ✅ 已用 | 实际入睡时间（Unix 秒） |
| `wake_up_time` / `end_time` | `number` | ✅ 已用 | 实际醒来时间（Unix 秒） |
| `bed_timestamp` | `number` | ✅ 已用 | 上床时间（算入睡耗时 SOL）；**常出现 `0` 哨兵值**，需忽略 |
| `out_bed_timestamp` | `number` | ✅ 已用 | 离床时间；需校验 `>= wake_up_time` 且差值 `<= 12h` |
| `duration` | `number` | ✅ 已用 | **实际睡着总分钟数**（真正睡眠时长！） |
| `sleep_duration` | `number` | ⚠️ 陷阱 | **用户设置的睡眠目标（如 480 分钟），不是实际睡眠时长！切勿误用！** |
| `sleep_deep_duration` | `number` | ✅ 已用 | 深睡分钟数 |
| `sleep_light_duration` | `number` | ✅ 已用 | 浅睡分钟数 |
| `sleep_rem_duration` | `number` | ✅ 已用 | REM 快速眼动分钟数 |
| `sleep_awake_duration` | `number` | ✅ 已用 | 夜醒总分钟数 |
| `sleep_efficiency` | `number` | ✅ 已用 | 睡眠效率（1–100） |
| `items` | `Array<{start_time, end_time, state}>` | ✅ 已用 | 分段睡眠阶段：`2=浅睡`、`3=深睡`、`4=REM`、`5=清醒`。相邻段若有 `>= 60s` 空白，解析器自动补 `state: 5` |
| `avg_hr` | `number` | ✅ 已用 | 夜间平均心率（`0` 为无效哨兵值，过滤 `25..220`） |
| `avg_hrv` | `number` | ✅ 已用 | 夜间平均 HRV（ms，过滤 `5..300`；Band 11 等支持机型提供） |
| `min_hrv` / `max_hrv` | `number` | ✅ 已用 | 夜间最小／最大 HRV（ms，`0` 为哨兵值） |
| `hrv_analysis_timestamp` | `number` | ✅ 已用 | HRV 分析完成时间戳 |
| `timezone` / `tz` | `number` | ✅ 已用 | 15 分钟刻度的时区偏移（如 `32` = `UTC+8`） |
| **`avg_breath`** | `number` | ⚠️ **实测关键发现！** | **Band 11 实测返回的夜间平均呼吸频率字段名是 `avg_breath`！**（目前 `parsers.ts` 查的是 `avg_breath_rate` / `breath_rate` / `respiratory_rate`，尚未包含 `avg_breath`，后续修复时应补入！） |
| `avg_breath_rate` / `breath_quality` | `number` | ✅ 已用（部分机型） | 其他手环／手表版本可能使用的呼吸频率与呼吸质量分数（1–100） |
| `awake_count` | `number` | ⚪ 未用 | 设备端计算的夜醒次数（目前 MiBand Pulse 由 `items` 计算 WASO 次数，无 `items` 时可作兜底） |
| `bed_duration` | `number` | ⚪ 未用 | 总在床分钟数 |
| `device_bedtime` / `device_wake_up_time` | `number` | ⚪ 未用 | 手环原始检测入睡／醒来时间（未经 App 手动编辑前） |
| `min_hr` / `max_hr` | `number` | ⚪ 未用 | 夜间最低／最高心率（`min_hr` 可作 RHR 缺失时的辅助验证） |
| `avg_spo2` / `min_spo2` / `max_spo2` | `number` | ⚪ 未用 | 睡眠期间血氧摘要（目前系统另外从 `spo2` 原始流计算中位数） |
| `hrv_median` | `number` | ⚪ 未用 | 夜间 HRV 中位数（比平均值更抗异常值干扰） |
| `hrv_std` | `number` | ⚪ 未用 | 夜间 HRV 标准差 |
| `hrv_lower_quantile` / `hrv_middle_quantile` / `hrv_upper_quantile` | `number` | ⚪ 未用 | 夜间 HRV 四分位数（Q1 / Q2 / Q3） |
| `hrv_base_min` / `hrv_base_max` | `number` | ⚪ 未用 | 小米云端为该用户算出的个人 HRV 基线上下界 |
| `has_stage` / `has_rem` | `boolean` | ⚪ 未用 | 是否含睡眠阶段／REM 分析 |
| `is_uncomplete` | `boolean` | ⚪ 未用 | 睡眠数据是否尚未完整结算 |
| `version` / `sleep_algorithm_version` | `number` | ⚪ 未用 | 数据格式与算法版本号 |

#### A4. `spo2`（& `single_spo2`）（血氧饱和度）
- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 字段**：`{ "time": number, "spo2": number }`（兼容 `value`，有效范围 `70..100`）。

#### A5. `stress` & `single_stress`（全天压力 & 单次压力）
- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 字段**：`{ "time": number, "stress": number }`（兼容 `value`/`score`，有效范围 `1..100`，排除 `0`/`255` 哨兵值；同时间戳穿戴优先于手机）。

#### A6. `steps`（步数）
- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 字段**：

| 字段 | 类型 | 状态 | 说明与注意事项 |
| --- | --- | --- | --- |
| `time` | `number` | ✅ 已用 | 区间时间戳（解析器按 `tzOffsetMin` 对齐至本地整点聚合，同 `sid` 同秒取 `max`，多来源取穿戴最大流） |
| `steps` / `step` | `number` | ✅ 已用 | 步数 |
| `distance` | `number` | ⚪ 未用 | 该区间步行距离（米） |
| `calories` | `number` | ⚪ 未用 | 该区间步数关联热量（大卡） |

#### A7. `calories`（活动热量）
- **外层**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **内部 `value` 字段**：`{ "time": number, "calories": number }`（兼容 `calorie`/`cal`，同 `steps` 以 `sid` 分流并按本地整点聚合）。

---

### Part B：实测有返回但尚未接入的数据流（新功能开发宝库）

以下 5 个 `key` 已在真实账号上以 `get_latest_fitness_data` **实测确认会返回结构化数据**：

| Key | 来源形态 | 有 `zone_offset` | 实测 `value` JSON 结构 | 潜在功能应用 |
| --- | --- | --- | --- | --- |
| **`weight`** | App / 体脂秤 | ✅ | `{ "time": number, "weight": number, "bmi": number }` | 自动同步体重联动更新 BMR、热量与 Rockport VO₂ max，以及趋势页体重曲线（Issue #29 Item #5） |
| **`vitality`** | Wearable | ❌ | `{ "date_time": number, "latest_accumulated_vitality": number, "suggested_activity_type": number, "suggested_activity_duration": number }` | 小米活力值（7 天滚动活力评分）与建议活动参考 |
| **`training_load`** | Wearable | ✅ | `{ "date_time": number, "wtl_sum": number, "current_train_load_level": number }` | 小米手环原生每周训练负荷（WTL）总分与等级，可与自算 TRIMP ACWR 交叉验证 |
| **`valid_stand`** | Wearable | ✅ | `{ "start_time": number, "end_time": number }` | 每日有效站立小时数（久坐提醒／每小时达标格） |
| **`intensity`** | Wearable | ✅ | `{ "time": number }` | 中高强度活动分钟时间戳（对应 WHO 每周 150 分钟中高强度目标） |

---

### Part C：其他生态 Key（视手环／体脂秤／账号设置而定）

以下 Key 在部分进阶手表、小米体脂秤或开启女性健康功能的账号中可能出现（本次 Band 11 账号探测无数据）：
- `body_composition` / `body_fat`（体脂率、肌肉量、水分、骨量 — 需绑定小米体脂秤）
- `wrist_temperature` / `skin_temperature` / `temperature`（夜间手腕皮肤温度 — 支持温感手表）
- `menstruation` / `women_health`（生理周期追踪）
- `blood_pressure`、`ecg`、`abnormal_heart_beat`（医疗／心律提醒类设备）
- `single_spo2`（单次手动血氧测量）

---

## 7. 运动记录（Sport Records）字段格式

来源端点：`POST /app/v1/data/get_sport_records_by_time`

### 外层 Envelope
`sid`, `key`, `category`, `time`, `zone_offset`, `update_time`, `watermark`（`watermark` 未使用）。

常见 `key | category` 组合：
- `outdoor_running | running`、`indoor_running | running`
- `outdoor_walking | walking`、`indoor_walking | walking`
- `outdoor_riding | outdoor_riding`、`indoor_riding`
- `pool_swimming | swimming`、`free_training`、`hiking`、`badminton`、`yoga`、`elliptical`、`rowing`

### 内部 `value` 完整字段（实测 + 固件兼容）

| 字段 | 类型 | 状态 | 说明与注意事项 |
| --- | --- | --- | --- |
| `start_time` / `end_time` / `time` | `number` | ✅ 已用 | 运动起止 Unix 秒数 |
| `duration` | `number` | ✅ 已用 | 运动总秒数 |
| `distance` | `number` | ✅ 已用 | 总距离（米） |
| `calories` | `number` | ✅ 已用 | 活动消耗热量（kcal） |
| `avg_hrm` / `max_hrm` / `min_hrm` | `number` | ✅ 已用 | 平均／最高／最低心率（兼容 `avg_hr`/`max_hr`/`min_hr`） |
| `avg_pace` | `number` | ✅ 已用 | 平均配速（秒／公里） |
| `max_speed` | `number` | ✅ 已用 | 最高速度（km/h） |
| `steps` / `avg_cadence` | `number` | ✅ 已用 | 总步数与平均步频（spm） |
| `sport_type` | `number` | ✅ 已用 | 小米内部运动类型代码（如 `1` = 户外跑步） |
| `hrm_warm_up_duration` / `hrm_fat_burning_duration` / `hrm_aerobic_duration` / `hrm_anaerobic_duration` / `hrm_extreme_duration` | `number` | ✅ 已用 | 5 区心率停留秒数 |
| `rise_height` / `fall_height` | `number` | ✅ 已用（视机型） | 累计爬升／下降海拔（米；亦兼容 `elevation_gain`/`total_ascent`/`ascent` 等；供 VO₂ max 过滤爬坡） |
| `aerobic_effect` / `anaerobic_effect` | `number` | ✅ 已用（视机型） | 有氧／无氧训练效果（0.0–5.0；兼容 `*_train_effect`） |
| `recover_time` / `recovery_time` | `number` | ✅ 已用（视机型） | 设备建议恢复小时数（1–168） |
| `avg_stride` | `number` | ✅ 已用 | 平均步幅（自动判断 `0.3–2.5` 为米转 cm，或 `30–250` 直接为 cm） |
| `avg_ground_contact_time` | `number` | ✅ 已用（视机型） | 触地时间（ms，有效范围 `100..600`） |
| `timezone` | `number` | ✅ 已用 | 15 分钟刻度时区（如 `32` = `UTC+8`） |
| `min_height` / `max_height` / `avg_height` | `number` | ⚪ 未用 | 最低／最高／平均海拔高度（米；**实测 Band 11 即使无 `rise_height` 也会返回这三栏！**） |
| `min_pace` / `max_pace` | `number` | ⚪ 未用 | 最快／最慢配速（秒／公里） |
| `max_cadence` | `number` | ⚪ 未用 | 最高步频（spm） |
| `proto_type` / `version` / `cloud_course_source` | `number` | ⚪ 未用 | 协议与课程来源版本元数据 |
| `target_value` | `object` | ⚪ 未用 | 运动前设置的目标值（距离／时间／热量） |
| `did` | `string` | 🔒 **PII 禁用** | 设备唯一识别码，严禁记录或传输 |

---

## 8. 设备来源列表（Source List）与型号解析

来源端点：`POST /app/v1/source/get_source_list`（`{ "page_size": 20 }`）

### 单条 `list[]` 实测结构

| 字段 | 类型 | 状态 | 敏感度 | 说明 |
| --- | --- | --- | --- | --- |
| `model` | `string` | ✅ 已用 | 公开 | MIoT 公开型号代号（如 `miwear.watch.q66gln`、`miwear.watch.p65gln`） |
| `status` | `number` | ✅ 已用 | 公开 | `1` = 当前启用／主要绑定设备 |
| `create_time` / `update_time` | `number` | ✅ 已用 | 公开 | 绑定与最后更新时间戳（用来挑选最新启用设备） |
| `sid` / `identifier` | `string` | ⚪ 忽略 | 🔒 敏感 | 设备 ID／识别码 |
| `name` / `alias` | `string` | ⚪ 忽略 | 🔒 敏感 | 含用户自定义设备昵称，绝不发送 |
| `detail` | `object` | ⛔ **严禁访问** | 🔒 **高机密** | 含 `mac`, `random_mac`, `sn`, `token`, `beaconkey`, `encrypt_key`, `irq_key`, `peripheral_id`, `phone_id`, `fw_ver`, `last_bind_time` |

### 型号命名规律（`packages/core/src/miclient/deviceModels.ts`）
格式为 `<vendor>.watch.<series><suffix>`（如 `miwear.watch.q66gln`）：
- **常见系列码**：`m66`/`n66`/`o66`/`q66` = Smart Band 8/9/10/11、`p67` = Band 10 Pro、`m65`/`n65`/`o65`/`p65` = Redmi Watch 3/4/5/6、`n62`/`o62`/`p62` = Xiaomi Watch S3/S4/S5。
- **常见后缀**：`cn`/`gl`（地区）、`nfc`/`gln`/`n`（NFC）、`tc`/`glt`（陶瓷版）、`u`（全金属）、`lte`/`m`/`esim`（eSIM）。

---

## 9. 同步引擎策略与 Agent 排错速查表

### 同步窗口设计（`packages/core/src/sync/engine.ts`）

- **增量同步（`sinceSec` 有值）**：
  - 高频流（`heart_rate`, `single_heart_rate`, `spo2`, `stress`, `single_stress`）：从 `min(sinceSec, lastHrDataSec) - 6h` 开始拉取，避免手环延迟上传时被空同步永久跳过。
  - 小时聚合流（`steps`, `calories`）：对齐到 `floorToLocalHourSec(min(startOfLocalDaySec, hrStartSec))` 并再往前多拉 1 小时缓冲，最后丢弃 `< aligned` 的旧小时桶。
  - 低频流（`sleep*`, `resting_heart_rate`, `sport_records`）：至少涵盖过去 **48 小时**。
  - 设备型号：增量同步若已有 `knownDeviceModel`，直接跳过 `/app/v1/source/get_source_list`。
- **关键流 vs 非关键流**：
  - `critical: true`：`heart_rate`、`sleep`、`watch_night_sleep`、`steps`（任一失败则整批同步报错）。
  - `critical: false`：其余数据流失败会收集进 `failedStreams` 供退避重试，不阻断主界面更新。

### 未来 Agent 排错速查表

| 症状 | 常见根因 | 解法与检查点 |
| --- | --- | --- |
| OTP 提交一直返回 `code 2` | 1. 旧的 host-only `identity_session` 遮蔽新 `.xiaomi.com` Cookie<br>2. 重发／验证前又重调 `/identity/list` 导致 session 轮换 | 检查 `SimpleCookieJar.SINGLE_VALUED_AUTH_COOKIES` 与 `sessionWarmed` 标记 |
| 手机号登录验证后失败 | 小米重定向到 `/fe/service/setEmail` 强制绑定安全邮箱 | 检查 `isSecuritySetupInterstitialUrl()` 引导用户先去 `account.xiaomi.com` 绑定邮箱 |
| `clientSign` 校验失败／STS 没给 `serviceToken` | 64-bit `nonce` 被 `JSON.parse` 截断精度，或未用独立 `stsJar` | 确认通过 `extractRawNonce(rawText)` 取原始字符串 |
| 登录成功但全部数据 0 条 | 账号注册在 `cn`，实际 Mi Fitness 数据在 `sg` | 确认 `discoverRegion()` 跑过且按 `maxTime` 选出正确分片 |
| `Auth2/end` 返回 HTTP 200 HTML | 小米偶发返回 `"Xiaomi Account - Tips"` 中转页 | `followStsRedirects` 内置重试一次同 URL |
| 睡眠时长永远显示 8 小时（480m） | 误读 `sleep_duration`（目标）而非 `duration`（实际） | 必须读取 `duration` |
| Band 11 没有显示夜间呼吸频率 | 实测 Band 11 字段为 `avg_breath`，若 parser 仅查 `avg_breath_rate` 会漏抓 | 在 `parsers.ts` 的 `numField` 候选加入 `'avg_breath'` |
| 步数或热量变成约两倍 | 未过滤 `xiaomiwear_app` / `hlth.gen_*` 手机镜像流 | 确认 `isPhoneStream(entry.sid)` 与每小时 `sid` 分桶逻辑 |
| 本地 QA 测试需要真实 API 验证 | 不可直接改动 `data/` | 复制 `~/.config/miband-pulse-qa/`（若存在）至仓库外临时目录只读加载，用完立即 `rm -rf` |
