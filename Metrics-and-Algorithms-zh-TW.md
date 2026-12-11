# 健康指標與演算法詳解

> [Switch to English Version](Metrics-and-Algorithms)

MiBand Pulse 的每一項健康指標皆在 `@miband-pulse/core`（`packages/core/src/analytics/`）中以完全透明、可重現的公式計算。無論是自架 Docker／Node.js 伺服器、iOS／Android 原生 App 還是線上 Demo，全部共用同一套核心引擎，確保「今日（Today）」與「趨勢（7D / 30D / 60D）」數值 100% 一致。

---

## 0. 共用參數、60 天基準與資料清洗

在計算每日分數之前，系統會先對小米雲端原始資料進行標準化與清洗（`dashboard.ts`、`parsers.ts`、`sleep.ts`）。

### 最大心率（$\text{HR}_{\max}$）
若使用者未在設定自訂最大心率（允許範圍 `120–230 bpm`），採用 **Tanaka et al. (2001)** 公式：

$$\text{HR}_{\max} = \operatorname{round}\bigl(208 - 0.7 \times \operatorname{clamp}(\text{年齡}, 12, 100)\bigr)$$

### 靜息心率（$\text{RHR}$）三層解析優先序
每個本地日期依以下順序取得（`resolveRestingHr`）：
1. **手環回報靜息心率**：優先採用小米雲端 `resting_heart_rate` 欄位。
2. **夜間主睡眠加權平均心率**：若無顯式欄位，取當日最長夜間睡眠區段（總長 $\ge 180\text{ 分鐘}$，含分段睡眠合併）的時長加權平均心率（限 `25–220 bpm`）。
3. **全日心率第 10 百分位（P10）備援**：須滿足全天心率時間跨度 $\ge 6\text{ 小時}$ 且涵蓋 $\ge 12$ 個不同分鐘桶（先以每分鐘取平均，避免運動時的逐秒密集採樣把 P10 拉偏）。若皆不足則為 `null`。

### 夜間 HRV
取當日醒來日期下，含有 `avgHrvMs`（有效範圍 `5–300 ms`）的最長睡眠紀錄作為當日夜間 HRV。

### 滾動 60 天個人基準線
計算任意目標日 $d$ 的指標時，HRV 與 RHR 個人基準線嚴格取前 60 天 **$[d - 60\text{天},\; d - 1\text{天}]$**（**不含當日 $d$ 本身**，避免當日數值汙染自己的基準線）。`Today` 與 `Trends` 使用完全相同的 60 天基準回填邏輯，切換 7D / 30D / 60D 不會出現分數跳動。

### 睡眠去重與分段睡眠合併
- **重疊紀錄去重（`dedupeStoredSleepRows`）**：小米雲端可能同時存在 `sleep` 與 `watch_night_sleep` 兩條紀錄；只要重疊率 $\ge 50\%$ 或起點差距 $\le 5\text{ 分鐘}$ 就會合併，優先保留含 HRV 與睡眠分期的紀錄，並從次要紀錄補齊缺少的 HRV、平均心率或分期資料。
- **分段夜眠合併（`groupSleepEpisodes`）**：相鄰睡眠紀錄間隔 $\le 3\text{ 小時}$ 會視為同一段連續睡眠（例如半夜醒來 30 分鐘後繼續睡），避免把其中一段誤判成午睡。
- **主睡眠 vs. 午睡**：合併後總長 $\ge 180\text{ 分鐘}$（3 小時）判定為夜間主睡眠；較短的獨立小睡視為白天午睡。

---

## 1. 恢復度 Recovery Score（`0–100`）

**程式碼：** `packages/core/src/analytics/recovery.ts`

衡量自主神經與身體相對於「**你自己的滾動 60 天基準**」的恢復狀態，而非與陌生人的平均值比較。

### 組成權重

