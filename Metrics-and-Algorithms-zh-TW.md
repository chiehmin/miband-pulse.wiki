# 健康指標與演算法詳解

> [English](Metrics-and-Algorithms) · **繁體中文** · [简体中文](Metrics-and-Algorithms-zh-CN)

MiBand Pulse 的每一項健康指標皆在 `@miband-pulse/core`（`packages/core/src/analytics/`）中以完全透明、可重現的公式計算。無論是自架 Docker／Node.js 伺服器、iOS／Android 原生 App 還是線上 Demo，全部共用同一套核心引擎，確保「今日（Today）」與「趨勢（7D / 30D / 60D）」數值 100% 一致。

---

## 0. 共用參數、60 天基準與資料清洗

在計算每日分數之前，系統會先對小米雲端原始資料進行標準化與清洗（`dashboard.ts`、`parsers.ts`、`sleep.ts`）。

### 最大心率（HRmax）
若使用者未在設定自訂最大心率（允許範圍 `120–230 bpm`），採用 **Tanaka et al. (2001)** 公式：

```math
\mathrm{HR}_{\max} = \mathrm{round}\left(208 - 0.7 \times \mathrm{clamp}(\mathrm{Age}, 12, 100)\right)
```

### 靜息心率（RHR）三層解析優先序
每個本地日期依以下順序取得（`resolveRestingHr`）：
1. **手環回報靜息心率**：優先採用小米雲端 `resting_heart_rate` 欄位。
2. **夜間主睡眠加權平均心率**：若無顯式欄位，取當日最長夜間睡眠區段（總長 ≥ 180 分鐘，含分段睡眠合併）的時長加權平均心率（限 `25–220 bpm`）。
3. **全日心率第 10 百分位（P10）備援**：須滿足全天心率時間跨度 ≥ 6 小時且涵蓋 ≥ 12 個不同分鐘桶（先以每分鐘取平均，避免運動時的逐秒密集採樣把 P10 拉偏）。若皆不足則為 `null`。

### 夜間 HRV
嚴格取當日醒來日期下「**夜間主睡眠區段（≥ 180 分鐘）**」內含有 `avgHrvMs`（有效範圍 `5–300 ms`）的時長加權平均作為當日夜間 HRV，避免白天午睡干擾夜間恢復指標。

### 滾動 60 天個人基準線
計算任意目標日 `d` 的指標時，HRV 與 RHR 個人基準線嚴格取前 60 天 **`[d - 60天, d - 1天]`**（**不含當日 `d` 本身**，避免當日數值汙染自己的基準線）。`Today` 與 `Trends` 使用完全一致的逐日滾動回填邏輯（包含 RHR 三層備援、逐日 VO₂ max 校正與睡眠視窗），切換 7D / 30D / 60D 不會出現任何分數跳動。

### 睡眠去重與跨午夜分段睡眠合併
- **先跨午夜合併、再歸屬日期**：系統會先在完整連續時間軸上完成重疊去重與分段睡眠合併（間隔 ≤ 3 小時），最後再依「整段睡眠最終醒來時間」歸入該本地日期；避免半夜醒來後跨過午夜繼續睡時被硬拆成兩天。
- **重疊紀錄去重（`dedupeStoredSleepRows`）**：小米雲端可能同時存在 `sleep` 與 `watch_night_sleep` 兩條紀錄；只要重疊率 ≥ 50% 或起點差距 ≤ 5 分鐘就會合併，優先保留含 HRV 與睡眠分期的紀錄，並從次要紀錄補齊缺少的 HRV、平均心率、分期資料與較完整的起訖時間邊界；未配戴手環的日子則保留手機端睡眠備援紀錄。
- **分段夜眠合併（`groupSleepEpisodes`）**：相鄰睡眠紀錄間隔 ≤ 3 小時會視為同一段連續睡眠（例如半夜醒來 30 分鐘後繼續睡），避免把其中一段誤判成午睡。
- **主睡眠 vs. 午睡**：僅取當日最長且總長 ≥ 180 分鐘（3 小時）的單一區段作為夜間主睡眠；同日其餘較短或次要區段皆以白天午睡權重（`35%`）計入。

### 跨時區事件歸屬（`tzOffsetMin`）
每筆睡眠紀錄、運動紀錄與時間序列資料皆保留小米端錄製當下的本地 UTC 偏移量（`tzOffsetMin`）。歷史醒來日期、入睡／起床時間、作息規律性與運動紀錄一律以**事件發生地的當地時間**歸屬與顯示，避免跨時區飛行後回看紀錄時發生跨日錯位或時鐘偏移。

---

## 1. 恢復度 Recovery Score（0–100）

**程式碼：** `packages/core/src/analytics/recovery.ts`

衡量自主神經與身體相對於「**你自己的滾動 60 天基準**」的恢復狀態，而非與陌生人的平均值比較。

### 組成權重

| 組成指標 | 預設權重 | 計算方式 | 標準差下限（σ min） |
| --- | --- | --- | --- |
| **夜間 HRV** | **45%** | 自然對數空間 Z-score（`ln(RMSSD)`，Plews / Buchheit） | `0.12`（對數空間） |
| **靜息心率（RHR）** | **30%** | 反向 Z-score（低於平常均值 = 恢復較佳） | `2.5 bpm` |
| **睡眠分數** | **25%** | 直接帶入當日睡眠分數（`0–100`） | — |

若當日缺少 HRV 或 RHR（例如舊款手環無夜間 HRV），系統會將剩餘有效項目的權重**自動正規化至 100%**；若三項皆尚未同步（例如凌晨還沒睡覺），回傳 `score: null, zone: 'pending'`（等待睡眠）。

### Z-Score 計算
以 60 天樣本標準差 `s = max(σ_min, SD_(n-1))` 計算：

```math
z_{\mathrm{HRV}} = \frac{\ln(\mathrm{HRV}_{\mathrm{today}}) - \mu_{\ln\mathrm{HRV}}}{s_{\ln\mathrm{HRV}}}, \qquad z_{\mathrm{RHR}} = \frac{\mu_{\mathrm{RHR}} - \mathrm{RHR}_{\mathrm{today}}}{s_{\mathrm{RHR}}}
```

前兩天尚不足 **3 晚**有效基準時，HRV／RHR 分項維持中性 `70` 分，避免第 2 天因單一前日樣本造成 Z-score 斷崖劇烈震盪；只要任一有效基準項目累積天數 `< 7 天`，仍標記 `calibrating: true`（基準校正中）。此外，介面顯示的 HRV 基準均值與 `hrvDeltaPct` 一律採**幾何平均** `exp(mean(ln HRV))` 計算，確保增減百分比的正負號永遠與 `ln(HRV)` Z-score 一致（消除 Jensen 不等式導致的正負號矛盾）。

### 非對稱 Z-Score 分數映射（`zScoreToSubScore`）
將 `z` 限制在 `[-2.5, +2.0]`，個人基準值（`z = 0`）對應 `70` 分；負向斜率（`-26/σ`）比正向（`+15/σ`）更陡峭，讓生病、飲酒或過度疲勞能確實落入紅區：

