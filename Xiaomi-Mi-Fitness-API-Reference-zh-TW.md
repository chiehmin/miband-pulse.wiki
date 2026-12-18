# 小米運動健康（Mi Fitness）API 與登入協定完整參考手冊

> **Language:** [English](Xiaomi-Mi-Fitness-API-Reference) · **繁體中文** · [简体中文](Xiaomi-Mi-Fitness-API-Reference-zh-CN)
>
> **適用對象：** 未來負責開發新功能、擴充資料流或除錯登入／同步問題的開發者與 AI Coding Agent。
> **資料驗證基礎：** 本文件整理自 `packages/core/src/miclient/` 實作、自動化測試向量，以及對真實小米雲端（`sg.hlth.io.mi.com` / Xiaomi Smart Band 11）執行唯讀 schema 探測後的實測結果。

---

## 目錄

- [1. 總覽、原始碼地圖與隱私安全紅線](#1-總覽原始碼地圖與隱私安全紅線)
- [2. 區域分片（Regional Shards）與自動探索](#2-區域分片regional-shards與自動探索)
- [3. 小米帳號（Xiaomi Passport）完整登入、OTP 與續期流程](#3-小米帳號xiaomi-passport完整登入otp-與續期流程)
- [4. 雲端加密通訊與簽章協定（hlth.io.mi.com）](#4-雲端加密通訊與簽章協定hlthiomicom)
- [5. 雲端 API 端點規格總覽](#5-雲端-api-端點規格總覽)
- [6. 健康資料 Key 與欄位格式（已使用 vs 未使用完整盤點）](#6-健康資料-key-與欄位格式已使用-vs-未使用完整盤點)
- [7. 運動紀錄（Sport Records）欄位格式](#7-運動紀錄sport-records欄位格式)
- [8. 裝置來源清單（Source List）與型號解析](#8-裝置來源清單source-list與型號解析)
- [9. 同步引擎策略與 Agent 除錯速查表](#9-同步引擎策略與-agent-除錯速查表)

---

## 1. 總覽、原始碼地圖與隱私安全紅線

### 核心原始碼位置

| 檔案 | 職責 |
| --- | --- |
| `packages/core/src/miclient/auth.ts` | Xiaomi Passport 密碼登入、圖形驗證碼、雙通道 OTP（Email / SMS）、STS 換 token、`refreshSession`、`discoverRegion`、`SimpleCookieJar` |
| `packages/core/src/miclient/crypto.ts` | 純 JS（零 Node 專屬依賴）實作：MD5、SHA-1、SHA-256、Skipped-RC4（跳過前 1024 bytes）、`buildEncryptedRequest`、`decryptMiResponseText`、`computeClientSign` |
| `packages/core/src/miclient/client.ts` | `MiDataClient`：併發排隊（≤ 6）、HTTP 429/5xx 指數退避 + `Retry-After`、加密 POST、分頁／時間分塊拉取 |
| `packages/core/src/miclient/http.ts` | 可替換 `MiHttpTransport` 抽象介面、RFC-6265 `splitSetCookieHeaders`、Node/Browser `fetchHttpTransport` |
| `packages/core/src/miclient/parsers.ts` | 各資料流解析、手機鏡像（`sid`）過濾、重複睡眠／運動聚類合併、時區標準化、裝置型號清理 |
| `packages/core/src/miclient/deviceModels.ts` | 官方型號代號（如 `miwear.watch.q66gln`）對應行銷名稱對照表與系列字首規則 |
| `packages/core/src/miclient/types.ts` | `MiCredentials`、所有資料結構型別、區域代碼映射（`normalizeMiRegion`、`miHealthHost`） |
| `packages/core/src/sync/engine.ts` | 增量／全量同步視窗計算、關鍵流 vs 非關鍵流容錯、自動 `passToken` 刷新與區域切換 |
| `packages/mobile/src/native/capacitorHttpTransport.ts` | Android / iOS 原生 `MiHttp` Capacitor 插件橋接 |

### 為什麼手機版必須使用原生 `MiHttp` 插件（而非直接用 WebView `fetch`）

1. **繞過 WebView CORS 限制**（直接連 `account.xiaomi.com` 與 `*.hlth.io.mi.com`）。
2. **保留原始文字與 64-bit 整數 `nonce`**：小米回傳 `&&&START&&&{...}` 且含超過 `Number.MAX_SAFE_INTEGER` 的 64-bit `nonce`，絕不能被中間層自動 `JSON.parse`。
3. **精確控制 `redirect: 'manual'` 與獨立 `SimpleCookieJar`**：必須逐跳擷取 `Location`、`Set-Cookie` 與 `extension-pragma` header，避免系統 WebView Cookie 汙染。

### 隱私與安全紅線（所有 Agent 必守）

- **絕不記錄、印出或回傳機密與個資**：`passToken`、`serviceToken`、`ssecurity`、`userId`、`cUserId`、密碼、Email、手機號碼、裝置 `did`、`sn`、`mac`、`random_mac`、`beaconkey`、`encrypt_key`、`irq_key`、`token`、`alias`（使用者自訂裝置名稱）、GPS 座標。
- **公開型號白名單**：所有匿名遙測用的手環型號必須經過 `sanitizeDeviceModel()`（僅允許 `[a-z]...` 三段公開代號如 `miwear.watch.q66gln`，並排除虛擬手機來源）。
- **絕不直接修改 `data/`**：除錯真實資料時，一律複製到 repo 外的暫存目錄以唯讀模式操作，結束後立即刪除。

---

## 2. 區域分片（Regional Shards）與自動探索

小米運動健康依資料中心分成 **6 個區域分片**：

| Region Code | Health API Host | 涵蓋常見國家／地區（`normalizeMiRegion`） |
| --- | --- | --- |
| `cn` | `hlth.io.mi.com` | 中國大陸（`cn`） |
| `sg` | `sg.hlth.io.mi.com` | 台灣（`tw`）、香港（`hk`）、澳門（`mo`）、新加坡（`sg`）、日本（`jp`）、韓國（`kr`）、東南亞、紐澳（預設 fallback） |
| `us` | `us.hlth.io.mi.com` | 美國（`us`）、加拿大（`ca`）、墨西哥（`mx`）、巴西（`br`） |
| `de` | `de.hlth.io.mi.com` | 歐洲各國（`de`, `gb`/`uk`, `fr`, `es`, `it`, `nl`, `pl`, `se` 等） |
| `ru` | `ru.hlth.io.mi.com` | 俄羅斯（`ru`） |
| `i2` | `i2.hlth.io.mi.com` | 印度（`in` / `i2`） |

### 區域判斷與地雷

1. **STS URL 參數優先順序（`extractRegionFromUrl`）**：
   - 優先讀 `p_idc`（實際資料中心，如 `Singapore` → `sg`、`China` → `cn`、`Germany`/`Europe` → `de`、`Russia` → `ru`、`India` → `i2`、`US`/`Oregon` → `us`）。
   - 其次才讀 `p_ur`（帳號註冊國家），最後看 hostname。
2. **重要地雷**：許多台灣／海外使用者的帳號註冊地區仍是 `cn`（且 `cn` 分片可能還留有幾年前的舊資料），但目前手環的即時資料都在 `sg`。
3. **平行探索機制（`discoverRegion`）**：
   - 同時對全部 6 個分片呼叫 `fetchLatest(['sleep', 'heart_rate', 'steps'], 3)`，單分片 timeout 設為 `5s`。
   - 一旦有分片命中「7 天內新鮮資料」，開啟 `1s` 寬限期（`freshGraceMs`）讓其他快速分片回報，最後取 `maxTime` **最新** 的分片。
   - 若所有分片皆無資料或逾時，**絕不隨意切到空分片**，保留原 `loginRegion`。
   - **效能注意**：日常 `refreshSession` 換 token 時直接沿用已知 `region`，僅在「全量同步回傳 0 筆近期資料」時才重新觸發 `discoverRegion`。

---

## 3. 小米帳號（Xiaomi Passport）完整登入、OTP 與續期流程

### 共用常數與格式

- **Service ID (`sid`)**：`miothealth`
- **STS Callback**：`https://sts-hlth.io.mi.com/healthapp/sts`
- **Passport Domain**：`https://account.xiaomi.com`
- **User-Agent**：
  ```text
  APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
  ```
- **JSON 防劫持前綴**：幾乎所有 Passport JSON 回應開頭都帶有 `&&&START&&&`，解析前必須先以 `stripXiaomiJsonPrefix()` 去除。
- **Device ID**：`wb_` + 12 bytes 隨機 hex（如 `wb_a1b2c3d4e5f6a1b2c3d4e5f6`），存於 `.xiaomi.com` Cookie `deviceId`。

### 登入與 2FA 流程圖

```mermaid
sequenceDiagram
    participant App as MiBand Pulse
    participant Pass as account.xiaomi.com
    participant STS as sts-hlth.io.mi.com

    App->>Pass: 1. GET /pass/serviceLogin?sid=miothealth&_json=true
    Pass-->>App: _sign, qs, callback

    App->>Pass: 2. POST /pass/serviceLoginAuth2 (user, hash=MD5_UPPER(pwd), _sign, qs, callback[, captCode])
    alt 直接成功 (code=0, location, ssecurity, nonce)
        App->>STS: 4. GET location + &clientSign=...&_userIdNeedEncrypt=true (獨立 stsJar)
        STS-->>App: 302 + Set-Cookie: miothealth_serviceToken
    else 需要圖形驗證碼 (code=87001, captchaUrl)
        App->>Pass: GET captchaUrl (記錄 header/cookie ick)
        App->>Pass: 重送 Step 2 (帶 captCode 與 ick cookie)
    else 需要 2FA OTP (notificationUrl)
        App->>Pass: 3a. GET notificationUrl (跟隨最多 6 跳 redirect -> authStart)
        App->>Pass: 3b. GET /identity/list?sid=miothealth&context=... (整個 session 僅呼叫一次!)
        Pass-->>App: flag (4=Phone / 8=Email), options[], Set-Cookie: identity_session
        App->>Pass: 3c. GET /identity/auth/verify{Phone|Email}?_flag={4|8}&_json=true
        Pass-->>App: maskedPhone / maskedEmail
        App->>Pass: 3d. POST /identity/auth/send{Phone|Email}Ticket (_flag, retry, icode, ick)
        Note over App,Pass: 若回 code=87001，可自動 fallback 另一通道或拉圖形驗證碼重送
        App->>Pass: 3e. POST /identity/auth/verify{Phone|Email} (_flag, ticket, trust=true, ick)
        Pass-->>App: code=0, location (/identity/result/check)
        App->>Pass: 3f. 跟隨 location -> /pass/serviceLoginAuth2/end
        Pass-->>App: 302 + Header: extension-pragma={ssecurity} + STS location
        App->>STS: GET STS location -> Set-Cookie: miothealth_serviceToken
    end
```

### 關鍵實作細節與踩坑紀錄（必讀！）

#### 1. 64-bit `nonce` 精度遺失問題（`extractRawNonce`）
- `/pass/serviceLoginAuth2` 與 `/pass/serviceLogin` 回傳的 `nonce` 是 64-bit 有號整數（例如 `1077953830783154176`），超過 JavaScript `Number.MAX_SAFE_INTEGER`（`9007199254740991`）。
- 若直接用 `JSON.parse()` 後再 `String(obj.nonce)`，尾數會被四捨五入，導致 `clientSign` 驗證失敗。
- **解法**：永遠先從原始文字用正規表示式 `/"nonce"\s*:\s*"?(-?\d+)"?/` 擷取原始字串，再計算：
  ```text
  clientSign = Base64(SHA-1("nonce=" + rawNonceString + "&" + ssecurity))
  ```

#### 2. `SimpleCookieJar` 單值 Auth Cookie 遮蔽問題
- 小米在 redirect 過程中常先在 host-only `account.xiaomi.com` 種舊的 `identity_session` / `ick` / `step1Token` / `passToken` / `userId` / `cUserId`，下一跳再在 `.xiaomi.com` 種新值。
- 依 RFC-6265 排序，host-only Cookie 權重高於 domain Cookie，若不清掉舊的 host-only Cookie，就會送出過期值導致 **OTP 驗證永遠回 `code 2`**！
- **解法**：對上述 6 個 `SINGLE_VALUED_AUTH_COOKIES`，只要在 `*.xiaomi.com` 收到新值，就透過 `setOverride()`／`ingestSetCookies()` 清除所有 `*.xiaomi.com` 底下同名的舊條目；同時若值為空或 `"EXPIRED"`（不分大小寫）或 `Max-Age <= 0`，直接刪除。

#### 3. 絕不可重複呼叫 `/identity/list`（`sessionWarmed` 鎖定）
- `warmOtpSession()` 進入 `notificationUrl` 並呼叫 `/identity/list` 取得 `identity_session` 與可用通道（`flag: 4` 手機簡訊、`flag: 8` Email）。
- **重要地雷**：若在重寄 OTP 或送出驗證碼前再次呼叫 `/identity/list`，小米伺服器會直接輪換 `identity_session`，導致使用者剛剛收到的 6 位數驗證碼立刻作廢（回 `code 2`）。因此每個 `PendingSession` 僅暖機一次。

#### 4. 手機號碼登入與「強制綁定備援信箱」中繼頁
- 某些純手機號碼註冊的帳號，`/identity/list` 會回傳 `{ code: 0, flag: 0, options: [], retrieveType: "bind", location: ".../identity/set/security/info/strat" }`。
- **解法**：
  - `parseSupportedOtpFlags()` 偵測到 `options` 為空且登入帳號為手機格式（或 URL 含 `flag=4`）時，優先走手機 SMS（`[4, 8]`）而非盲試 Email。
  - OTP 驗證通過後若 redirect 落到 `/fe/service/setEmail`、`/pass2/userinfo/start` 或 `/identity/set/security/info`，代表小米強制要求先至 `account.xiaomi.com` 綁定安全信箱，此時直接回傳明確引導訊息而非含糊錯誤。

#### 5. 發送 OTP 時的圖形驗證碼（`code 87001`）與自動通道備援
- `POST /identity/auth/sendPhoneTicket` 或 `sendEmailTicket`（特別是 SMS 或重寄時）常回傳 `{ code: 87001, captchaUrl: "/pass/getCode?icodeType=identity" }`。
- **處理策略**：
  - 初次自動發送時（`allowChannelFallback: true`）：若主通道撞 `87001`，先嘗試另一個可用通道（例如 SMS 撞驗證碼就先改寄 Email）。
  - 若所有通道都需要驗證碼（或使用者主動切換到 SMS）：拉取 `captchaUrl` 圖片並保存該回應的 `ick`，待使用者輸入後帶 `icode` + `ick` cookie 重送。
  - 若通道不可用（如回 `code 66108`），將該 flag 自 `availableFlags` 移除。
  - 若尚未成功發出任何驗證碼（`ticketSent === false`），`verifyEmailOtp()` 直接在本地拒絕，避免發送必敗請求。

#### 6. 驗證 OTP 後的 5 段式憑證換取 Fallback（`verifyEmailOtp`）
小米不同帳號類型在驗證 `verifyPhone` / `verifyEmail` 成功（`code === 0`）後回傳格式不一，因此實作 5 層接力：
- **Attempt 0（最常見）**：跟隨 `obj.location`（或 `/identity/result/check`），`stopOnServiceToken = false` 走完到 `/pass/serviceLoginAuth2/end`。
  - **Tips 頁面地雷**：`/pass/serviceLoginAuth2/end` 首次 GET 偶爾會回 HTTP 200 HTML（內含 `Xiaomi Account - Tips`），立即重 GET 同一 URL 一次即會正常回 `302` + `extension-pragma: {"ssecurity":"..."}` + STS URL！
  - 若 body 內嵌 STS URL 且已拿到 `ssecurity`，也會自動抽取跟進。
- **Attempt 1**：若回應帶 `step1Token` 與 `_sign`/`qs`/`callback`，呼叫 `POST /pass/loginStep2`（帶 `trust=true`）。
- **Attempt 2**：直接以信任後的 Cookie Jar 呼叫 `GET /pass/serviceLogin?sid=miothealth&_json=true&...`。
- **Attempt 3**：用 Attempt 2 拿到的新 `_sign`/`qs`/`callback` 重送 `POST /pass/serviceLoginAuth2`。
- **Attempt 4**：若 Cookie Jar 已含 `passToken` 與 `userId`，直接呼叫 `refreshSession()`。

#### 7. OTP 常見錯誤碼
| Code | 意義 | 建議處理 |
| --- | --- | --- |
| `0` | 成功 | 繼續後續換取憑證流程 |
| `70014` | 驗證碼錯誤或已過期 | 保留 `PendingSession`，讓使用者重填或點重寄 |
| `2` | 驗證碼被拒、限流或 `identity_session` 失效 | 保留 `PendingSession`，引導重寄或重新登入 |
| `87001` | 需要先解圖形驗證碼（附 `captchaUrl`） | 拉取圖片 + 記 `ick`，帶 `icode` 重送 |
| `66108` | 該驗證通道不可用（未綁定或暫不支援） | 從可用通道清單移除，改用另一通道 |

#### 8. 憑證自動續期（`refreshSession`）
- `serviceToken` 與 `ssecurity` 屬短期憑證，過期時會回 HTTP 401/403 或 `code: 401/403/-1` 或 HTML 登入頁。
- 使用長期憑證 `passToken` + `userId` + `deviceId` 設為 `.xiaomi.com` Cookie，發送：
  ```http
  GET https://account.xiaomi.com/pass/serviceLogin?sid=miothealth&_json=true&callback=https%3A%2F%2Fsts-hlth.io.mi.com%2Fhealthapp%2Fsts&d={deviceId}
  ```
- 若回應帶 `re-pass-token` header，須驗證 `re-pass-token.toUpperCase() === MD5_UPPER(oldPassToken)` 才接受新的 `passToken`。
- 換回新憑證後保留既有的 `region` 與 `cUserId`，並立刻透過 `onCredentialsRefreshed` 持久化。

---

## 4. 雲端加密通訊與簽章協定（`hlth.io.mi.com`）

所有對 `https://{healthHost}/app/v1/...` 的請求一律為加密的 `POST` 表單。

### Request Headers & Cookies

```http
POST https://sg.hlth.io.mi.com/app/v1/data/get_fitness_data_by_time
Content-Type: application/x-www-form-urlencoded
User-Agent: APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
Cookie: serviceToken=<serviceToken>; cUserId=<cUserId>; PassportDeviceId=<deviceId>; locale=en; auth_key=rwelJuWBFJxmbMKD
```

> 若無 `cUserId`，改送 `userId=<userId>`。固定 `auth_key = rwelJuWBFJxmbMKD`。

### 加密與簽章演算法（`packages/core/src/miclient/crypto.ts`）

給定請求路徑 `path`（例如 `/app/v1/data/get_fitness_data_by_time`）、Base64 編碼的 `ssecurity`、與 JSON 字串 `plaintext = JSON.stringify(payload)`：

1. **產生 12-byte `_nonce`**：
   - 前 8 bytes：密碼學隨機位元組
   - 後 4 bytes：`uint32` Big-Endian 表示的 `Math.floor(nowSec / 60)`（Unix 分鐘數）
   - `nonce = Base64(12 bytes)`
2. **計算 `signedNonce`**：
   ```text
   signedNonce = Base64(SHA-256(Base64Decode(ssecurity) || Base64Decode(nonce)))
   ```
3. **Skipped-RC4 演算法**：
   - 使用標準 RC4 KSA（金鑰為 `Base64Decode(signedNonce)`），初始化後**先丟棄前 1024 bytes keystream**，再對資料進行 XOR。
4. **計算表單欄位**：
   ```text
   rc4_hash_plain = Base64(SHA-1("POST&" + path + "&data=" + plaintext + "&" + signedNonce))
   rc4_hash__     = Base64(SkippedRC4(signedNonce, UTF8(rc4_hash_plain)))
   data           = Base64(SkippedRC4(signedNonce, UTF8(plaintext)))
   signature      = Base64(SHA-1("POST&" + path + "&data=" + data + "&rc4_hash__=" + rc4_hash__ + "&" + signedNonce))
   ```
5. **送出 `application/x-www-form-urlencoded` Body**：
   `_nonce`, `data`, `rc4_hash__`, `signature`
6. **回應解密**：
   - 正常加密回應為純 Base64 字串：`plaintext = UTF8(SkippedRC4(signedNonce, Base64Decode(responseText.trim())))`，再 `JSON.parse(plaintext)`。

### 回應錯誤與重試邊界條件（`MiDataClient`）

- **HTTP 200 未加密純 JSON 錯誤**：部分憑證錯誤（例如無效 `serviceToken`）會直接以 HTTP 200 回傳未加密的 `{"code": ...}`，**不可**盲目丟去 RC4 解密，應先檢查 `bodyText.startsWith('{')` 並呼叫 `checkMiApiCode()`。
- **Session 過期訊號**：HTTP `401`/`403`、JSON `code` 為 `401`/`403`/`-1`、訊息含 `auth|token|login|expired`，或解密失敗且回應為 HTML (`<...`) → 統一拋出 `MiAuthExpiredError`。
- **限流與瞬斷重試**：HTTP `408`/`429`/`500`/`502`/`503`/`504`、空回應或網路逾時最多重試 3 次（探索探測 `timeoutMs <= 5s` 僅 1 次）；HTTP `429` 會解析 `Retry-After`（秒數或 HTTP Date，上限 10s）並加隨機 jitter；同時全域限制最多 `6` 個併發連線。

---

## 5. 雲端 API 端點規格總覽

所有端點回傳解密後的頂層結構皆為：
```json
{
  "code": 0,
  "message": "ok",
  "result": { ... }
}
```

### 1. `POST /app/v1/data/get_fitness_data_by_time`
拉取指定時間區間的單一健康資料流（最主要端點）。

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
- **實測特性與地雷**：
  - 單頁上限約 **~2,200 筆**，循序翻頁每頁約 8–10 秒；對高頻流（`heart_rate` / `spo2` / `stress` / `steps` / `calories`）改用 `fetchAllByTimeChunked()` 切 1–3 天併發拉取可提速約 4 倍。
  - 小米端 `start_time` 過濾偶爾會切掉邊界開頭幾分鐘，因此小時聚合流（`steps`、`calories`）會提早多查 1 小時再濾掉 `< alignedHourlyStartSec` 的 bucket。
  - 翻頁結束條件必須同時防呆 `!has_more || !next_key || next_key === prevNextKey`。

### 2. `POST /app/v1/data/get_latest_fitness_data`
一次批次查詢多個 `key` 最新 N 筆資料（用於 `discoverRegion` 探測與 `resting_heart_rate` 補抓）。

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
- **Response `result`（兩種已知外層格式）**：
  - 可能是 `{ "data_list": [ ... ] }` 或直接為陣列 `[ ... ]`。
  - 陣列內每個元素可能直接是單筆 `{ key, time, value, sid, zone_offset }`，或是包含巢狀 `data_list: [...]` 的分組物件；`client.ts` 兩者皆有相容解析。

### 3. `POST /app/v1/data/get_sport_records_by_time`
拉取運動紀錄（跑步、騎車、健走、游泳、自由訓練等）。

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
拉取帳號下綁定的所有硬體穿戴裝置與虛擬來源。

- **Request Payload**：`{ "page_size": 20 }`
- **Response `result`**：`{ "list": [ ... ] }`（詳見[第 8 節](#8-裝置來源清單source-list與型號解析)）。

### 5. 實測確認不存在（HTTP 404）的端點
以下端點在 `sg.hlth.io.mi.com` 實測回傳 **HTTP 404**，未來 Agent 開發時請勿猜測使用：
- `POST /app/v1/user/get_user_info` → `404`
- `POST /app/v1/data/get_sport_report` → `404`

---

## 6. 健康資料 Key 與欄位格式（已使用 vs 未使用完整盤點）

### 共用外層 Envelope 與共通規則

每筆 `data_list` 元素皆包含：
- `sid` (`string`)：資料來源 ID。**硬體穿戴裝置**多為數字 DID 或裝置 model（如 `xiaomi.watch.*`）；**手機／App 虛擬鏡像**為 `hlth.gen_*`、`mihlth.xiaomi.fitness.*`、`xiaomiwear_app`、`xiaomiwear_app_manually`、或以 `.phone` / `.app` / `.manually` 結尾。解析時一律以硬體穿戴優先，避免步數、睡眠、壓力或運動雙重計算。
- `key` (`string`)：資料流鍵名。
- `time` (`number`)：Unix 秒數時間戳。
- `zone_offset` (`number`, optional)：UTC 偏移**秒數**（例如 `28800` = `UTC+8`、`-28800` = `UTC-8`；`resting_heart_rate` 與 `vitality` 外層通常不含此欄）。
- `update_time` (`number`)：雲端最後更新時間戳（未使用）。
- `value` (`string`)：**雙重編碼的 JSON 字串**（須再 `JSON.parse(item.value)`）。

> **時區標準化規則（`normalizeTzOffsetMin`）**：
> - Envelope 或 JSON 內的 `zone_offset` 單位是**秒**（須為 900 秒的倍數，範圍 `-43200..50400` → 轉成分鐘 `-720..+840`）。
> - JSON 內的 `timezone` / `tz` 單位是 **15 分鐘刻度**（整數 `-48..+56`，例如 `32` = `32 × 15 = +480 分鐘 = UTC+8`）。
> - 若其中一個為 `0`（韌體預設零值 bug）而另一個為有效非零值，優先採用非零值。

---

### Part A：目前已串接使用的資料流（含未使用欄位完整清單）

#### A1. `heart_rate` & `single_heart_rate`（全天心率 & 單次量測）
- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 欄位**：

| 欄位 | 型別 | 狀態 | 說明與注意事項 |
| --- | --- | --- | --- |
| `time` | `number` | ✅ 已用 | 採樣 Unix 秒數（缺省時 fallback 外層 `entry.time`） |
| `bpm` / `hr` | `number` | ✅ 已用 | 心率（bpm），過濾範圍 `25..240` |
| `type` | `number` | ⚪ 未用 | 量測來源類型代碼（如常規連續監測 vs 運動／手動） |

#### A2. `resting_heart_rate`（每日靜息心率）
- **外層**：`sid`, `key`, `time`, `update_time`（**注意：實測外層無 `zone_offset`**）
- **同步方式**：同時拉取 `get_fitness_data_by_time` 與 `get_latest_fitness_data`（避免區間查詢偶發漏日）。
- **內部 `value` 欄位**：

| 欄位 | 型別 | 狀態 | 說明與注意事項 |
| --- | --- | --- | --- |
| `date_time` / `time` | `number` | ✅ 已用 | 紀錄對應日期的 Unix 秒數 |
| `bpm` / `hr` | `number` | ✅ 已用 | 靜息心率（bpm），過濾範圍 `30..130`；同日以硬體穿戴優先於手機流 |

#### A3. `sleep` / `watch_night_sleep` / `watch_daytime_sleep`（睡眠、夜間 HRV、血氧與呼吸）
> **機型差異**：Xiaomi Smart Band 11 等新款裝置將夜間睡眠全部寫入 `sleep`（`watch_night_sleep` 與 `watch_daytime_sleep` 為 0 筆）；較舊機型或午睡記錄會分散在 `watch_night_sleep` / `watch_daytime_sleep`，因此同步引擎三者皆拉，再以時間重疊聚類去重並互相捐贈訊號（`donateSignals`）。

- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 完整實測欄位（共 40 欄）**：

| 欄位 | 型別 | 狀態 | 說明與注意事項 |
| --- | --- | --- | --- |
| `bedtime` / `start_time` | `number` | ✅ 已用 | 實際入睡時間（Unix 秒） |
| `wake_up_time` / `end_time` | `number` | ✅ 已用 | 實際醒來時間（Unix 秒） |
| `bed_timestamp` | `number` | ✅ 已用 | 上床時間（算入睡耗時 SOL）；**常出現 `0` 哨兵值**，需忽略 |
| `out_bed_timestamp` | `number` | ✅ 已用 | 離床時間；需檢核 `>= wake_up_time` 且差值 `<= 12h` |
| `duration` | `number` | ✅ 已用 | **實際睡著總分鐘數**（真正睡眠時長！） |
| `sleep_duration` | `number` | ⚠️ 陷阱 | **使用者設定的睡眠目標（如 480 分鐘），不是實際睡眠時長！切勿誤用！** |
| `sleep_deep_duration` | `number` | ✅ 已用 | 深睡分鐘數 |
| `sleep_light_duration` | `number` | ✅ 已用 | 淺睡分鐘數 |
| `sleep_rem_duration` | `number` | ✅ 已用 | REM 快速動眼分鐘數 |
| `sleep_awake_duration` | `number` | ✅ 已用 | 夜醒總分鐘數 |
| `sleep_efficiency` | `number` | ✅ 已用 | 睡眠效率（1–100） |
| `items` | `Array<{start_time, end_time, state}>` | ✅ 已用 | 分段睡眠階段：`2=淺睡`、`3=深睡`、`4=REM`、`5=清醒`。相鄰段若有 `>= 60s` 空白，解析器自動補 `state: 5` |
| `avg_hr` | `number` | ✅ 已用 | 夜間平均心率（`0` 為無效哨兵值，過濾 `25..220`） |
| `avg_hrv` | `number` | ✅ 已用 | 夜間平均 HRV（ms，過濾 `5..300`；Band 11 等支援機型提供） |
| `min_hrv` / `max_hrv` | `number` | ✅ 已用 | 夜間最小／最大 HRV（ms，`0` 為哨兵值） |
| `hrv_analysis_timestamp` | `number` | ✅ 已用 | HRV 分析完成時間戳 |
| `timezone` / `tz` | `number` | ✅ 已用 | 15 分鐘刻度的時區偏移（如 `32` = `UTC+8`） |
| **`avg_breath`** | `number` | ⚠️ **實測關鍵發現！** | **Band 11 實測回傳的夜間平均呼吸頻率欄位名是 `avg_breath`！**（目前 `parsers.ts` 查的是 `avg_breath_rate` / `breath_rate` / `respiratory_rate`，尚未包含 `avg_breath`，未來修正時應補入！） |
| `avg_breath_rate` / `breath_quality` | `number` | ✅ 已用（部分機型） | 其他手環／手錶版本可能使用的呼吸頻率與呼吸品質分數（1–100） |
| `awake_count` | `number` | ⚪ 未用 | 裝置端計算的夜醒次數（目前 MiBand Pulse 由 `items` 計算 WASO 次數，無 `items` 時可作備援） |
| `bed_duration` | `number` | ⚪ 未用 | 總在床分鐘數 |
| `device_bedtime` / `device_wake_up_time` | `number` | ⚪ 未用 | 手環原始偵測入睡／醒來時間（未經 App 手動編輯前） |
| `min_hr` / `max_hr` | `number` | ⚪ 未用 | 夜間最低／最高心率（`min_hr` 可作 RHR 缺失時的輔助驗證） |
| `avg_spo2` / `min_spo2` / `max_spo2` | `number` | ⚪ 未用 | 睡眠期間血氧摘要（目前系統另外從 `spo2` 原始流計算中位數） |
| `hrv_median` | `number` | ⚪ 未用 | 夜間 HRV 中位數（比平均值更抗異常值干擾） |
| `hrv_std` | `number` | ⚪ 未用 | 夜間 HRV 標準差 |
| `hrv_lower_quantile` / `hrv_middle_quantile` / `hrv_upper_quantile` | `number` | ⚪ 未用 | 夜間 HRV 四分位數（Q1 / Q2 / Q3） |
| `hrv_base_min` / `hrv_base_max` | `number` | ⚪ 未用 | 小米雲端為該使用者算出的個人 HRV 基準上下界 |
| `has_stage` / `has_rem` | `boolean` | ⚪ 未用 | 是否含睡眠階段／REM 分析 |
| `is_uncomplete` | `boolean` | ⚪ 未用 | 睡眠資料是否尚未完整結算 |
| `version` / `sleep_algorithm_version` | `number` | ⚪ 未用 | 資料格式與演算法版本號 |

#### A4. `spo2`（& `single_spo2`）（血氧飽和度）
- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 欄位**：`{ "time": number, "spo2": number }`（相容 `value`，有效範圍 `70..100`）。

#### A5. `stress` & `single_stress`（全天壓力 & 單次壓力）
- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 欄位**：`{ "time": number, "stress": number }`（相容 `value`/`score`，有效範圍 `1..100`，排除 `0`/`255` 哨兵值；同時間戳穿戴優先於手機）。

#### A6. `steps`（步數）
- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 欄位**：

| 欄位 | 型別 | 狀態 | 說明與注意事項 |
| --- | --- | --- | --- |
| `time` | `number` | ✅ 已用 | 區間時間戳（解析器依 `tzOffsetMin` 對齊至本地整點聚合，同 `sid` 同秒取 `max`，多來源取穿戴最大流） |
| `steps` / `step` | `number` | ✅ 已用 | 步數 |
| `distance` | `number` | ⚪ 未用 | 該區間步行距離（公尺） |
| `calories` | `number` | ⚪ 未用 | 該區間步數關聯熱量（大卡） |

#### A7. `calories`（活動熱量）
- **外層**：`sid`, `key`, `time`, `zone_offset`, `update_time`
- **內部 `value` 欄位**：`{ "time": number, "calories": number }`（相容 `calorie`/`cal`，同 `steps` 以 `sid` 分流並依本地整點聚合）。

---

### Part B：實測有回傳但尚未串接的資料流（新功能開發寶庫）

以下 5 個 `key` 已在真實帳號上以 `get_latest_fitness_data` **實測確認會回傳結構化資料**：

| Key | 來源型態 | 有 `zone_offset` | 實測 `value` JSON 結構 | 潛在功能應用 |
| --- | --- | --- | --- | --- |
| **`weight`** | App / 體脂秤 | ✅ | `{ "time": number, "weight": number, "bmi": number }` | 自動同步體重連動更新 BMR、熱量與 Rockport VO₂ max，以及趨勢頁體重曲線（Issue #29 Item #5） |
| **`vitality`** | Wearable | ❌ | `{ "date_time": number, "latest_accumulated_vitality": number, "suggested_activity_type": number, "suggested_activity_duration": number }` | 小米活力值（7 天滾動活力評分）與建議活動參考 |
| **`training_load`** | Wearable | ✅ | `{ "date_time": number, "wtl_sum": number, "current_train_load_level": number }` | 小米手環原生每週訓練負荷（WTL）總分與等級，可與自算 TRIMP ACWR 交叉驗證 |
| **`valid_stand`** | Wearable | ✅ | `{ "start_time": number, "end_time": number }` | 每日有效站立小時數（久坐提醒／每小時達標格） |
| **`intensity`** | Wearable | ✅ | `{ "time": number }` | 中高強度活動分鐘時間戳（對應 WHO 每週 150 分鐘中高強度目標） |

---

### Part C：其他生態系 Key（視手環／體脂秤／帳號設定而定）

以下 Key 在部分進階手錶、小米體脂秤或開啟女性健康功能的帳號中可能出現（本次 Band 11 帳號探測無資料）：
- `body_composition` / `body_fat`（體脂率、肌肉量、水分、骨量 — 需綁定小米體脂秤）
- `wrist_temperature` / `skin_temperature` / `temperature`（夜間手腕皮膚溫度 — 支援溫感手錶）
- `menstruation` / `women_health`（生理週期追蹤）
- `blood_pressure`、`ecg`、`abnormal_heart_beat`（醫療／心律提醒類裝置）
- `single_spo2`（單次手動血氧量測）

---

## 7. 運動紀錄（Sport Records）欄位格式

來源端點：`POST /app/v1/data/get_sport_records_by_time`

### 外層 Envelope
`sid`, `key`, `category`, `time`, `zone_offset`, `update_time`, `watermark`（`watermark` 未使用）。

常見 `key | category` 組合：
- `outdoor_running | running`、`indoor_running | running`
- `outdoor_walking | walking`、`indoor_walking | walking`
- `outdoor_riding | outdoor_riding`、`indoor_riding`
- `pool_swimming | swimming`、`free_training`、`hiking`、`badminton`、`yoga`、`elliptical`、`rowing`

### 內部 `value` 完整欄位（實測 + 韌體相容）

| 欄位 | 型別 | 狀態 | 說明與注意事項 |
| --- | --- | --- | --- |
| `start_time` / `end_time` / `time` | `number` | ✅ 已用 | 運動起訖 Unix 秒數 |
| `duration` | `number` | ✅ 已用 | 運動總秒數 |
| `distance` | `number` | ✅ 已用 | 總距離（公尺） |
| `calories` | `number` | ✅ 已用 | 活動消耗熱量（kcal） |
| `avg_hrm` / `max_hrm` / `min_hrm` | `number` | ✅ 已用 | 平均／最高／最低心率（相容 `avg_hr`/`max_hr`/`min_hr`） |
| `avg_pace` | `number` | ✅ 已用 | 平均配速（秒／公里） |
| `max_speed` | `number` | ✅ 已用 | 最高速度（km/h） |
| `steps` / `avg_cadence` | `number` | ✅ 已用 | 總步數與平均步頻（spm） |
| `sport_type` | `number` | ✅ 已用 | 小米內部運動類型代碼（如 `1` = 戶外跑步） |
| `hrm_warm_up_duration` / `hrm_fat_burning_duration` / `hrm_aerobic_duration` / `hrm_anaerobic_duration` / `hrm_extreme_duration` | `number` | ✅ 已用 | 5 區心率停留秒數 |
| `rise_height` / `fall_height` | `number` | ✅ 已用（視機型） | 累計爬升／下降海拔（公尺；亦相容 `elevation_gain`/`total_ascent`/`ascent` 等；供 VO₂ max 過濾爬坡） |
| `aerobic_effect` / `anaerobic_effect` | `number` | ✅ 已用（視機型） | 有氧／無氧訓練效果（0.0–5.0；相容 `*_train_effect`） |
| `recover_time` / `recovery_time` | `number` | ✅ 已用（視機型） | 裝置建議恢復小時數（1–168） |
| `avg_stride` | `number` | ✅ 已用 | 平均步幅（自動判斷 `0.3–2.5` 為公尺轉 cm，或 `30–250` 直接為 cm） |
| `avg_ground_contact_time` | `number` | ✅ 已用（視機型） | 觸地時間（ms，有效範圍 `100..600`） |
| `timezone` | `number` | ✅ 已用 | 15 分鐘刻度時區（如 `32` = `UTC+8`） |
| `min_height` / `max_height` / `avg_height` | `number` | ⚪ 未用 | 最低／最高／平均海拔高度（公尺；**實測 Band 11 即使無 `rise_height` 也會回傳這三欄！**） |
| `min_pace` / `max_pace` | `number` | ⚪ 未用 | 最快／最慢配速（秒／公里） |
| `max_cadence` | `number` | ⚪ 未用 | 最高步頻（spm） |
| `proto_type` / `version` / `cloud_course_source` | `number` | ⚪ 未用 | 協定與課程來源版本中繼資料 |
| `target_value` | `object` | ⚪ 未用 | 運動前設定的目標值（距離／時間／熱量） |
| `did` | `string` | 🔒 **PII 禁用** | 裝置唯一識別碼，嚴禁記錄或傳送 |

---

## 8. 裝置來源清單（Source List）與型號解析

來源端點：`POST /app/v1/source/get_source_list`（`{ "page_size": 20 }`）

### 單筆 `list[]` 實測結構

| 欄位 | 型別 | 狀態 | 敏感度 | 說明 |
| --- | --- | --- | --- | --- |
| `model` | `string` | ✅ 已用 | 公開 | MIoT 公開型號代號（如 `miwear.watch.q66gln`、`miwear.watch.p65gln`） |
| `status` | `number` | ✅ 已用 | 公開 | `1` = 目前啟用／主要綁定裝置 |
| `create_time` / `update_time` | `number` | ✅ 已用 | 公開 | 綁定與最後更新時間戳（用來挑選最新啟用裝置） |
| `sid` / `identifier` | `string` | ⚪ 忽略 | 🔒 敏感 | 裝置 ID／識別碼 |
| `name` / `alias` | `string` | ⚪ 忽略 | 🔒 敏感 | 含使用者自訂裝置暱稱，絕不送出 |
| `detail` | `object` | ⛔ **嚴禁存取** | 🔒 **高機密** | 含 `mac`, `random_mac`, `sn`, `token`, `beaconkey`, `encrypt_key`, `irq_key`, `peripheral_id`, `phone_id`, `fw_ver`, `last_bind_time` |

### 型號命名規律（`packages/core/src/miclient/deviceModels.ts`）
格式為 `<vendor>.watch.<series><suffix>`（如 `miwear.watch.q66gln`）：
- **常見系列碼**：`m66`/`n66`/`o66`/`q66` = Smart Band 8/9/10/11、`p67` = Band 10 Pro、`m65`/`n65`/`o65`/`p65` = Redmi Watch 3/4/5/6、`n62`/`o62`/`p62` = Xiaomi Watch S3/S4/S5。
- **常見後綴**：`cn`/`gl`（地區）、`nfc`/`gln`/`n`（NFC）、`tc`/`glt`（陶瓷版）、`u`（全金屬）、`lte`/`m`/`esim`（eSIM）。

---

## 9. 同步引擎策略與 Agent 除錯速查表

### 同步視窗設計（`packages/core/src/sync/engine.ts`）

- **增量同步（`sinceSec` 有值）**：
  - 高頻流（`heart_rate`, `single_heart_rate`, `spo2`, `stress`, `single_stress`）：從 `min(sinceSec, lastHrDataSec) - 6h` 開始拉，避免手環延遲上傳時被空同步永久跳過。
  - 小時聚合流（`steps`, `calories`）：對齊到 `floorToLocalHourSec(min(startOfLocalDaySec, hrStartSec))` 並再往前多拉 1 小時緩衝，最後丟棄 `< aligned` 的舊小時桶。
  - 低頻流（`sleep*`, `resting_heart_rate`, `sport_records`）：至少涵蓋過去 **48 小時**。
  - 裝置型號：增量同步若已有 `knownDeviceModel`，直接跳過 `/app/v1/source/get_source_list`。
- **關鍵流 vs 非關鍵流**：
  - `critical: true`：`heart_rate`、`sleep`、`watch_night_sleep`、`steps`（任一失敗則整批同步報錯）。
  - `critical: false`：其餘資料流失敗會收集進 `failedStreams` 供退避重試，不阻斷主畫面更新。

### 未來 Agent 除錯速查表

| 症狀 | 常見根因 | 解法與檢查點 |
| --- | --- | --- |
| OTP 送出一直回 `code 2` | 1. 舊的 host-only `identity_session` 遮蔽新 `.xiaomi.com` Cookie<br>2. 重寄／驗證前又重呼叫 `/identity/list` 導致 session 輪換 | 檢查 `SimpleCookieJar.SINGLE_VALUED_AUTH_COOKIES` 與 `sessionWarmed` 旗標 |
| 手機號碼登入驗證後失敗 | 小米導向 `/fe/service/setEmail` 強制綁定安全信箱 | 檢查 `isSecuritySetupInterstitialUrl()` 引導使用者先去 `account.xiaomi.com` 綁信箱 |
| `clientSign` 驗證失敗／STS 沒給 `serviceToken` | 64-bit `nonce` 被 `JSON.parse` 截斷精度，或未用獨立 `stsJar` | 確認透過 `extractRawNonce(rawText)` 取原始字串 |
| 登入成功但全部資料 0 筆 | 帳號註冊在 `cn`，實際 Mi Fitness 資料在 `sg` | 確認 `discoverRegion()` 跑過且依 `maxTime` 選出正確分片 |
| `Auth2/end` 回傳 HTTP 200 HTML | 小米偶發回傳 `"Xiaomi Account - Tips"` 中繼頁 | `followStsRedirects` 內建重試一次同 URL |
| 睡眠時數永遠顯示 8 小時（480m） | 誤讀 `sleep_duration`（目標）而非 `duration`（實際） | 必須讀取 `duration` |
| Band 11 沒有顯示夜間呼吸頻率 | 實測 Band 11 欄位為 `avg_breath`，若 parser 僅查 `avg_breath_rate` 會漏抓 | 在 `parsers.ts` 的 `numField` 候選加入 `'avg_breath'` |
| 步數或熱量變成約兩倍 | 未過濾 `xiaomiwear_app` / `hlth.gen_*` 手機鏡像流 | 確認 `isPhoneStream(entry.sid)` 與每小時 `sid` 分桶邏輯 |
| 本機 QA 測試需要真實 API 驗證 | 不可直接改動 `data/` | 複製 `~/.config/miband-pulse-qa/`（若存在）至 repo 外暫存目錄唯讀載入，用完立即 `rm -rf` |