| 組成指標 | 預設權重 | 計算方式 | 標準差下限（$\sigma_{\min}$） |
| --- | --- | --- | --- |
| **夜間 HRV** | **45%** | 自然對數空間 Z-score（$\ln\text{RMSSD}$，Plews / Buchheit） | `0.12`（對數空間） |
| **靜息心率（RHR）** | **30%** | 反向 Z-score（低於平常均值 = 恢復較佳） | `2.5 bpm` |
| **睡眠分數** | **25%** | 直接帶入當日睡眠分數（`0–100`） | — |

若當日缺少 HRV 或 RHR（例如舊款手環無夜間 HRV），系統會將剩餘有效項目的權重**自動正規化至 100%**；若三項皆尚未同步（例如凌晨還沒睡覺），回傳 `score: null, zone: 'pending'`（等待睡眠）。

### Z-Score 計算
以 60 天樣本標準差 $s = \max(\sigma_{\min}, \text{SD}_{n-1})$ 計算：

$$z_{\text{HRV}} = \frac{\ln(\text{HRV}_{\text{今日}}) - \mu_{\ln\text{HRV}}}{s_{\ln\text{HRV}}}, \qquad z_{\text{RHR}} = \frac{\mu_{\text{RHR}} - \text{RHR}_{\text{今日}}}{s_{\text{RHR}}}$$

首日尚無基準時分項預設給 `70`；只要任一有效基準項目累積天數 `< 7 天`，會標記 `calibrating: true`（基準校正中）。

### 非對稱 Z-Score 分數映射（`zScoreToSubScore`）
將 $z$ 限制在 $[-2.5, +2.0]$，個人基準值（$z=0$）對應 `70` 分；負向斜率（`-26/σ`）比正向（`+15/σ`）更陡峭，讓生病、飲酒或過度疲勞能確實落入紅區：

$$\text{分項分數}(z) = \begin{cases} \operatorname{round}\bigl(\operatorname{clamp}(70 + 15z,\; 5,\; 100)\bigr), & z \ge 0 \\ \operatorname{round}\bigl(\operatorname{clamp}(70 + 26z,\; 5,\; 100)\bigr), & z < 0 \end{cases}$$

| Z-Score（$z$） | $+2.0\sigma$ | $+1.5\sigma$ | $0\sigma$（平常均值） | $-1.0\sigma$ | $-1.5\sigma$ | $-2.5\sigma$ |
| --- | --- | --- | --- | --- | --- | --- |
| **分項分數** | `100` | `93` | `70` | `44` | `31` | `5` |

### 夜間血氧扣分與分區
- 若夜間平均 $\text{SpO}_2 < 94\%$，扣除異常血氧懲罰：
  $$\text{扣分}_{\text{SpO}_2} = \min\Bigl(15,\; \operatorname{round}\bigl((94 - \text{SpO}_{2,\text{avg}}) \times 5\bigr)\Bigr)$$
- 最終分數限制於 **`1–100`**：
  - **綠燈（`67–100`）**：狀態極佳，適合安排高強度訓練或進階負荷。
  - **黃燈（`34–66`）**：狀態平穩，適合中度有氧或常規活動。
  - **紅燈（`1–33`）**：恢復偏低，建議以休息或低強度恢復為主。

---

## 2. 心血管運動負荷 Strain（`0–100%` / `0–21`）

**程式碼：** `packages/core/src/analytics/strain.ts`

以全天連續心率資料套用 **Banister (1991) 指數 TRIMP 模型** 並做對數壓縮，量化當日累積心血管負荷。

### 步驟一：心率儲備與分性別 Banister TRIMP
相同時間戳取最高心率去重。逐點積分時具備兩層防呆：
- **離腕斷點防呆**：與上一筆心率間隔 `> 15 分鐘`（`900 秒`）時，僅計入 `1 分鐘`（避免離腕期間把高心率一路內插）。
- **低頻監測平滑**：間隔介於 `1–15 分鐘` 時，時間上限為 `min(10, gapSec / 60)` 分鐘，並採前後兩點的**中點心率** `(prev + cur) / 2`，防止單一瞬間高點膨脹整個區間。
- **心率儲備比例**：
  $$\%\text{HRR} = \operatorname{clamp}\left(\frac{\text{HR} - \text{RHR}}{\max(40,\; \text{HR}_{\max} - \text{RHR})},\; 0,\; 1.05\right)$$
  *（無有效靜息心率時預設 `RHR = 60`。）*