```math
\mathrm{SubScore}(z) = \begin{cases} \mathrm{round}\left(\mathrm{clamp}(70 + 15z,\; 5,\; 100)\right), & z \ge 0 \\ \mathrm{round}\left(\mathrm{clamp}(70 + 26z,\; 5,\; 100)\right), & z < 0 \end{cases}
```

| Z-Score（`z`） | `+2.0σ` | `+1.5σ` | `0σ`（平常均值） | `-1.0σ` | `-1.5σ` | `-2.5σ` |
| --- | --- | --- | --- | --- | --- | --- |
| **分項分數** | `100` | `93` | `70` | `44` | `31` | `5` |

### 夜間血氧扣分與分區
- 僅採**夜間主睡眠視窗內**的血氧讀數計算**中位數**，且須滿足至少 **`3` 筆有效讀數**（避免白天單筆手環鬆動誤測造成恢復度無端扣分）。若夜間中位數 `< 94%`，扣除異常血氧懲罰：

```math
\mathrm{Penalty}_{\mathrm{SpO}_2} = \min\left(15,\; \mathrm{round}\left((94 - \mathrm{SpO}_{2,\mathrm{median}}) \times 5\right)\right)
```

- 最終分數限制於 **`1–100`**：
  - **綠燈（`67–100`）**：狀態極佳，適合安排高強度訓練或進階負荷。
  - **黃燈（`34–66`）**：狀態平穩，適合中度有氧或常規活動。
  - **紅燈（`1–33`）**：恢復偏低，建議以休息或低強度恢復為主。

### 7 日 HRV 平衡狀態（`calculateHrvStatus`）
為了區分單晚波動與連續數天的自主神經趨勢，**趨勢頁（Trends）** HRV 卡片另以近 7 晚 `ln(RMSSD)` 幾何均值對照 60 天 MAD-Winsorized 個人基準的**最小有意義變化（SWC = 0.5 SD，Plews / Buchheit）**：
- **校準條件**：近 7 天至少有 `≥ 3` 晚且 60 天先前基準累積 `≥ 14` 晚有效 HRV（未滿則顯示 `calibrating`）。
- **分級門檻**（以 $z_{7\mathrm{d}} = (\mu_{7\mathrm{d},\ln\mathrm{HRV}} - \mu_{60\mathrm{d},\ln\mathrm{HRV}}) / s_{60\mathrm{d},\ln\mathrm{HRV}}$ 判定）：
  - `balanced`（平衡）：`-0.5 ≤ z_7d ≤ +1.0`（涵蓋正向體能進步，不誤報失衡）
  - `unbalanced_low`（略低）：`-1.0 ≤ z_7d < -0.5`
  - `low`（偏低）：`z_7d < -1.0`
  - `unbalanced_high`（偏高）：`z_7d > +1.0`（副交感飽和觀察）

---

## 2. 心血管運動負荷 Strain（0–100% / 0–21）

**程式碼：** `packages/core/src/analytics/strain.ts`

以全天連續心率資料套用 **Banister (1991) 指數 TRIMP 模型** 並做對數壓縮，量化當日累積心血管負荷。

### 步驟一：心率儲備與分性別 Banister TRIMP
相同時間戳取最高心率去重。逐點積分時具備兩層防呆：
- **離腕與高頻邊界防呆**：與上一筆心率間隔 `> 15 分鐘`（`900 秒`）時，僅計入單筆取樣切片（運動逐秒模式依相鄰 `< 60 秒` 採樣間距推算，否則計 `1 分鐘`），避免離腕內插或逐秒邊界膨脹。
- **低頻監測平滑**：間隔介於 `1–15 分鐘` 時，時間上限為 `min(10, gapSec / 60)` 分鐘，並採前後兩點的**中點心率** `(prev + cur) / 2`，防止單一瞬間高點膨脹整個區間。
- **心率儲備比例**（若當日無有效靜息心率，優先使用 60 天個人 RHR 基準，最後才退回預設 `RHR = 60`）：

```math
\%\mathrm{HRR} = \mathrm{clamp}\left(\frac{\mathrm{HR} - \mathrm{RHR}}{\max(40,\; \mathrm{HR}_{\max} - \mathrm{RHR})},\; 0,\; 1.05\right)
```

僅在 `%HRR > 0.25` 時累積負荷，並在 `0.25–0.50` 之間套用**平滑二次斜坡權重**（由 `0.12` 平滑升至 `1.0`），兼顧日常走動並消除階梯跳變：

```math
t = \min\left(1,\; \frac{\%\mathrm{HRR} - 0.25}{0.25}\right), \qquad w = 0.12 + 0.88\,t^2
```

```math
\Delta\mathrm{TRIMP} = \Delta t_{\min} \times w \times \%\mathrm{HRR} \times a \cdot e^{k \cdot \%\mathrm{HRR}}
```

| 性別 | `a` | `k` |
| --- | --- | --- |
| 男性 | `0.64` | `1.92` |
| 女性 | `0.86` | `1.67` |
| 其他／未指定 | `0.75` | `1.80` |

### 步驟二：對數壓縮（`0–100%` 與 `0–21` 指數）
越接近極限越難推高，符合人體體能負荷的邊際遞增特性：

```math
\mathrm{Strain\%} = \min\left(100,\; \frac{\ln(1 + \mathrm{TRIMP} / 14)}{\ln(1 + 240 / 14)} \times 100\right), \qquad \mathrm{StrainIndex} = \mathrm{round}_1\left(\frac{\mathrm{Strain\%}}{100} \times 21\right)
```

| 日常情境參考 | Raw TRIMP | Strain % | Strain 指數（`0–21`） |
| --- | --- | --- | --- |
| 靜態上班日 | `5–10` | `10–19%` | `2.2–4.0` |
| 快走 40 分鐘／輕度訓練 | `25–45` | `35–49%` | `7.4–10.3` |
| Zone 2–3 慢跑 45–60 分鐘 | `60–120` | `57–78%` | `12.0–16.3` |
| 高強度耐力賽／長距離騎行 | `180–240+` | `91–100%` | `19.1–21.0` |

### 五大心率區間（分鐘）— Karvonen `%HRR`
依 **Karvonen 心率儲備（`%HRR`）**（Swain & Leutholtz 1997；ACSM）分區累計，與 TRIMP、VO₂ max、Flex-HR 統一採用相同儲備心率基準，避免靜息心率較低者在日常步行時被誤計入有氧區間：
- **Zone 1（暖身／輕鬆）**：`50–60% HRR`
- **Zone 2（有氧／燃脂）**：`60–70% HRR`
- **Zone 3（節奏／有氧強化）**：`70–80% HRR`
- **Zone 4（乳酸閾值）**：`80–90% HRR`
- **Zone 5（無氧／VO₂ max）**：`≥ 90% HRR`

---

## 3. 睡眠分數與動態睡眠需求

**程式碼：** `packages/core/src/analytics/sleep.ts`

### 動態睡眠需求（Process S 恆定調節）
從你在設定頁自訂的每日目標睡眠（`baseSleepNeedMin`，預設 `450 分鐘 = 7h 30m`）出發，依前一日睡眠債（上限 `+90m`）與前一日負荷（上限 `+45m`）動態加成：

