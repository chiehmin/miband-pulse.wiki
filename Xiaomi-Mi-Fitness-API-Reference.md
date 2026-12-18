# Xiaomi Mi Fitness API & Authentication Protocol Reference

> **Language:** **English** · [繁體中文](Xiaomi-Mi-Fitness-API-Reference-zh-TW) · [简体中文](Xiaomi-Mi-Fitness-API-Reference-zh-CN)
>
> **Audience:** Developers and AI Coding Agents building new features, adding data streams, or debugging Xiaomi Passport authentication and Mi Fitness cloud sync.
> **Verification Basis:** Compiled directly from `packages/core/src/miclient/`, automated protocol test suites, and read-only live schema probes against `sg.hlth.io.mi.com` (Xiaomi Smart Band 11).

---

## Table of Contents

- [1. Overview, Source Map & Privacy Guardrails](#1-overview-source-map--privacy-guardrails)
- [2. Regional Shards & Auto-Discovery](#2-regional-shards--auto-discovery)
- [3. Xiaomi Passport Login, Dual-Channel OTP & Session Refresh](#3-xiaomi-passport-login-dual-channel-otp--session-refresh)
- [4. Encrypted Transport & Signing Protocol (hlth.io.mi.com)](#4-encrypted-transport--signing-protocol-hlthiomicom)
- [5. Cloud API Endpoints Reference](#5-cloud-api-endpoints-reference)
- [6. Fitness Data Keys & Payload Schemas (Used & Unused)](#6-fitness-data-keys--payload-schemas-used--unused)
- [7. Sport / Workout Records Schema](#7-sport--workout-records-schema)
- [8. Device Source List & Model Resolution](#8-device-source-list--model-resolution)
- [9. Sync Engine Strategy & Agent Debugging Playbook](#9-sync-engine-strategy--agent-debugging-playbook)

---

## 1. Overview, Source Map & Privacy Guardrails

### Source File Map

| File | Responsibility |
| --- | --- |
| `packages/core/src/miclient/auth.ts` | Xiaomi Passport password login, image captcha, dual-channel OTP (Email/SMS), STS exchange, `refreshSession`, `discoverRegion`, `SimpleCookieJar` |
| `packages/core/src/miclient/crypto.ts` | Pure-JS (zero Node-only deps) MD5, SHA-1, SHA-256, Skipped-RC4 (drops first 1024 bytes), `buildEncryptedRequest`, `decryptMiResponseText`, `computeClientSign` |
| `packages/core/src/miclient/client.ts` | `MiDataClient`: concurrency limiter (≤ 6), HTTP 429/5xx exponential backoff + `Retry-After`, encrypted POST, pagination & chunked time-range fetches |
| `packages/core/src/miclient/http.ts` | Portable `MiHttpTransport` interface, RFC-6265 `splitSetCookieHeaders`, Node/Browser `fetchHttpTransport` |
| `packages/core/src/miclient/parsers.ts` | Stream parsers, phone-mirror (`sid`) filtering, overlapping sleep/workout clustering, timezone normalization, device model sanitization |
| `packages/core/src/miclient/deviceModels.ts` | MIoT wearable model slug (e.g., `miwear.watch.q66gln`) to marketing name table and generalized series-prefix rules |
| `packages/core/src/miclient/types.ts` | `MiCredentials`, parsed record types, region normalization (`normalizeMiRegion`, `miHealthHost`) |
| `packages/core/src/sync/engine.ts` | Incremental/full sync windows, critical vs optional stream isolation, auto `passToken` refresh & region fallback |
| `packages/mobile/src/native/capacitorHttpTransport.ts` | Android/iOS native `MiHttp` Capacitor plugin bridge |

### Why Mobile Uses the Native `MiHttp` Plugin (Instead of WebView `fetch`)

1. **Bypasses WebView CORS** when talking directly to `account.xiaomi.com` and `*.hlth.io.mi.com`.
2. **Preserves raw body text & 64-bit integer `nonce`**: Xiaomi prefixes JSON with `&&&START&&&` and returns 64-bit integer `nonce` values exceeding `Number.MAX_SAFE_INTEGER`; intermediate auto-JSON parsing corrupts them.
3. **Exact `redirect: 'manual'` and isolated `SimpleCookieJar`**: Required to inspect `Location`, `Set-Cookie`, and `extension-pragma` headers on every hop without WebView cookie interference.

### Security & Privacy Guardrails (Mandatory for All Agents)

- **Never log, commit, or transmit secrets/PII**: `passToken`, `serviceToken`, `ssecurity`, `userId`, `cUserId`, passwords, emails, phone numbers, `did`, `sn`, `mac`, `random_mac`, `beaconkey`, `encrypt_key`, `irq_key`, `token`, user-editable device `alias`, or GPS coordinates.
- **Public device model whitelist**: Telemetry must pass `sanitizeDeviceModel()` (strictly 3-segment public slugs such as `miwear.watch.q66gln`, rejecting virtual phone/app sources).
- **Never mutate `data/`**: For read-only diagnostics against local QA databases, copy to a temporary directory outside the repo and delete the copy immediately afterward.

---

## 2. Regional Shards & Auto-Discovery

Mi Fitness partitions user health data across **6 regional shards**:

| Region Code | Health API Host | Common Countries (`normalizeMiRegion`) |
| --- | --- | --- |
| `cn` | `hlth.io.mi.com` | China Mainland (`cn`) |
| `sg` | `sg.hlth.io.mi.com` | Taiwan (`tw`), Hong Kong (`hk`), Macau (`mo`), Singapore (`sg`), Japan (`jp`), Korea (`kr`), SE Asia, AU/NZ (default fallback) |
| `us` | `us.hlth.io.mi.com` | United States (`us`), Canada (`ca`), Mexico (`mx`), Brazil (`br`) |
| `de` | `de.hlth.io.mi.com` | Europe (`de`, `gb`/`uk`, `fr`, `es`, `it`, `nl`, `pl`, `se`, etc.) |
| `ru` | `ru.hlth.io.mi.com` | Russia (`ru`) |
| `i2` | `i2.hlth.io.mi.com` | India (`in` / `i2`) |

### Region Resolution Pitfalls

1. **STS URL parameter precedence (`extractRegionFromUrl`)**: Prefer `p_idc` (actual datacenter, e.g. `Singapore` → `sg`, `China` → `cn`, `Germany`/`Europe` → `de`) over `p_ur` (registration country), then fall back to hostname.
2. **Stale `cn` shard trap**: Many Taiwan/global accounts still report `cn` from Passport login (and may hold years-old legacy records on `cn`) while their active band syncs to `sg`.
3. **Parallel discovery (`discoverRegion`)**:
   - Probes all 6 shards concurrently via `fetchLatest(['sleep', 'heart_rate', 'steps'], 3)` with a `5s` per-shard timeout.
   - Once any shard returns data within the last 7 days, starts a `1s` grace window (`freshGraceMs`) for other fast shards and selects the shard with the **newest `maxTime`**.
   - Never migrates away from `loginRegion` to an arbitrary empty shard on transient timeout.
   - During `refreshSession`, preserve the already-known `region` instead of re-probing all 6 shards; only re-run `discoverRegion` on full (non-incremental) syncs returning zero recent records.

---

## 3. Xiaomi Passport Login, Dual-Channel OTP & Session Refresh

### Shared Constants

- **Service ID (`sid`)**: `miothealth`
- **STS Callback**: `https://sts-hlth.io.mi.com/healthapp/sts`
- **Passport Domain**: `https://account.xiaomi.com`
- **User-Agent**:
  ```text
  APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
  ```
- **JSON Hijack Prefix**: Strip leading `&&&START&&&` (`stripXiaomiJsonPrefix`) before parsing Passport JSON responses.
- **Device ID**: `wb_` + 12 random hex bytes stored as `.xiaomi.com` cookie `deviceId`.

### End-to-End Authentication Sequence

```mermaid
sequenceDiagram
    participant App as MiBand Pulse
    participant Pass as account.xiaomi.com
    participant STS as sts-hlth.io.mi.com

    App->>Pass: 1. GET /pass/serviceLogin?sid=miothealth&_json=true
    Pass-->>App: _sign, qs, callback

    App->>Pass: 2. POST /pass/serviceLoginAuth2 (user, hash=MD5_UPPER(pwd), _sign, qs, callback[, captCode])
    alt Direct success (code=0, location, ssecurity, nonce)
        App->>STS: 4. GET location + &clientSign=...&_userIdNeedEncrypt=true (fresh stsJar)
        STS-->>App: 302 + Set-Cookie: miothealth_serviceToken
    else Graphic Captcha (code=87001, captchaUrl)
        App->>Pass: GET captchaUrl (store header/cookie ick)
        App->>Pass: Retry Step 2 with captCode & ick cookie
    else 2FA OTP Challenge (notificationUrl)
        App->>Pass: 3a. GET notificationUrl (follow <= 6 redirects -> authStart)
        App->>Pass: 3b. GET /identity/list?sid=miothealth&context=... (CALL ONCE PER SESSION!)
        Pass-->>App: flag (4=Phone / 8=Email), options[], Set-Cookie: identity_session
        App->>Pass: 3c. GET /identity/auth/verify{Phone|Email}?_flag={4|8}&_json=true
        Pass-->>App: maskedPhone / maskedEmail
        App->>Pass: 3d. POST /identity/auth/send{Phone|Email}Ticket (_flag, retry, icode, ick)
        Note over App,Pass: On code=87001: auto-fallback to other channel or prompt inline captcha
        App->>Pass: 3e. POST /identity/auth/verify{Phone|Email} (_flag, ticket, trust=true, ick)
        Pass-->>App: code=0, location (/identity/result/check)
        App->>Pass: 3f. Follow location -> /pass/serviceLoginAuth2/end
        Pass-->>App: 302 + Header: extension-pragma={ssecurity} + STS location
        App->>STS: GET STS location -> Set-Cookie: miothealth_serviceToken
    end
```

### Battle-Tested Quirks & Pitfalls

1. **64-bit `nonce` precision loss (`extractRawNonce`)**:
   - Passport returns 64-bit integer `nonce` values (e.g. `1077953830783154176`) that lose precision under JS `JSON.parse()`.
   - Always regex-extract the raw digits (`/"nonce"\s*:\s*"?(-?\d+)"?/`) from raw response text before computing:
     ```text
     clientSign = Base64(SHA-1("nonce=" + rawNonceString + "&" + ssecurity))
     ```
2. **Host-only vs domain cookie shadowing (`SimpleCookieJar`)**:
   - Xiaomi frequently issues an older `identity_session` / `ick` / `step1Token` / `passToken` / `userId` / `cUserId` as host-only on `account.xiaomi.com` and then issues a fresh value on `.xiaomi.com`.
   - Under RFC-6265 specificity rules, the stale host-only cookie shadows the refreshed `.xiaomi.com` cookie and causes OTP verification to fail with **`code 2`**.
   - `SimpleCookieJar` evicts all sibling `*.xiaomi.com` entries whenever any of these 6 `SINGLE_VALUED_AUTH_COOKIES` is updated, and deletes cookies whose value is empty or `"EXPIRED"`.
3. **Never re-call `/identity/list` (`sessionWarmed` guard)**:
   - Re-requesting `/identity/list` after sending an OTP rotates `identity_session` and invalidates the 6-digit code the user already received.
4. **Phone-login security setup interstitials**:
   - Some phone-only accounts return `{ code: 0, flag: 0, options: [], retrieveType: "bind", location: ".../identity/set/security/info/strat" }` from `/identity/list`.
   - When `options` is empty and the identifier looks like a phone number (or URL has `flag=4`), try SMS (`flag=4`) first.
   - If post-OTP redirects land on `/fe/service/setEmail`, `/pass2/userinfo/start`, or `/identity/set/security/info`, instruct the user to sign in once at `account.xiaomi.com` to bind a recovery email.
5. **Send-OTP Captcha (`code 87001`) & Channel Fallback**:
   - Sending SMS or resending tickets often returns `code 87001` with `captchaUrl`. On initial login (`allowChannelFallback: true`), try the alternate channel first; otherwise fetch `captchaUrl` (capturing `ick`) and resend with `icode` + `ick`.
   - Reject `verifyEmailOtp()` locally if `ticketSent === false`.
6. **5-Stage Post-OTP Finalization Chain**:
   - **Attempt 0**: Follow `obj.location` (or `/identity/result/check`) with `stopOnServiceToken=false` through `/pass/serviceLoginAuth2/end` to capture `extension-pragma` (`{"ssecurity":"..."}`) + STS `serviceToken`.
     - **Quirk**: `/pass/serviceLoginAuth2/end` occasionally responds with HTTP 200 HTML `"Xiaomi Account - Tips"` on the first GET; immediately re-GETting the same URL yields the `302` + `extension-pragma`.
   - **Attempt 1**: `POST /pass/loginStep2` (when `step1Token` + `_sign`/`qs`/`callback` are present).
   - **Attempt 2**: `GET /pass/serviceLogin?sid=miothealth&_json=true&...` on the trusted cookie jar.
   - **Attempt 3**: `POST /pass/serviceLoginAuth2` using the fresh triplet from Attempt 2.
   - **Attempt 4**: Direct `refreshSession()` if `passToken` + `userId` cookies were set.
7. **Common OTP Error Codes**:
   - `70014`: Incorrect or expired code (keep session alive).
   - `2`: Rejected, rate-limited, or `identity_session` stale (keep session alive).
   - `87001`: Captcha required (fetch `captchaUrl` + `ick`).
   - `66108`: Verification channel unavailable (drop flag from `availableFlags`).
8. **Session Refresh (`refreshSession`)**:
   - `GET https://account.xiaomi.com/pass/serviceLogin?sid=miothealth&_json=true&callback=...&d={deviceId}` with `.xiaomi.com` cookies `deviceId`, `userId`, `passToken`.
   - Verify `re-pass-token` header (`=== MD5_UPPER(oldPassToken)`) before accepting a rotated `passToken`. Preserve `region` and `cUserId`.

---

## 4. Encrypted Transport & Signing Protocol (`hlth.io.mi.com`)

All `https://{healthHost}/app/v1/...` calls use encrypted form-encoded `POST` requests.

### Headers & Cookies

```http
POST https://sg.hlth.io.mi.com/app/v1/data/get_fitness_data_by_time
Content-Type: application/x-www-form-urlencoded
User-Agent: APP/com.xiaomi.miwatch.pro APPV/3.49.1 iosPassportSDK/4.2.64 iOS/18.7.8 MK/aVBob25lMTQsMw== DEVT/aVBob25l DEVS/aU9T BRA/QXBwbGU= L/en_US miHSTS
Cookie: serviceToken=<serviceToken>; cUserId=<cUserId>; PassportDeviceId=<deviceId>; locale=en; auth_key=rwelJuWBFJxmbMKD
```

> Falls back to `userId=<userId>` if `cUserId` is absent. Constant `auth_key = rwelJuWBFJxmbMKD`.

### Cryptographic Construction (`packages/core/src/miclient/crypto.ts`)

Given `path`, Base64 `ssecurity`, and `plaintext = JSON.stringify(payload)`:

1. **`_nonce` (12 bytes)**: `randomBytes(8) || uint32_be(floor(nowSec / 60))` → Base64.
2. **`signedNonce`**: `Base64(SHA-256(Base64Decode(ssecurity) || Base64Decode(_nonce)))`.
3. **`SkippedRC4`**: Standard RC4 initialized with `Base64Decode(signedNonce)` that **discards the first 1024 bytes of keystream** before XORing.
4. **Form fields**:
   ```text
   rc4_hash_plain = Base64(SHA-1("POST&" + path + "&data=" + plaintext + "&" + signedNonce))
   rc4_hash__     = Base64(SkippedRC4(signedNonce, UTF8(rc4_hash_plain)))
   data           = Base64(SkippedRC4(signedNonce, UTF8(plaintext)))
   signature      = Base64(SHA-1("POST&" + path + "&data=" + data + "&rc4_hash__=" + rc4_hash__ + "&" + signedNonce))
   ```
5. **Response decryption**: `UTF8(SkippedRC4(signedNonce, Base64Decode(responseText.trim())))` → `JSON.parse`.

### Error Handling & Backoff (`MiDataClient`)

- **Plaintext HTTP 200 JSON errors**: Invalid sessions can return unencrypted `{"code": ...}` with HTTP 200; inspect `bodyText.startsWith('{')` before attempting RC4 decryption.
- **Auth expiration signals**: HTTP `401`/`403`, API `code` in `{401, 403, -1}`, messages matching `/auth|token|login|expired/i`, or HTML/non-JSON decrypted output → throw `MiAuthExpiredError`.
- **Retries & rate limiting**: Up to 3 attempts on HTTP `408/429/500/502/503/504`, empty body, or transient socket/timeout errors (1 attempt for `<= 5s` discovery probes); honors `Retry-After` on HTTP 429 (capped at 10s) + random jitter; max `6` concurrent requests per client.

---

## 5. Cloud API Endpoints Reference

All decrypted responses share the envelope `{ "code": 0, "message": "ok", "result": ... }`.

| Endpoint | Request Body | Response `result` Shape | Notes |
| --- | --- | --- | --- |
| `POST /app/v1/data/get_fitness_data_by_time` | `{ key, start_time, end_time, reverse: true, next_key? }` | `{ data_list: [...], has_more, next_key }` | ~2,200 rows/page (~8–10s/page). Use `fetchAllByTimeChunked()` (1–3d windows) for dense streams. Guard against repeated `next_key`. |
| `POST /app/v1/data/get_latest_fitness_data` | `{ params: [{ key, limit }, ...] }` | `{ data_list: [...] }` or `Array<...>` (items may contain nested `data_list`) | Batch multiple keys in one round-trip; used for `discoverRegion` and `resting_heart_rate`. |
| `POST /app/v1/data/get_sport_records_by_time` | `{ start_time, end_time, limit: 50, next_key? }` | `{ sport_records: [...], has_more, next_key }` | Paginated workout records. |
| `POST /app/v1/source/get_source_list` | `{ page_size: 20 }` | `{ list: [...] }` | Bound wearables & virtual sources. **Strip `detail` PII!** |

**Confirmed 404 endpoints on `sg.hlth.io.mi.com` (do not use):**
- `/app/v1/user/get_user_info` → HTTP 404
- `/app/v1/data/get_sport_report` → HTTP 404

---

## 6. Fitness Data Keys & Payload Schemas (Used & Unused)

### Common Record Envelope & Rules

Each item in `data_list` contains `sid`, `key`, `time` (epoch sec), optional `zone_offset` (seconds, e.g. `28800` = `UTC+8`), `update_time`, and `value` (**stringified JSON**).

- **Phone/virtual stream detection (`isPhoneStream`)**: `hlth.gen_*`, `mihlth.xiaomi.fitness.*`, `xiaomiwear_app`, `xiaomiwear_app_manually`, `*.phone`, `*.app`, `*.manually`. Hardware wearable streams always take precedence over phone mirrors.
- **Timezone normalization (`normalizeTzOffsetMin`)**: `zone_offset` is in **seconds** (multiples of 900, `-43200..50400`); JSON `timezone`/`tz` is in **15-minute ticks** (`-48..+56`, e.g. `32` → `+480m`). When one is `0` (firmware bug) and the other is valid non-zero, prefer the non-zero offset.

---

### Part A: Currently Synced & Used Streams

#### A1. `heart_rate` & `single_heart_rate`
- Envelope: `sid`, `key`, `time`, `zone_offset`, `update_time`
- `value`: `time` (✅), `bpm`/`hr` (✅, `25..240`), `type` (⚪ unused measurement type enum).

#### A2. `resting_heart_rate`
- Envelope: `sid`, `key`, `time`, `update_time` (**no `zone_offset` on envelope**)
- `value`: `date_time`/`time` (✅), `bpm`/`hr` (✅, `30..130`, wearable preferred over phone).

#### A3. `sleep` / `watch_night_sleep` / `watch_daytime_sleep`
> Newer wearables (e.g. Band 11) write overnight sleep exclusively to `sleep`; older devices/naps may use `watch_night_sleep` / `watch_daytime_sleep`.

All **40 live-verified `sleep` JSON fields**:

| Field | Type | Status | Notes |
| --- | --- | --- | --- |
| `bedtime` / `wake_up_time` | `number` | ✅ Used | Actual sleep start/end (also accepts `start_time`/`end_time`) |
| `bed_timestamp` / `out_bed_timestamp` | `number` | ✅ Used | In-bed / out-of-bed timestamps for SOL; **filter `0` sentinels** and `> 12h` deltas |
| `duration` | `number` | ✅ Used | **Actual asleep minutes** |
| `sleep_duration` | `number` | ⚠️ Trap | **User's target sleep goal (e.g. `480`), NOT actual duration!** |
| `sleep_deep_duration` / `sleep_light_duration` / `sleep_rem_duration` / `sleep_awake_duration` | `number` | ✅ Used | Stage durations in minutes |
| `sleep_efficiency` | `number` | ✅ Used | Efficiency percentage (`1..100`) |
| `items` | `Array<{start_time, end_time, state}>` | ✅ Used | Stage timeline: `2=Light`, `3=Deep`, `4=REM`, `5=Awake`. Gaps `>= 60s` filled as `state: 5` |
| `avg_hr` | `number` | ✅ Used | Overnight avg HR (`0` sentinel rejected; `25..220`) |
| `avg_hrv` / `min_hrv` / `max_hrv` | `number` | ✅ Used | Overnight HRV stats in ms (`0` sentinel rejected; `5..300`) |
| `hrv_analysis_timestamp` | `number` | ✅ Used | HRV analysis epoch sec |
| `timezone` / `tz` | `number` | ✅ Used | 15-min ticks (`32` = `UTC+8`) |
| **`avg_breath`** | `number` | ⚠️ **Live Discovery** | **Actual overnight respiratory rate field on Band 11!** (Currently `parsers.ts` checks `avg_breath_rate`/`breath_rate`/`respiratory_rate` — add `'avg_breath'`!) |
| `avg_breath_rate` / `breath_quality` | `number` | ✅ Used (some models) | Alternate breath rate & quality score (`1..100`) |
| `awake_count` | `number` | ⚪ Unused | Firmware WASO awakening count |
| `bed_duration` | `number` | ⚪ Unused | Total time in bed (minutes) |
| `device_bedtime` / `device_wake_up_time` | `number` | ⚪ Unused | Raw device-detected sleep bounds prior to manual edits |
| `min_hr` / `max_hr` | `number` | ⚪ Unused | Overnight min/max HR |
| `avg_spo2` / `min_spo2` / `max_spo2` | `number` | ⚪ Unused | Overnight SpO₂ summary |
| `hrv_median` / `hrv_std` | `number` | ⚪ Unused | Overnight HRV median & standard deviation |
| `hrv_lower_quantile` / `hrv_middle_quantile` / `hrv_upper_quantile` | `number` | ⚪ Unused | Overnight HRV quartiles (Q1/Q2/Q3) |
| `hrv_base_min` / `hrv_base_max` | `number` | ⚪ Unused | Xiaomi's personal HRV baseline band |
| `has_stage` / `has_rem` / `is_uncomplete` | `boolean` | ⚪ Unused | Stage availability & settlement flags |
| `version` / `sleep_algorithm_version` | `number` | ⚪ Unused | Schema & firmware sleep algorithm versions |

#### A4. `spo2` (& `single_spo2`)
- `value`: `{ "time": number, "spo2": number }` (✅, `70..100`).

#### A5. `stress` & `single_stress`
- `value`: `{ "time": number, "stress": number }` (✅, `1..100`; rejects `0`/`255` sentinels; wearable preferred).

#### A6. `steps`
- `value`: `time` (✅), `steps`/`step` (✅), **`distance`** (⚪ unused, meters), **`calories`** (⚪ unused, kcal). Aggregated per local wall-clock hour per `sid` (supports UTC+5:30 / UTC+5:45).

#### A7. `calories`
- `value`: `{ "time": number, "calories": number }` (✅, same per-`sid` hourly aggregation as `steps`).

---

### Part B: Live-Verified Unused Streams (Ready for Future Features)

All 5 keys below returned real structured data on `get_latest_fitness_data`:

| Key | Source | `zone_offset` | Verified `value` Schema | Feature Opportunities |
| --- | --- | --- | --- | --- |
| **`weight`** | App / Scale | ✅ | `{ "time": number, "weight": number, "bmi": number }` | Auto-sync weight for BMR/Calories/VO₂ max & weight trend (Issue #29 Item #5) |
| **`vitality`** | Wearable | ❌ | `{ "date_time": number, "latest_accumulated_vitality": number, "suggested_activity_type": number, "suggested_activity_duration": number }` | Xiaomi 7-day rolling Vitality score & activity suggestions |
| **`training_load`** | Wearable | ✅ | `{ "date_time": number, "wtl_sum": number, "current_train_load_level": number }` | Native Weekly Training Load (WTL) cross-check alongside TRIMP ACWR |
| **`valid_stand`** | Wearable | ✅ | `{ "start_time": number, "end_time": number }` | Hourly standing achievement tracking |
| **`intensity`** | Wearable | ✅ | `{ "time": number }` | Moderate-to-vigorous intensity minute timestamps |

---

### Part C: Device/Feature-Dependent Ecosystem Keys

Present only when corresponding hardware/settings are active: `body_composition`, `body_fat`, `wrist_temperature` / `skin_temperature`, `menstruation` / `women_health`, `blood_pressure`, `ecg`, `abnormal_heart_beat`, `single_spo2`.

---

## 7. Sport / Workout Records Schema

Endpoint: `POST /app/v1/data/get_sport_records_by_time`
Envelope: `sid`, `key`, `category`, `time`, `zone_offset`, `update_time`, `watermark` (unused).

| Field | Type | Status | Notes |
| --- | --- | --- | --- |
| `start_time` / `end_time` / `time` / `duration` | `number` | ✅ Used | Epoch seconds & duration in seconds |
| `distance` / `calories` | `number` | ✅ Used | Distance (m) & active kcal |
| `avg_hrm` / `max_hrm` / `min_hrm` | `number` | ✅ Used | HR stats (also accepts `*_hr`) |
| `avg_pace` / `max_speed` | `number` | ✅ Used | Pace (sec/km) & max speed (km/h) |
| `steps` / `avg_cadence` / `sport_type` | `number` | ✅ Used | Steps, cadence (spm), internal sport code |
| `hrm_warm_up_duration`, `hrm_fat_burning_duration`, `hrm_aerobic_duration`, `hrm_anaerobic_duration`, `hrm_extreme_duration` | `number` | ✅ Used | 5-zone HR seconds |
| `rise_height` / `fall_height` | `number` | ✅ Used (model-dep) | Ascent/descent meters (used to filter hilly runs from VO₂ max) |
| `aerobic_effect` / `anaerobic_effect` | `number` | ✅ Used (model-dep) | Training Effect `0.0–5.0` |
| `recover_time` / `recovery_time` | `number` | ✅ Used (model-dep) | Recovery hours (`1..168`) |
| `avg_stride` / `avg_ground_contact_time` | `number` | ✅ Used | Stride (`0.3–2.5m` normalized to cm, or `30–250cm`); GCT (`100–600ms`) |
| `timezone` | `number` | ✅ Used | 15-min ticks (`32` = `UTC+8`) |
| `min_height` / `max_height` / `avg_height` | `number` | ⚪ Unused | Altitude stats (m) — **present on Band 11 even when `rise_height` is absent** |
| `min_pace` / `max_pace` / `max_cadence` | `number` | ⚪ Unused | Peak/slowest pace (sec/km) & peak cadence |
| `proto_type` / `version` / `cloud_course_source` / `target_value` | `number`/`object` | ⚪ Unused | Protocol & workout target metadata |
| `did` | `string` | 🔒 **PII — Forbidden** | Device unique ID; never log or transmit |

---

## 8. Device Source List & Model Resolution

Endpoint: `POST /app/v1/source/get_source_list` (`{ "page_size": 20 }`).

- **Safe public fields used**: `model` (e.g. `miwear.watch.q66gln`), `status` (`1` = active), `create_time`, `update_time`.
- **Sensitive fields — NEVER log or transmit**: `sid`, `identifier`, `name`, `alias`, and the entire `detail` object (`mac`, `random_mac`, `sn`, `token`, `beaconkey`, `encrypt_key`, `irq_key`, `peripheral_id`, `phone_id`, `fw_ver`, `last_bind_time`).
- **Model resolution (`deviceModels.ts`)**: Exact map first, then generalized `<vendor>.watch.<series><suffix>` prefix matching across `miwear`, `mijia`, `lchz`, and `hmpace`.

---

## 9. Sync Engine Strategy & Agent Debugging Playbook

### Incremental Sync Windows (`packages/core/src/sync/engine.ts`)

- **Dense streams** (`heart_rate`, `single_heart_rate`, `spo2`, `stress`, `single_stress`): `min(sinceSec, lastHrDataSec) - 6h` so delayed band uploads are never permanently skipped after empty scheduled syncs.
- **Hourly rollups** (`steps`, `calories`): aligned to `floorToLocalHourSec(min(startOfLocalDaySec, hrStartSec))`, queried `1h` earlier to compensate for Xiaomi's boundary clipping, then filtered to `>= aligned`.
- **Low-frequency streams** (`sleep*`, `resting_heart_rate`, `sport_records`): at least `48h` lookback.
- **Critical vs optional**: `heart_rate`, `sleep`, `watch_night_sleep`, `steps` are `critical: true`; all others fail softly into `failedStreams`.

### Quick Debugging Cheat Sheet

| Symptom | Root Cause | Fix / Check |
| --- | --- | --- |
| OTP verify always returns `code 2` | Stale host-only `identity_session` shadowing `.xiaomi.com`, OR `/identity/list` called twice | Check `SimpleCookieJar.SINGLE_VALUED_AUTH_COOKIES` and `sessionWarmed` |
| Phone login fails after OTP | Xiaomi redirects to `/fe/service/setEmail` requiring recovery email binding | Check `isSecuritySetupInterstitialUrl()` guidance |
| STS fails / no `serviceToken` | 64-bit `nonce` corrupted by `JSON.parse()` or reused Passport cookie jar | Use `extractRawNonce(rawText)` and isolated `stsJar` |
| Login succeeds but 0 data returned | Passport returned `cn`, active band data lives on `sg` | Verify `discoverRegion()` selects shard with highest `maxTime` |
| `Auth2/end` returns HTTP 200 HTML | Intermittent `"Xiaomi Account - Tips"` page | `followStsRedirects` retries the same URL once automatically |
| Sleep always shows 8h (`480m`) | Read `sleep_duration` (target) instead of `duration` (actual) | Always use `duration` |
| Band 11 shows no breath rate | Band 11 uses `avg_breath` instead of `avg_breath_rate` | Add `'avg_breath'` to `parsers.ts` `numField` lookup |
| Steps/calories ~2× too high | Phone mirror (`xiaomiwear_app` / `hlth.gen_*`) summed with band | Check `isPhoneStream()` and per-`sid` hourly bucketing |