僅在 $\%\text{HRR} > 0.25$ 時累積負荷，並在 `0.25–0.50` 之間套用**平滑二次斜坡權重**（由 `0.12` 平滑升至 `1.0`），兼顧日常走動並消除階梯跳變：

$$t = \min\!\left(1,\; \frac{\%\text{HRR} - 0.25}{0.25}\right), \qquad w = 0.12 + 0.88\,t^2$$

$$\Delta\text{TRIMP} = \Delta t_{\min} \times w \times \%\text{HRR} \times a \cdot e^{k \cdot \%\text{HRR}}$$

| 性別 | $a$ | $k$ |
| --- | --- | --- |
| 男性 | `0.64` | `1.92` |
| 女性 | `0.86` | `1.67` |
| 其他／未指定 | `0.75` | `1.80` |

### 步驟二：對數壓縮（`0–100%` 與 `0–21` 指數）
越接近極限越難推高，符合人體體能負荷的邊際遞增特性：

$$\text{Strain\%} = \min\!\left(100,\; \frac{\ln(1 + \text{TRIMP} / 14)}{\ln(1 + 240 / 14)} \times 100\right), \qquad \text{Strain 指數} = \operatorname{round}_1\!\left(\frac{\text{Strain\%}}{100} \times 21\right)$$

| 日常情境參考 | Raw TRIMP | Strain % | Strain 指數（`0–21`） |
| --- | --- | --- | --- |
| 靜態上班日 | `5–10` | `10–19%` | `2.2–4.0` |
| 快走 40 分鐘／輕度訓練 | `25–45` | `35–49%` | `7.4–10.3` |
| Zone 2–3 慢跑 45–60 分鐘 | `60–120` | `57–78%` | `12.0–16.3` |
| 高強度耐力賽／長距離騎行 | `180–240+` | `91–100%` | `19.1–21.0` |

### 五大心率區間（分鐘）
依 `%HRmax = effectiveBpm / HRmax` 分區累計：
- **Zone 1（恢復暖身）**：`50–60% HRmax`
- **Zone 2（有氧燃脂）**：`60–70% HRmax`
- **Zone 3（節奏有氧）**：`70–80% HRmax`
- **Zone 4（乳酸閾值）**：`80–90% HRmax`
- **Zone 5（無氧極限）**：`≥ 90% HRmax`

---

## 3. 睡眠分數與動態睡眠需求（Sleep Score & Sleep Need）

**程式碼：** `packages/core/src/analytics/sleep.ts`

### 動態睡眠需求（Process S 恆定調節）
從你在設定頁自訂的每日目標睡眠（`baseSleepNeedMin`，預設 `450 分鐘 = 7h 30m`）出發，依前一日睡眠債與前一日負荷動態加成：

$$\text{睡眠需求} = \text{基礎目標} + \underbrace{\operatorname{clamp}\bigl(\operatorname{round}(0.4 \times \text{前日睡眠債}),\; 0,\; 90\bigr)}_{\text{償還睡眠債（上限 +90m）}} + \underbrace{\text{負荷加成}}_{\text{上限 +45m}}$$

$$\text{負荷加成} = \begin{cases} 0, & \text{前日 Strain\%} \le 40 \\ \min\!\left(45,\; \operatorname{round}\!\left(\dfrac{\text{前日 Strain\%} - 40}{60} \times 45\right)\right), & \text{前日 Strain\%} > 40 \end{cases}$$

### 夜間睡眠與白天午睡規則
- **僅有午睡的日子**（無 $\ge 3\text{ 小時}$ 主睡眠）維持 `score: null`，避免短短小睡造成恢復度誤判紅燈；午睡以 `35%` 折抵睡眠債。
- 有主睡眠時，白天午睡以 **`35%` 有效權重**計入有效總睡眠：
  $$\text{有效睡眠時長} = \text{主睡眠分鐘數} + \operatorname{round}(0.35 \times \text{午睡分鐘數})$$