```math
\mathrm{SleepNeed} = \mathrm{BaseNeed} + \mathrm{clamp}\left(\mathrm{round}(0.4 \times \mathrm{PriorDeficit}),\; 0,\; 90\right) + \mathrm{StrainAdd}
```

```math
\mathrm{StrainAdd} = \begin{cases} 0, & \mathrm{PriorStrain\%} \le 40 \\ \min\left(45,\; \mathrm{round}\left(\dfrac{\mathrm{PriorStrain\%} - 40}{60} \times 45\right)\right), & \mathrm{PriorStrain\%} > 40 \end{cases}
```

### 夜間睡眠與白天午睡規則
- **僅有午睡的日子**（無 ≥ 3 小時主睡眠）維持 `score: null`，避免短短小睡造成恢復度誤判紅燈；午睡以 `35%` 折抵睡眠債，並於睡眠卡片切換為專屬「僅有日間小睡」檢視。
- 有主睡眠時，白天午睡以 **`35%` 有效權重**計入有效總睡眠：

```math
\mathrm{EffectiveDuration} = \mathrm{OvernightMin} + \mathrm{round}(0.35 \times \mathrm{NapMin})
```

- **當地入睡／起床區間與午睡清單**：`calculateSleepAnalysis` 會同步輸出 `bedtimeTs`、`wakeTimeTs`、`tzOffsetMin`、`primaryDurationMin`、`napMin`、`napCreditMin` 與依時間排序的 `naps[]`（`SleepNapSummary`）。卡片上的入睡／起床時間（`HH:MM → HH:MM`）與各段午睡起訖皆嚴格依錄製當晚的 `tzOffsetMin` 顯示當地時鐘時間，跨時區旅行不會跑偏，同時維持夜間四階段比例僅由主睡眠計算。

### 睡眠分數公式（三項加權＋時長上限錨定）
令達成率 `r = min(1, EffectiveDuration / max(180, SleepNeed))`：

1. **時長達成率（70%）**：超線性曲線，避免睡不滿時分數虛高：

```math
S_{\mathrm{dur}} = r^{1.85} \times 100
```

2. **修復性深眠＋REM 結構（20%）**：深眠（`20%`）與 REM（`23%`）改對照**實際已分期睡眠時長**（`StagedMin = Deep + Light + REM`，Ohayon et al. 2004 成人 PSG 常模），消除前日睡眠債在時長與結構兩端重複扣分的問題（手環未記錄分期時退回 `S_dur`）：

```math
S_{\mathrm{deep}} = \min\left(100,\; \frac{\mathrm{DeepMin}}{0.20 \times \mathrm{StagedMin}} \times 100\right), \qquad S_{\mathrm{REM}} = \min\left(100,\; \frac{\mathrm{REMMin}}{0.23 \times \mathrm{StagedMin}} \times 100\right)
```

```math
S_{\mathrm{stage}} = \begin{cases} 0.5\,S_{\mathrm{deep}} + 0.5\,S_{\mathrm{REM}}, & \mathrm{StagedMin} > 0 \\ S_{\mathrm{dur}}, & \text{no stage breakdown} \end{cases}
```

3. **連續性與睡眠效率（10%）— Ohayon et al. (2017) NSF 共識**：效率以 `75% → 0`、`85% → 50`（NSF 良好門檻）、`95%+ → 100` 計分，並對超過 `20 分鐘` 的夜醒總長（`WASO`，上限扣 20）、超過 `30 分鐘` 的入睡耗時（`SOL`，每分扣 0.5，上限扣 15）及超過 `1 次` 的夜醒次數（每次扣 5，上限扣 15）適度扣分；合併分段夜眠時亦會把中間清醒空檔納入計算：

```math
S_{\mathrm{cont}} = \max\left(0,\; \mathrm{clamp}\left(\frac{\mathrm{Efficiency} - 75}{20} \times 100,\; 0,\; 100\right) - P_{\mathrm{WASO}} - P_{\mathrm{SOL}} - P_{\mathrm{awk}}\right)
```

4. **最終分數**（維持時長天花板 `min(100, round(100r + 2))`，確保只睡 5 小時不會因高效率拿到 90 分）：

```math
\mathrm{SleepScore} = \mathrm{round}\left(\mathrm{clamp}\left(0.70\,S_{\mathrm{dur}} + 0.20\,S_{\mathrm{stage}} + 0.10\,S_{\mathrm{cont}},\; 0,\; \min(100,\; \mathrm{round}(100r + 2))\right)\right)
```

### 夜間心率最低點時機（`calculateOvernightHrDip`）
當夜間連續心率覆蓋主睡眠視窗（`≥ 3 小時`）達 `50%` 以上且具 `≥ 12` 筆樣本（分佈於 `≥ 4` 個 15 分鐘區段）時，系統以 15 分鐘中位數平滑濾除光學單點毛刺，找出真正夜間心率最低點所在位置：
- **前半夜回落（`≤ 50%`）**：副交感神經快速主導，代表恢復節奏良好。
- **中段回落（`51–75%`）**：一般正常的夜間心率穩定曲線。
- **延後回落（`> 75%`）**：心率整夜偏晚才降到谷底，常見於宵夜、晚間劇烈運動、飲酒或身體負荷偏高。

---

## 4. 訓練負荷平衡（ACWR）與每日建議負荷區間

**程式碼：** `packages/core/src/analytics/trainingLoad.ts`

### 急慢性訓練負荷比（ACWR）— 零偏差 Williams (2017) EWMA
採用 **零偏差指數加權移動平均（Bias-Corrected EWMA）** 並於 `Today`、`Trends`、`Activity` 統一回溯 **56 天**（第 56 天殘餘權重 `< 2%`），徹底消除等權 7 天滾動平均因 7 天前重訓練掉出視窗造成的「斷崖倒掛（Eclipse Effect）」：
- **衰減常數**：急性負荷 $\lambda_a = 2 / (7 + 1) = 0.25$、慢性體能基準 $\lambda_c = 2 / (28 + 1) \approx 0.06897$。
- **零偏差正規化**：累計 $S_t = \lambda x_t + (1 - \lambda) S_{t-1}$ 與 $W_t = \lambda + (1 - \lambda) W_{t-1}$，取 $\mathrm{EWMA}_t = S_t / W_t$，消除短期歷史被 Day 1 單日運動量錨定拉偏的問題，並隨天數增加收斂為標準 Williams (2017) EWMA。
- **未配戴空檔政策**：連續 `≤ 7` 天未配戴暫停衰減（避免短途旅行／充電空檔在回戴後誤報過度訓練）；連續超過 `7` 天未配戴起以 `0` 負荷正常衰減以反映真實退訓。
- **當日未滿保護**：若今天尚未到晚上 `20:00` 且心率跨度 `< 16 小時`，比較「截至昨日 EWMA」與「含今日半天 EWMA」並採較高急性負荷，避免早上剛起床就被拉低 25%。
- **校正門檻（鎖定近 28 天）**：需在近 28 天內累積滿 **`14` 個配戴日**且近 7 天至少 **`4` 個配戴日**才脫離校準狀態（滿 8 天起顯示早期倍數）。
- **計算公式**（分母下限 `8` 避免極低活動量時比例劇烈震盪）：