### 睡眠分數公式（三項加權＋時長上限錨定）
令達成率 $r = \min\!\left(1,\; \dfrac{\text{有效睡眠時長}}{\max(180,\; \text{睡眠需求})}\right)$：

1. **時長達成率（70%）**：超線性曲線，避免睡不滿時分數虛高：
   $$S_{\text{時長}} = r^{1.85} \times 100$$
2. **修復性深眠＋REM 比例（22%）**：深眠目標為睡眠需求的 `20%`、REM 目標為 `23%`：
   $$S_{\text{深眠}} = \min\!\left(100,\; \frac{\text{深眠}}{0.20 \times \text{睡眠需求}} \times 100\right), \quad S_{\text{REM}} = \min\!\left(100,\; \frac{\text{REM}}{0.23 \times \text{睡眠需求}} \times 100\right)$$
   $$S_{\text{分期}} = \begin{cases} 0.5\,S_{\text{深眠}} + 0.5\,S_{\text{REM}}, & \text{深眠} + \text{淺眠} + \text{REM} > 0 \\ S_{\text{時長}}, & \text{手環未記錄分期時} \end{cases}$$
3. **連續性與睡眠效率（8%）**：緊縮效率尺標（`85% → 0`、`100% → 100`），僅針對超過 `20 分鐘` 的長清醒時間額外扣分（避免與效率重複計罰）：
   $$S_{\text{連續}} = \max\!\left(0,\; \operatorname{clamp}\!\left(\frac{\text{效率} - 85}{15} \times 100,\; 0,\; 100\right) - \min\bigl(25,\; \max(0,\; \text{清醒分鐘} - 20)\bigr)\right)$$

**最終分數**（加入時長天花板 `min(100, round(100r + 2))`，確保只睡 5 小時不會因高效率拿到 90 分）：

$$\text{睡眠分數} = \operatorname{round}\!\left(\operatorname{clamp}\!\left(0.70\,S_{\text{時長}} + 0.22\,S_{\text{分期}} + 0.08\,S_{\text{連續}},\; 0,\; \min(100,\; \operatorname{round}(100r + 2))\right)\right)$$

---

## 4. 訓練負荷平衡（ACWR）與每日建議負荷區間

**程式碼：** `packages/core/src/analytics/trainingLoad.ts`

### 急慢性訓練負荷比（ACWR）
取最近最多 **28 天**（從第一筆有心率資料之日開始計算 `activeSpanDays`）：
- **7 天急性負荷（`acuteTrimp7d`）**：最近 `min(7, activeSpanDays)` 天的日均 TRIMP。
- **28 天慢性負荷（`chronicTrimp28d`）**：整個有效區間（最多 28 天）的日均 TRIMP。
- **當日未滿保護**：若今天尚未到晚上 `20:00` 且心率跨度 `< 16 小時`，系統會比較「截至昨天」與「含今日半天」兩個視窗並採較高急性負荷，避免一大早查看時 ACWR 或週有氧分鐘被拖低。
- **校正門檻**：需累積滿 `14 天`（`activeSpanDays ≥ 14`）才輸出 ACWR，避免 7 天急性分子與短期分母自我比值失真。
- **計算公式**：
  $$\text{ACWR} = \frac{\text{acuteTrimp7d}}{\max(8,\; \text{chronicTrimp28d})}$$
  *（分母下限 `8` 避免極低活動量時比例劇烈震盪。）*

| 狀態 | 條件 | 意義 |
| --- | --- | --- |
| `calibrating` | `activeSpanDays < 14` | 累積兩週基礎資料中 |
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

- **過度負荷降速護欄**：若 `overreaching` 且非紅燈，建議區間上下限同步調降 `-10%`（`capped`）。
- **負荷偏低提醒**：若 `undertraining` 且為綠燈，標記 `boost` 鼓勵安排有氧運動。

---

## 5. 心肺適能（推估 $\text{VO}_2\max$ 與體能年齡）

**程式碼：** `packages/core/src/analytics/fitness.ts`