```math
\mathrm{ACWR} = \frac{\mathrm{acuteTrimp7d}}{\max(8,\; \mathrm{chronicTrimp28d})}
```

| 狀態 | 條件 | 意義 |
| --- | --- | --- |
| `calibrating` | `28天配戴日 < 14` **或** `7天配戴日 < 4` | 累積穩定配戴基礎資料中 |
| `overreaching` | `ACWR > 1.35` **且** `acuteTrimp7d ≥ 20` | 短期負荷暴衝，注意過度訓練與疲勞累積 |
| `undertraining` | `ACWR < 0.80` **或** `acuteTrimp7d < 12` | 負荷低於長期水準 |
| `productive` | `1.00 ≤ ACWR ≤ 1.35`（且 `acuteTrimp7d ≥ 12`） | 最佳漸進式進步區間 |
| `maintaining` | `0.80 ≤ ACWR < 1.00`（且 `acuteTrimp7d ≥ 12`） | 穩定維持既有體能 |

- **每週有氧分鐘數**：最近 7 天 `Zone 2 + Zone 3 + Zone 4 + Zone 5` 分鐘數總和，對標 WHO 建議目標 **`150 分鐘／週`**。

### 每日目標負荷建議（Target Strain）
依據當日恢復度分區與 ACWR 護欄動態產生：

| 恢復度狀態 | 基礎目標區間（`Strain%`） | 對應指數（`0–21`） |
| --- | --- | --- |
| 綠燈高檔（`≥ 85`） | `55–75%` | `11.6–15.8` |
| 綠燈（`67–84`） | `50–70%` | `10.5–14.7` |
| 黃燈（`34–66`） | `30–50%` | `6.3–10.5` |
| 紅燈（`1–33`） | `0–25%` | `0.0–5.3` |
| 校正中／等待睡眠 | `35–55%` | `7.4–11.6` |

- **身體異常雷達強制減量護欄**：當[身體異常雷達（Health Monitor）](#8-身體異常雷達health-monitor)判定 `recommendRest: true`（`status === 'alert'`）且非 `pending` 狀態時，今日建議負荷區間將強制覆寫為 **`0–25%`（`0.0–5.3`）**，標記 `loadAdjustment: 'capped'` 並顯示 `health_alert_rest` 優先休息建議。
- **過度負荷降速護欄**：若 `overreaching` 且非紅燈，建議區間上下限同步調降 `-10%`（`capped`）。
- **負荷偏低提醒**：若 `undertraining` 且為綠燈，標記 `boost` 鼓勵安排有氧運動。

---

## 5. 心肺適能（推估 VO₂ max 與體能年齡）

**程式碼：** `packages/core/src/analytics/fitness.ts`

MiBand Pulse **完全依據近 60 天真實戶外有氧運動**推估 VO₂ max（`mL/kg/min`），**不靠靜息心率硬猜**（避免天生靜息心率低的人拿到假高分，或停止運動後分數反而暴升）。

### 前置條件與「忘記停錶」防呆
1. 需具備有效 60 天靜息心率基準（`30 ≤ RHR < HRmax − 20`）。
2. **五區心率覆蓋率防呆**：當手環有回傳心率區間時長（`sum(zonesSec) > 0`），要求該趟運動在有效運動心率區間（暖身至極限區）的佔比達到對應門檻——**戶外跑步須 `≥ 65%`**、**戶外快走須 `≥ 35%`**（快走心率較貼近中低區間）：

```math
\frac{\mathrm{warmup} + \mathrm{fatBurn} + \mathrm{aerobic} + \mathrm{anaerobic} + \mathrm{extreme}}{\mathrm{durationSec}} \ge \theta_{\mathrm{mode}} \qquad (\theta_{\mathrm{run}} = 0.65,\; \theta_{\mathrm{walk}} = 0.35)
```

若跑完忘記按停止、坐著或散步很久導致心率掉回暖身區以下，該趟異常紀錄會自動被排除。

### 雙模式純運動校正

#### 優先模式一：平地戶外跑步（`running_calibrated`）
取近 60 天內最新最多 **10 趟**合格平地戶外跑步，依**由舊到新時間順序**套用鉗制 EWMA 平滑（`α = 0.30`，前 2 趟取平均錨定、單趟變動上限 `±2.5 mL/kg/min`），進步時比等權中位數更即時跟上，遇單趟悶熱或疲勞跑也能穩健濾除離群值。

| 檢核項目 | 條件 |
| --- | --- |
| 運動類型 | 含 `running`，排除 `trail`（越野）、`indoor`/`treadmill`（跑步機）、`mountain`、`cross_country`、`hike`、`walk` |
| 時長與距離 | `≥ 15 分鐘`（`900 秒`）**且** `≥ 1.5 km`（`1500 m`） |
| 平均速度 | `90–350 m/min`（時速 `5.4–21.0 km/h`，涵蓋超慢跑／輕鬆跑至約 `11'06"/km`） |
| 步頻防呆 | 若手環有回報 `avgCadence`，須 `≥ 115 spm`（排除誤開跑步模式的散步） |
| 心率強度 | 心率儲備 `55% ≤ %HRR ≤ 98%` |
| 心率區間覆蓋 | `≥ 65%`（有回報區間時） |
| 平地地形防呆 | 當手環有回報爬升／下降時，自動排除起伏過大路線：累積爬升或下降 `> 30 m/km` 且總量 `≥ 50 m`，**或** 單向淨坡度 `|gain − loss| / distance > 2.0%` 且 `≥ 50 m`（會忽略 `> distanceM` 的 GPS 異常毛刺，無海拔資料之舊紀錄不受影響） |

**公式 — ACSM 跑步代謝耗氧公式（含慢跑區間經濟性補償）：**

傳統 ACSM 跑步公式（`0.200 × v + 3.5`）的官方驗證適用下限為 **`v ≥ 134 m/min`**（時速約 `8.0 km/h`，配速 `7'30"/km`）。在低於 `134 m/min` 的慢跑／超慢跑區間（`90–134 m/min`，約 `5.4–8.0 km/h`），因垂直振幅與煞車耗能較高，實際每公尺耗氧成本會略高於線性假設（Hall et al. 2004；Loftin et al. 2010）。為避免系統性低估慢跑者、同時完全不對 `≥ 7'30"/km` 的一般與進階跑者灌水，系統在 `90–134 m/min` 之間套用連續且嚴格單調的線性經濟性補償（於 `134 m/min` 為 `0.200` 平滑過渡至 `90 m/min` 的 `0.220`，最高 `+10%`）：

```math
c(v) = \begin{cases} 0.200 & \text{if } v \ge 134\;\mathrm{m/min} \\ 0.200 + 0.020 \times \dfrac{134 - \max(90, v)}{134 - 90} & \text{if } 90 \le v < 134\;\mathrm{m/min} \end{cases}
```

```math
\mathrm{VO}_{2,\mathrm{pace}} = c(v) \times v_{\mathrm{m/min}} + 3.5
```

```math
\mathrm{VO}_2\max_{\mathrm{run}} = \mathrm{clamp}\left(3.5 + \frac{\mathrm{VO}_{2,\mathrm{pace}} - 3.5}{\%\mathrm{HRR}},\; 20,\; 78\right)
```

> **最大心率校正小提醒：** 年齡推估公式（`208 − 0.7 × Age`）的個體標準差約 `±10–12 bpm`。若你清楚自己在全力運動時實測過的最大心率，建議於 **「設定 → 自訂最大心率」** 填入，可讓 `%HRR` 與 `VO₂ max` 更貼合個人真實狀態。

#### 優先模式二：平地戶外快走（`walking_calibrated`）
當近 60 天內**沒有**合格戶外跑步時自動啟用，對最新最多 10 趟合格戶外快走獨立套用相同的由舊到新鉗制 EWMA 平滑。

| 檢核項目 | 條件 |
| --- | --- |
| 運動類型 | 含 `walk`，排除 `indoor`、`treadmill`、`trail`、`mountain`、`hike` |
| 時長與距離 | `≥ 15 分鐘`（`900 秒`）**且** `≥ 1.6 km`（`1600 m` ≈ 1 英里） |
| 平均速度 | `83–125 m/min`（時速 `5.0–7.5 km/h` 平地快走區間） |
| 心率強度 | 心率儲備 `30% ≤ %HRR ≤ 85%`（排除無強度的輕鬆逛街） |
| 心率區間覆蓋 | `≥ 35%`（有回報區間時） |
| 平地地形防呆 | 有回報海拔時排除坡度過大路線（`> 25 m/km` 且 `≥ 40 m`，或單向淨坡度 `> 2.0%` 且 `≥ 40 m`） |
| 個人資料條件 | 成人年齡 **`≥ 18 歲`** 且已在設定填寫真實體重（**`30–250 kg`**，絕不代用假體重） |

**公式 — Kline et al. (1987) Rockport 一英里快走公式：**

```math
\mathrm{VO}_2\max_{\mathrm{walk}} = \mathrm{clamp}\left(132.853 - 0.0769\,W_{\mathrm{lb}} - 0.3877\,\mathrm{Age} + 6.315\,S_{\mathrm{sex}} - 3.2649\,T_{1\mathrm{mi}} - 0.1565\,\mathrm{HR}_{\mathrm{avg}},\; 20,\; 62\right)
```

其中 `T_1mi = 1609.344 / v_(m/min)`（每英里分鐘數）、`S_sex` 為男性 `1`／女性 `0`／其他 `0.5`、`W_lb = W_kg × 2.20462262`。

#### 尚未校正狀態（`insufficient`）
若近 60 天完全沒有合格的戶外跑步或戶外快走，系統回傳 `vo2Max: null`、`fitnessAge: null`，卡片不顯示猜測分數，改提示使用者前往戶外跑步或快走 15 分鐘以上，並附上同齡良好參考範圍。

#### 運動紀錄明細單次 VO₂ max
每一筆運動紀錄皆透過共用函式 `estimateWorkoutVo2Max()` 評估，凡達標的戶外跑步或戶外快走都會直接在「運動紀錄明細」列上顯示該次單筆推估的 `VO₂ max`。

### FRIEND Registry 常模、分級與體能年齡
50 百分位線性年齡性別常模（`Norm(Age) = max(15, I − m × Age)`）：

| 性別 | 截距（`I`） | 斜率（`m`） |
| --- | --- | --- |
| 男性 | `54.4` | `0.38` |
| 女性 | `45.8` | `0.34` |
| 其他 | `50.1` | `0.36` |

- **體能年齡（Fitness Age）**：

```math
\mathrm{FitnessAge} = \mathrm{round}\left(\mathrm{clamp}\left(\frac{I - \mathrm{VO}_2\max}{m},\; \min(18, \mathrm{Age}),\; \max(80, \mathrm{Age})\right)\right)
```

- **分級對照**（與介面刻度條完全一致）：
  - **頂尖水準（Superior）**：`≥ 1.20 × Norm`
  - **優異（Excellent）**：`1.08–1.20 × Norm`
  - **良好（Good）**：`0.95–1.08 × Norm`
  - **普通（Fair）**：`0.82–0.95 × Norm`
  - **待加強（Poor）**：`< 0.82 × Norm`

---

## 6. 每日熱量消耗（活動消耗與基礎代謝 BMR）

**程式碼：** `packages/core/src/analytics/energy.ts`、`packages/core/src/analytics/dashboard.ts`

### 基礎代謝（BMR）— Mifflin–St Jeor (1990)
需於設定填寫身高（`cm`）與體重（`kg`）：

```math
\mathrm{BMR} = \mathrm{round}\left(10\,W_{\mathrm{kg}} + 6.25\,H_{\mathrm{cm}} - 5\,\mathrm{Age} + c_{\mathrm{sex}}\right), \qquad c_{\mathrm{sex}} = \begin{cases} +5, & \text{male} \\ -161, & \text{female} \\ -78, & \text{other} \end{cases}
```

### 心率活動消耗 — Flex-HR（Spurr 1988）＋ Keytel Eq2 (2005) ＋ 步行 NEAT
只要設定體重且有心率紀錄，即使沒按運動模式也能估算日常活動消耗：
1. **Flex-HR 門檻**：`FlexHR = max(95, round(RHR + 0.30 × max(40, HRmax − RHR)))`（無當日靜息心率時優先採 60 天個人基準，最後才退回 `60 bpm`）。`95 bpm` 下限可避免靜坐壓力、起身姿勢變化或咖啡因心率被灌水成運動消耗。
2. **睡眠區間排除與斷點處理**：系統會明確排除已確認的睡眠時段，避免睡夢中、室溫偏高或生病時心率上升被誤計為運動熱量；離腕超過 15 分鐘與 `1–15 分鐘` 間隔（上限 `10 分鐘` 採中點心率）皆與 Strain 模型完全一致。
3. **全面統一 Keytel et al. (2005) Equation 2（`kcal/min = kJ/min ÷ 4.184`）**：
   - 全程使用精度較高且對男女體重皆為正係數的含 VO₂ max 公式；若尚無運動校正後的 `VO₂ max ∈ [20, 85]`，自動代入同齡同性別 **FRIEND 常模中位數**，徹底消除校正前後約 50% 的跳變斷崖：
     - 男性：`-95.7735 + 0.634·HR + 0.404·VO₂max + 0.394·W_kg + 0.271·Age`
     - 女性：`-59.3954 + 0.450·HR + 0.380·VO₂max + 0.103·W_kg + 0.274·Age`
     - 其他性別取男女公式中點。
4. **過渡斜坡與淨心率消耗**：在超過 `FlexHR` 的前 `12 bpm` 內採線性漸入（`ramp = min(1, (HR − FlexHR + 1) / 12)`），再扣除該分鐘的基礎代謝 `BMR / 1440`：

```math
\mathrm{ActiveKcal}_{\mathrm{slice}} = \max\left(0,\; \mathrm{EE}_{\mathrm{Keytel}} - \frac{\mathrm{BMR}}{1440}\right) \times \mathrm{ramp} \times \Delta t_{\min}
```

5. **低心率非運動步行 NEAT**：針對低於 `FlexHR` 的日常步行，依 `nonExerciseSteps = max(0, dailySteps − steppingActiveMinutes × 95)` 以 `0.032 kcal/步 × (W_kg / 70)` 補計真實日常消耗；且排除騎行、游泳、重訓等非步行運動時段，避免高心率騎車把白天步行消耗歸零。

### 手環熱量整合與全日總消耗
- 當使用者有填寫體重且全日心率覆蓋 **`≥ 120 分鐘`** 時，系統直接信任校正後的 `HR + NEAT` 模型（`source: 'heart_rate'`），不再被手環靜態灌水值覆蓋；若當日存在完全無心率樣本涵蓋的獨立運動紀錄，仍會額外補計該筆運動熱量。
- 未填體重或當日配戴不足 2 小時時，退回 `deviceKcal = max(小米手環當日活動熱量, 當日所有運動紀錄熱量加總)`（`source: 'device'`）。
- `估計總消耗 = BMR + 活動消耗`。

---

## 7. 步數、血氧與運動明細摘要

**程式碼：** `packages/core/src/miclient/parsers.ts`、`packages/core/src/analytics/dashboard.ts`

- **手環優先逐小時聚合（步數與熱量）**：原始資料依本地整點分桶；同一小時內只要有實體手環紀錄，就會忽略手機鏡像來源（`mihlth.xiaomi.fitness.*`、`*.phone`、`*.app`），避免步數雙重計算；沒戴手環的時段仍保留手機步數作為備援。
- **每日步數目標**：預設 `8,000` 步，可在設定頁自由調整。
- **重疊運動去重**：若小米雲端同時同步多來源且時間顯著重疊的重複運動紀錄，系統會先去重再計算熱量、時長與 VO₂ max。
- **血氧 SpO₂**：今日卡片優先計算夜間主睡眠視窗內的血氧均值（若無主睡眠則退回全日均值），而恢復度低血氧扣分則嚴格採用主睡眠 `≥ 3` 筆讀數的中位數；運動明細透過單次區間查詢＋二分搜尋自動彙整與該次運動時間前後 `±30 分鐘` 重疊的血氧讀數（平均、最低、最高）。

---

## 8. 身體異常雷達（Health Monitor）

**程式碼：** `packages/core/src/analytics/healthMonitor.ts`、`packages/core/src/analytics/travel.ts`、`packages/core/src/analytics/trainingLoad.ts`

過度疲勞、免疫系統壓力或發燒感冒初期，往往會比自覺症狀**提早 1–2 天**反映在夜間生理數據上。`calculateHealthMonitor` 每天以滾動 **60 天 MAD 抗離群值個人基準線**（與恢復度共用 `computeStats`）同步掃描最多 **4 項夜間生理訊號**，並清楚分級為 `calibrating`（校準中）、`normal`（正常）、`watch`（留意身體變化）與 `alert`（建議減量休息）。

### 校準期與抗雜訊機制
- **首週防誤報保護（`MIN_BASELINE_DAYS = 7`）**：依個人基準計算 Z-score 的訊號（`rhr`、`hrv`）至少需累積 **7 晚有效歷史紀錄** 才會啟用，避免剛配戴第一週因樣本過少誤報。
- **MAD Winsorization 抗離群值（`computeStats`）**：當 60 天基準達 `≥ 7` 晚時，會先將超出 `median ± 3 × max(0.5 × minStd, 1.4826 × MAD)` 的極端夜截尾再計算 `μ` 與 `s = max(minStd, SD_(n-1))`，確保單晚發燒或手環鬆脫不會拉寬未來兩個月的標準差而掩蓋真正的異常。
- **夜間血氧中位數**：嚴格要求主睡眠視窗內具備 `≥ 3` 筆有效讀數並取中位數，過濾單筆翻身或配戴鬆動造成的誤判。

### 四項夜間生理訊號門檻

| 訊號（`key`） | 有效範圍 | 個人基準（`minStd`） | `elevated`（偏離） | `alert`（警示） |
| --- | --- | --- | --- | --- |
| **靜息心率（`rhr`）** | `30–130 bpm` | `≥ 7 天`（`2.5 bpm`） | `z ≥ +1.5` **且** `Δ ≥ +3.0 bpm` | `z ≥ +2.0` **且** `Δ ≥ +4.0 bpm` |
| **夜間 `ln(HRV)`（`hrv`）** | `5–300 ms` | `≥ 7 天`（`0.12`，對數空間） | `z ≤ −1.0` | `z ≤ −1.5` |
| **夜間血氧中位數（`spo2`）** | `70–100%`（`≥ 3` 筆） | 選配 `≥ 7 天`（`0.8%`） | `< 95%` | `< 94%` **或**（`≤ μ − 2.5` **且** `< 95.5%`） |
| **夜間呼吸頻率（`breath_rate`）** | `6–40 次/分` *（視裝置提供）* | 選配 `≥ 7 天`（`1.0 次/分`） | `≥ 20` **或**（`z ≥ +1.5` **且** `Δ ≥ +1.5`） | `≥ 21` **或**（`z ≥ +2.0` **且** `Δ ≥ +2.0`） |

> 夜間 HRV 的變化百分比 `delta` 係相對**幾何基準均值** `exp(μ_lnHRV)` 計算，確保畫面上的 `+` / `−` 號永遠與 `z_lnHRV` 方向一致。

### 整體狀態升級規則與原因代碼

令 `flagged` 代表狀態為 `elevated` 或 `alert` 的訊號、`alertSignals` 代表狀態為 `alert` 的訊號：

- **`alert`（「建議減量休息」，`recommendRest: true`）** — 符合下列**任一**條件即觸發：
  1. `rhr` 與 `hrv` 同時為 `alert`（`rhrAlert && hrvAlert`）；
  2. `spo2` 為 `alert`；
  3. 至少 `2` 項訊號為 `alert`（`alertSignals.length ≥ 2`）；或
  4. `z_RHR ≥ +2.5` **且** `flagged.length ≥ 2`。
- **`watch`（「留意身體變化」）** — 未達 `alert` 時，依是否處於跨時區飛行適應期判定：
  - **一般模式（`jetLagProtection = false`）**：`(rhrFlagged && hrvFlagged)` **或** `rhrAlert` **或** `breathAlert` **或** `z_lnHRV ≤ −2.0`。
  - **跨時區飛行保護（`jetLagProtection = true`）**：於偵測到跨越 `≥ 3 小時` 時區後的生理適應期間自動啟用（`travel.ts`），會過濾僅由 RHR／HRV 輕微波動引發的邊界 `watch` 雜訊，同時完整保留所有 `alert` 以及較強的 `watch` 條件（`breathAlert`、`z_RHR ≥ +2.5 ∧ Δ ≥ +6.0 bpm`、`z_lnHRV ≤ −2.5`，或 RHR／HRV 其中一項達 `alert` 且另一項達 `flagged`）。
- **`normal`（正常）**：至少有 1 項訊號完成評估，且未觸發 `alert` 或 `watch`。
- **`calibrating`（校準中）**：尚無任何訊號可評估（例如累積未滿 7 晚基準且無夜間血氧／呼吸頻率）。

觸發 `watch` 或 `alert` 時產生的 `reasonCodes`：
- 若 RHR 與 HRV 同時偏離則合併輸出 `rhr_hrv_strain`，否則個別輸出 `rhr_spike` / `hrv_drop`；並視情況附上 `low_spo2` 與 `breath_rate_elevated`。

### 跨時區飛行偵測與晝夜節律適應視窗（`travel.ts`）
`calculateTravelStatus` 持續追蹤每日錄製的 UTC 偏移量（`tzOffsetMin`），自動識別真正的跨時區長途飛行，同時免疫 1 小時日光節約時間切換、1–2 小時鄰近區域飛行（如台北↔東京）、單日轉機停留與單日韌體時區異常：
- **跨國際換日線最短相位差（`circularTzShiftMin`）**：於 24 小時環形時鐘上取最短有號位移 `(-720, +720]` 分鐘（例如台北 `UTC+8` → 洛杉磯 `UTC-8` 正確解析為向東 `+8h` 而非 `−16h`）。需相對**已建立之出發地基準時區**（前 30 天內至少 `≥ 2` 天，容許 `≤ 60 分鐘` 夏令時間差）偏移 **`≥ 3 小時`**，且最新資料距目標日不超過 `2 天`。
- **分方向適應天數（`2–7 天`）**：人體生理時鐘向東飛行（相位提前）較向西飛行（相位延後）更難適應（Eastman & Burgess 2009）：

```math
D_{\mathrm{adapt}} = \begin{cases} \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.2} \right\rceil,\; 2,\; 7\right), & \text{向東飛行 } (\Delta h > 0) \\[10pt] \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.5} \right\rceil,\; 2,\; 7\right), & \text{向西飛行 } (\Delta h < 0) \end{cases}
```

只要落在 `0 ≤ daysSinceArrival < D_adapt` 期間，身體異常雷達就會自動啟用 `jetLagProtection` 並於畫面顯示剩餘適應天數。

### 每日建議負荷連動與免責聲明
- 一旦判定 `recommendRest === true`（即 `status === 'alert'`）且非 `pending` 狀態，[每日目標負荷建議](#每日目標負荷建議target-strain)會自動將今日目標負荷鎖定為 **`0–25%`（`0.0–5.3`）**，標記 `loadAdjustment: 'capped'` 與 `adviceCode: 'health_alert_rest'`。
- **非醫療免責聲明**：身體異常雷達僅供日常健康趨勢與訓練減量參考，**並非醫療診斷工具**；若持續感到身體不適，請務必諮詢專業醫師。

---

## 9. 全天壓力與自研心率壓力模型（1–100）

**程式碼：** `packages/core/src/analytics/stress.ts`、`packages/core/src/analytics/dailyOverview.ts`、`packages/core/src/analytics/trends.ts`

小米原生的全天 PPG／HRV 壓力演算法常將多數清醒時段壓縮在「放鬆」低檔區間（約 `20–40`），難以分辨高張力工作日與放鬆休息日的晝夜變化。參考 **Whoop Stress Monitor** 的非運動自主神經心率原理，MiBand Pulse 預設採用自研的 **自主神經心率壓力引擎（`stressSource: 'autonomic'`）**，同時於 **設定 → 個人資料與每日目標** 保留一鍵切回小米手環原生壓力（`'device'`）的選項。`Today` 與 `Trends` 共用同一支 `resolveDailyStress` 管線，確保雙頁數值 100% 一致。

### 步驟一：個人基準、非運動排除視窗與自適應分桶（`deriveAutonomicStressSamples`）
- **前置條件**：需具備有效個人靜息心率基準 `RHR_base ∈ [30, 120] bpm`（優先採 60 天個人 RHR 基準均值，無則退回當日 RHR）、心率儲備 `HRR = HRmax − RHR_base ≥ 40 bpm`，以及至少 `≥ 3` 筆有效清醒心率（`30–230 bpm`）。
- **清醒平靜參考錨點（`CalmRef`）**：以略高於睡眠靜息心率的清醒靜坐心率為基準：

```math
\mathrm{CalmRef} = \mathrm{RHR}_{\mathrm{base}} + 0.08 \times \mathrm{HRR}
```

- **嚴格睡眠與運動排除機制**（防止運動心率或半夜醒來被誤判成白天壓力）：
  1. **完整睡眠包絡排除**：直接排除主睡眠與白天午睡的完整起訖包絡區間（`extractSleepEnvelopeIntervalsForDate`），避免凌晨短暫清醒滲漏進全天壓力曲線。
  2. **已記錄運動 ＋ 跨午夜 EPOC 恢復緩衝**：排除昨日與今日所有已記錄運動的 `[startTime − 2 分鐘, endTime + 45 分鐘]`，避免運動後過量耗氧（EPOC）心率偏高造成誤報。
  3. **未開運動模式之高強度活動與冷卻保護**：若該小時步數 `≥ 3,000 步/小時`，或區段內 `max(HR) ≥ RHR_base + 0.50 × HRR` 且同時滿足 `hourlySteps ≥ 1,000` 或 `median(HR) ≥ RHR_base + 0.50 × HRR`，則自動排除該區段；若 `max(HR) ≥ RHR_base + 0.60 × HRR`（中高強度未紀錄運動），會再額外排除其後 **15 分鐘冷卻期**。
- **依手環心率採樣頻率自適應分桶**：系統自動偵測當日清醒心率間隔中位數 `Δt_med`：

| 偵測到的清醒心率採樣間隔（`Δt_med`） | 時間桶寬度（`binMin`） | 每桶最少樣本數 |
| --- | --- | --- |
| `≤ 3 分鐘`（1 分鐘連續監測） | **`15 分鐘`** | `3` |
| `3–12 分鐘`（5–10 分鐘週期監測） | **`30 分鐘`** | `2` |
| `> 12 分鐘`（30 分鐘稀疏監測） | **`60 分鐘`** | `2` |

### 步驟二：第 25 百分位下界心率（`p25`）、步數爬升補償與連續平滑
每個有效清醒時間桶皆以 **第 25 百分位下界心率（`HR_p25`）** 取代平均值，因此短暫起身、爬一層樓梯或單點光學雜訊不會製造假壓力尖峰，而**持續性的交感神經緊繃**則會穩定抬升整段下界心率。

1. **連續每小時步行心率補償**：針對超過 `250 步/小時` 的日常輕度走動扣除預期心率抬升（上限 `12 bpm`）：

```math
\mathrm{WalkLift}_{\mathrm{bpm}} = \begin{cases} 0, & \mathrm{steps/hr} \le 250 \\ \min\left(12,\; \dfrac{\mathrm{steps/hr} - 250}{1000} \times 4.5\right), & \mathrm{steps/hr} > 250 \end{cases}
```

2. **心率儲備正規化壓力分數（`1–100`）**：

```math
\mathrm{Score}_{\mathrm{raw}} = \mathrm{clamp}\left(20 + \frac{(\mathrm{HR}_{p25} - \mathrm{WalkLift}_{\mathrm{bpm}}) - \mathrm{CalmRef}}{\mathrm{HRR}} \times 300,\; 1,\; 100\right)
```

| 補償後下界心率抬升幅度（`(HR_p25 − WalkLift − CalmRef) / HRR`） | 原始壓力分數 | 所屬區間 |
| --- | --- | --- |
| `0%`（貼合個人清醒平靜基準） | `20` | 放鬆（`1–29`） |
| `+10% HRR`（日常專注活動） | `50` | 正常（`30–59`） |
| `+15% HRR`（持續精神／生理緊繃） | `65` | 中等（`60–79`） |
| `≥ +20% HRR`（顯著交感神經亢奮） | `80–100` | 偏高（`80–100`） |

3. **僅限相鄰桶的三角平滑**：需至少具備 `≥ 2` 個有效區段，並僅對**相鄰時間桶**（間隔 `≤ 2 × binWidth`）套用輕量 `[0.2, 0.6, 0.2]` 三點三角濾波，絕不跨越睡眠、運動或離腕缺口塗抹。

### 步驟三：原生備援、四區間分佈與壓力平衡分數（`resolveDailyStress`、`calculateDailyStress`）
- **無縫備援**：若 `stressSource === 'autonomic'` 無法產出至少 `2` 個清醒區段（例如未配戴或未開啟連續心率），`resolveDailyStress` 會自動回退使用小米手環原生壓力（`source: 'device'`，排除睡眠並採自適應間隔加權，單點上限 `15 分鐘`、連續斷點 `30 分鐘`）；自研模式則嚴格以固定桶寬（`nominalStepMin`）累計各區間時長。
- **四大壓力區間**（以最大餘數法進位，確保四項百分比總和精確等於 `100%`）：
  - **放鬆（`1–29`）** · **正常（`30–59`）** · **中等（`60–79`）** · **偏高（`80–100`）**
- **壓力恢復平衡分數（`0–100`）**：結合時間加權平均壓力與中高壓時段額外懲罰：

```math
\mathrm{HighPenalty} = \min\left(20,\; 0.5 \times \%\mathrm{High} + 0.2 \times \%\mathrm{Moderate}\right)
```

```math
\mathrm{BalanceScore} = \mathrm{clamp}\left(\mathrm{round}\left(100 - 0.85 \times \mathrm{Stress}_{\mathrm{avg}} - \mathrm{HighPenalty}\right),\; 0,\; 100\right)
```

  - **`restorative`（恢復主導，`≥ 67`）**：全天以副交感放鬆狀態為主。
  - **`balanced`（平衡，`40–66`）**：工作張力與放鬆切換均衡。
  - **`strained`（偏緊繃，`< 40`）**：全天交感負荷偏高，建議晚間提早放慢節奏。

### 步驟四：白天壓力 → 隔日夜間 HRV 關聯分析（`calculateStressHrvCorrelation`）
在 **趨勢頁（Trends）** 中，系統自動配對相鄰兩日的「第 `d` 天平均壓力」與「第 `d + 1` 天早晨夜間 HRV（`5–300 ms`）」，量化白天張力對隔晚自主神經恢復的實質影響：
- **統計防呆門檻**：須累積 **`≥ 7` 組連續配對**、較高壓與較平靜組各自 **`≥ 2` 天**，且兩組平均壓力差 **`≥ 6` 分**，避免樣本過少或全期平坦時給出無根據的結論。
- **自適應切分點**：優先以自然分界 **`45` 分** 切分（`≥ 45` vs `< 45`）；若個人分佈偏單側，自動改採個人壓力中位數切分。
- **HRV 影響幅度**：

```math
\mathrm{HRVDiff\%} = \mathrm{round}\left(\frac{\overline{\mathrm{HRV}}_{\text{高壓隔日}} - \overline{\mathrm{HRV}}_{\text{平靜隔日}}}{\overline{\mathrm{HRV}}_{\text{平靜隔日}}} \times 100\right)
```

---

## 主要學術參考文獻

1. **Tanaka H, Monahan KD, Seals DR.** *Age-predicted maximal heart rate revisited.* J Am Coll Cardiol. 2001;37(1):153–156.
2. **Banister EW.** *Modeling elite athletic performance.* Physiological Testing of the High-Performance Athlete. 1991.
3. **Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M.** *Training adaptation and heart rate variability in elite endurance athletes.* Sports Med. 2013;43(9):773–781.
4. **ACSM.** *ACSM's Guidelines for Exercise Testing and Prescription*（跑步代謝耗氧公式：`VO₂ = 0.2 × v + 3.5`）。
5. **Kline GM, Porcari JP, Hintermeister R, et al.** *Estimation of VO₂ max from a one-mile track walk, gender, age, and body weight.* Med Sci Sports Exerc. 1987;19(3):253–259.
6. **Kaminsky LA, Arena R, Myers J.** *Reference standards for cardiorespiratory fitness measured with cardiopulmonary exercise testing (FRIEND Registry).* Mayo Clin Proc. 2015;90(11):1515–1523.
7. **Mifflin MD, St Jeor ST, et al.** *A new predictive equation for resting energy expenditure in healthy individuals.* Am J Clin Nutr. 1990;51(2):241–247.
8. **Spurr GB, Prentice AM, Murgatroyd PR, et al.** *Energy expenditure from minute-by-minute heart-rate recording (Flex-HR).* Am J Clin Nutr. 1988;48(3):552–559.
9. **Keytel LR, Goedecke JH, Noakes TD, et al.** *Prediction of energy expenditure from heart rate monitoring during submaximal exercise.* J Sports Sci. 2005;23(3):289–297.
10. **Williams S, West S, Cross MJ, Stokes KA.** *Better way to determine the acute:chronic workload ratio?* Br J Sports Med. 2017;51(3):209–210.
11. **Swain DP, Leutholtz BC.** *Heart rate reserve is equivalent to %VO₂ reserve, not to %VO₂max.* Med Sci Sports Exerc. 1997;29(3):410–414.
12. **Ohayon M, Wickwire EM, Hirshkowitz M, et al.** *National Sleep Foundation's sleep quality recommendations: first report.* Sleep Health. 2017;3(1):6–19.
13. **Ohayon MM, Carskadon MA, Guilleminault C, Vitiello MV.** *Meta-analysis of quantitative sleep parameters from childhood to old age in healthy individuals.* Sleep. 2004;27(7):1255–1273.
14. **Hall C, Figueroa A, Fernhall B, Kanaley JA.** *Energy expenditure of walking and running: comparison with prediction equations.* Med Sci Sports Exerc. 2004;36(12):2128–2134.
15. **Eastman CI, Burgess HJ.** *How to travel the world without jet lag.* Sleep Med Clin. 2009;4(2):241–255.
16. **Shaffer F, Ginsberg JP.** *An overview of heart rate variability metrics and norms.* Front Public Health. 2017;5:258.