MiBand Pulse **完全依據近 60 天真實戶外有氧運動**推估 $\text{VO}_2\max$（`mL/kg/min`），**不靠靜息心率硬猜**（避免天生靜息心率低的人拿到假高分，或停止運動後分數反而暴升）。

### 前置條件與「忘記停錶」防呆
1. 需具備有效 60 天靜息心率基準（`30 ≤ RHR < HRmax − 20`）。
2. **五區心率覆蓋率防呆**：當手環有回傳心率區間時長（`sum(zonesSec) > 0`），要求該趟運動至少 **`65%`** 的時間落在有效運動心率區間（暖身至極限區）：
   $$\frac{\text{warmup} + \text{fatBurn} + \text{aerobic} + \text{anaerobic} + \text{extreme}}{\text{durationSec}} \ge 0.65$$
   若跑完忘記按停止、坐著或散步很久導致心率掉回暖身區以下，該趟異常紀錄會自動被排除。

### 雙模式純運動校正

#### 優先模式一：平地戶外跑步（`running_calibrated`）
取近 60 天內最新最多 **5 趟**合格平地戶外跑步，計算單次 $\text{VO}_2\max$ 後取**中位數**（避免單次異常干擾）。

| 檢核項目 | 條件 |
| --- | --- |
| 運動類型 | 含 `running`，排除 `trail`（越野）、`indoor`/`treadmill`（跑步機）、`mountain`、`cross_country`、`hike`、`walk` |
| 時長與距離 | $\ge 15\text{ 分鐘}$（`900 秒`）**且** $\ge 1.5\text{ km}$（`1500 m`） |
| 平均速度 | `90–350 m/min`（時速 `5.4–21.0 km/h`，涵蓋超慢跑／輕鬆跑至約 `11'06"/km`） |
| 步頻防呆 | 若手環有回報 `avgCadence`，須 $\ge 115\text{ spm}$（排除誤開跑步模式的散步） |
| 心率強度 | 心率儲備 $55\% \le \%\text{HRR} \le 98\%$ |
| 心率區間覆蓋 | $\ge 65\%$（有回報區間時） |

**公式 — 純 ACSM 跑步代謝耗氧公式：**

$$\text{VO}_{2,\text{配速}} = 0.2 \times v_{\text{m/min}} + 3.5$$

$$\text{VO}_2\max_{\text{跑步}} = \operatorname{clamp}\!\left(3.5 + \frac{\text{VO}_{2,\text{配速}} - 3.5}{\%\text{HRR}},\; 20,\; 78\right)$$

#### 優先模式二：平地戶外快走（`walking_calibrated`）
當近 60 天內**沒有**合格戶外跑步時自動啟用，取最新最多 5 趟合格戶外快走的**中位數**。

| 檢核項目 | 條件 |
| --- | --- |
| 運動類型 | 含 `walk`，排除 `indoor`、`treadmill`、`trail`、`mountain`、`hike` |
| 時長與距離 | $\ge 15\text{ 分鐘}$（`900 秒`）**且** $\ge 1.6\text{ km}$（`1600 m` ≈ 1 英里） |
| 平均速度 | `83–125 m/min`（時速 `5.0–7.5 km/h` 平地快走區間） |
| 心率強度 | 心率儲備 $30\% \le \%\text{HRR} \le 85\%$（排除無強度的輕鬆逛街） |
| 心率區間覆蓋 | $\ge 65\%$（有回報區間時） |

**公式 — Kline et al. (1987) Rockport 一英里快走公式：**

$$\text{VO}_2\max_{\text{快走}} = \operatorname{clamp}\Bigl(132.853 - 0.0769\,W_{\text{lb}} - 0.3877\,\text{年齡} + 6.315\,S_{\text{性別}} - 3.2649\,T_{1\text{英里}} - 0.1565\,\text{均心率},\; 20,\; 62\Bigr)$$

其中 $T_{1\text{英里}} = 1609.344 / v_{\text{m/min}}$（每英里分鐘數）、$S_{\text{性別}}$ 為男性 `1`／女性 `0`／其他 `0.5`、$W_{\text{lb}} = W_{\text{kg}} \times 2.20462262$（未填體重時以參考體重 `72 / 58 / 65 kg` 代入）。

#### 尚未校正狀態（`insufficient`）
若近 60 天完全沒有合格的戶外跑步或戶外快走，系統回傳 `vo2Max: null`、`fitnessAge: null`，卡片不顯示猜測分數，改提示使用者前往戶外跑步或快走 15 分鐘以上，並附上同齡良好參考範圍。

#### 運動紀錄明細單次 $\text{VO}_2\max$
每一筆運動紀錄皆透過共用函式 `estimateWorkoutVo2Max()` 評估，凡達標的戶外跑步或戶外快走都會直接在「運動紀錄明細」列上顯示該次單筆推估的 `VO₂ max`。

### FRIEND Registry 常模、分級與體能年齡
50 百分位線性年齡性別常模（$\text{Norm}(\text{年齡}) = \max(15,\; I - m \times \text{年齡})$）：

| 性別 | 截距（$I$） | 斜率（$m$） |
| --- | --- | --- |
| 男性 | `54.4` | `0.38` |
| 女性 | `45.8` | `0.34` |
| 其他 | `50.1` | `0.36` |

- **體能年齡（Fitness Age）**：
  $$\text{體能年齡} = \operatorname{round}\!\left(\operatorname{clamp}\!\left(\frac{I - \text{VO}_2\max}{m},\; \min(18, \text{年齡}),\; \max(80, \text{年齡})\right)\right)$$
- **分級對照**（與介面刻度條完全一致）：
  - **頂尖水準（Superior）**：$\ge 1.20 \times \text{Norm}$
  - **優異（Excellent）**：$1.08\text{–}1.20 \times \text{Norm}$
  - **良好（Good）**：$0.95\text{–}1.08 \times \text{Norm}$
  - **普通（Fair）**：$0.82\text{–}0.95 \times \text{Norm}$
  - **待加強（Poor）**：$< 0.82 \times \text{Norm}$

---

## 6. 每日熱量消耗（活動消耗與基礎代謝 BMR）

**程式碼：** `packages/core/src/analytics/energy.ts`、`packages/core/src/analytics/dashboard.ts`

### 基礎代謝（BMR）— Mifflin–St Jeor (1990)
需於設定填寫身高（`cm`）與體重（`kg`）：

$$\text{BMR} = \operatorname{round}\bigl(10\,W_{\text{kg}} + 6.25\,H_{\text{cm}} - 5\,\text{年齡} + c_{\text{性別}}\bigr), \qquad c_{\text{性別}} = \begin{cases} +5 & \text{男性} \\ -161 & \text{女性} \\ -78 & \text{其他} \end{cases}$$

### 心率活動消耗 — Flex-HR（Spurr 1988）＋ Keytel (2005)
只要設定體重且有心率紀錄，即使沒按運動模式也能估算日常活動消耗：
1. **Flex-HR 門檻**：$\text{FlexHR} = \operatorname{round}(\text{RHR} + 0.25 \times \max(40,\; \text{HR}_{\max} - \text{RHR}))$。低於此門檻視為靜息狀態，已由 BMR 涵蓋，不重複計入活動熱量。
2. **斷點處理**：同 Strain 模型，超過 15 分鐘離腕僅計 1 分鐘；`1–15 分鐘` 間隔採前後中點心率。
3. **Keytel et al. (2005) 總消耗公式（$\text{kcal/min} = \text{kJ/min} \div 4.184$）**：
   - 若具備運動校正後的 $\text{VO}_2\max \in [20, 85]$，採用精度更高的含 $\text{VO}_2\max$ 公式：
     - 男性：$-95.7735 + 0.634\,\text{HR} + 0.404\,\text{VO}_2\max + 0.394\,W_{\text{kg}} + 0.271\,\text{年齡}$
     - 女性：$-59.3954 + 0.450\,\text{HR} + 0.380\,\text{VO}_2\max + 0.103\,W_{\text{kg}} + 0.274\,\text{年齡}$
   - 否則採用標準心率公式：
     - 男性：$-55.0969 + 0.6309\,\text{HR} + 0.1988\,W_{\text{kg}} + 0.2017\,\text{年齡}$
     - 女性：$-20.4022 + 0.4472\,\text{HR} - 0.1263\,W_{\text{kg}} + 0.0740\,\text{年齡}$
   - 其他性別取男女公式中點。
4. **過渡斜坡與淨活動消耗**：在超過 `FlexHR` 的前 `10 bpm` 內採線性漸入（`ramp = min(1, (HR − FlexHR + 1) / 10)`），避免緊張或起身瞬間心率微升就跳成運動等級消耗，再扣除該分鐘的基礎代謝 `BMR / 1440`：
   $$\text{ActiveKcal}_{\text{區段}} = \max\!\left(0,\; \text{EE}_{\text{Keytel}} - \frac{\text{BMR}}{1440}\right) \times \text{ramp} \times \Delta t_{\min}$$

### 手環熱量整合與全日總消耗
- `deviceKcal` = `max(小米手環當日活動熱量, 當日所有運動紀錄熱量加總)`。
- 當日心率覆蓋 $\ge 30\text{ 分鐘}$ 且心率估算值 $\ge \text{deviceKcal}$ 時採心率估算（`heart_rate`）；若手環紀錄更高則採手環值（`device`），確保有紀錄的運動不會被低估。
- $\text{估計總消耗} = \text{BMR} + \text{活動消耗}$。

---

## 7. 步數、血氧與運動明細摘要

**程式碼：** `packages/core/src/miclient/parsers.ts`、`packages/core/src/analytics/dashboard.ts`

- **手環優先逐小時聚合（步數與熱量）**：原始資料依本地整點分桶；同一小時內只要有實體手環紀錄，就會忽略手機鏡像來源（`mihlth.xiaomi.fitness.*`、`*.phone`、`*.app`），避免步數雙重計算；沒戴手環的時段仍保留手機步數作為備援。
- **每日步數目標**：預設 `8,000` 步，可在設定頁自由調整。
- **血氧 $\text{SpO}_2$**：今日卡片優先計算夜間主睡眠視窗內的血氧均值（若無主睡眠則退回全日均值）；運動明細則自動彙整與該次運動時間前後 `±30 分鐘` 重疊的血氧讀數（平均、最低、最高）。

---

## 主要學術參考文獻

1. **Tanaka H, Monahan KD, Seals DR.** *Age-predicted maximal heart rate revisited.* J Am Coll Cardiol. 2001;37(1):153–156.
2. **Banister EW.** *Modeling elite athletic performance.* Physiological Testing of the High-Performance Athlete. 1991.
3. **Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M.** *Training adaptation and heart rate variability in elite endurance athletes.* Sports Med. 2013;43(9):773–781.
4. **ACSM.** *ACSM's Guidelines for Exercise Testing and Prescription*（跑步代謝耗氧公式：$\text{VO}_2 = 0.2\,v + 3.5$）。
5. **Kline GM, Porcari JP, Hintermeister R, et al.** *Estimation of $\text{VO}_2\max$ from a one-mile track walk, gender, age, and body weight.* Med Sci Sports Exerc. 1987;19(3):253–259.
6. **Kaminsky LA, Arena R, Myers J.** *Reference standards for cardiorespiratory fitness measured with cardiopulmonary exercise testing (FRIEND Registry).* Mayo Clin Proc. 2015;90(11):1515–1523.
7. **Mifflin MD, St Jeor ST, et al.** *A new predictive equation for resting energy expenditure in healthy individuals.* Am J Clin Nutr. 1990;51(2):241–247.
8. **Spurr GB, Prentice AM, Murgatroyd PR, et al.** *Energy expenditure from minute-by-minute heart-rate recording (Flex-HR).* Am J Clin Nutr. 1988;48(3):552–559.
9. **Keytel LR, Goedecke JH, Noakes TD, et al.** *Prediction of energy expenditure from heart rate monitoring during submaximal exercise.* J Sports Sci. 2005;23(3):289–297.
