# Metrics & Algorithms Reference

> [切換至繁體中文版 (Traditional Chinese)](Metrics-and-Algorithms-zh-TW)

Every metric in MiBand Pulse is computed deterministically inside `@miband-pulse/core` (`packages/core/src/analytics/`). Both the self-hosted server and the standalone iOS/Android apps execute the exact same pure TypeScript functions so numbers stay 100% consistent across devices and between **Today** and **Trends (7D / 30D / 60D)**.

---

## 0. Shared Inputs, Baselines & Data Hygiene

Before calculating daily scores, MiBand Pulse normalizes raw Xiaomi Mi Fitness streams (`dashboard.ts`, `parsers.ts`, `sleep.ts`).

### Maximum Heart Rate ($\text{HR}_{\max}$)
Uses the **Tanaka et al. (2001)** age-predicted equation unless the user configures a custom $\text{HR}_{\max}$ (accepted range `120–230 bpm`):

$$\text{HR}_{\max} = \operatorname{round}\bigl(208 - 0.7 \times \operatorname{clamp}(\text{age}, 12, 100)\bigr)$$

### Resting Heart Rate ($\text{RHR}$) Resolution
Resolved per local calendar day in strict priority order (`resolveRestingHr`):
1. **Explicit band RHR** from Mi Fitness (`resting_heart_rate`), if present.
2. **Overnight sleep average HR:** Duration-weighted average HR of the longest overnight sleep episode ($\ge 180\text{ min}$, including merged split nights) with valid HR (`25–220 bpm`).
3. **10th-percentile daily HR fallback:** Only if the day has $\ge 6\text{ hours}$ of elapsed HR coverage and $\ge 12$ distinct minute buckets (averaging multiple readings per minute first so 1-second workout bursts never skew the percentile). Otherwise `null`.

### Overnight HRV
Extracted from the longest sleep session on that local wake date that includes an overnight `avgHrvMs` value (valid physiological bounds `5–300 ms`).

### Rolling 60-Day Personal Baselines
For any target date $d$, HRV and RHR baselines are computed strictly over the preceding 60 calendar days **$[d - 60\text{d},\; d - 1\text{d}]$** (excluding $d$ itself so today's reading never contaminates its own baseline). Both `buildDailyOverview` and `buildTrends` backfill missing RHR spans with the exact same 3-tier `resolveRestingHr` rule so scores never shift when switching between Today, 7D, 30D, and 60D views.

### Sleep Deduplication & Split-Night Unification
- **Row deduplication (`dedupeStoredSleepRows`):** Overlapping rows from parallel Xiaomi streams (`sleep` vs `watch_night_sleep`) with $\ge 50\%$ overlap or start times within $5\text{ min}$ are merged, prioritizing rows with HRV and sleep stages and donating missing fields (HRV, avg HR, stage minutes, stage timeline) from secondary rows.
- **Episode grouping (`groupSleepEpisodes`):** Consecutive sleep rows separated by $\le 3\text{ hours}$ are unified into one sleep episode so a split overnight sleep (e.g., `2h 40m` + `30m awake` + `4h 30m`) is scored as one overnight sleep rather than discounting one half as a daytime nap.
- **Overnight vs. Nap:** Any episode totaling $\ge 180\text{ min}$ (`3h`) counts as overnight sleep; shorter isolated episodes count as daytime naps.

---

## 1. Recovery Score (`0–100`)

**Source:** `packages/core/src/analytics/recovery.ts`

Measures overnight autonomic readiness relative to your **own** rolling 60-day baseline rather than population averages.

### Components & Weights

| Component | Default Weight | Method | Baseline Floor ($\sigma_{\min}$) |
| --- | --- | --- | --- |
| **Overnight HRV** | **45%** | Natural-log Z-score ($\ln\text{RMSSD}$, Plews / Buchheit) | `0.12` (in $\ln$-space) |
| **Resting Heart Rate (RHR)** | **30%** | Inverted Z-score (lower RHR = higher score) | `2.5 bpm` |
| **Sleep Score** | **25%** | Direct Sleep Performance score (`0–100`) | — |

If HRV or RHR is missing for a day (e.g., older band without overnight HRV), the remaining weights are **dynamically renormalized to 100%**. If all three components are missing (e.g., early morning before sleeping), Recovery returns `score: null, zone: 'pending'`.

### Z-Score Calculation
Using sample standard deviation $s = \max(\sigma_{\min}, \text{SD}_{n-1})$ over the 60-day baseline:

$$z_{\text{HRV}} = \frac{\ln(\text{HRV}_{\text{today}}) - \mu_{\ln\text{HRV}}}{s_{\ln\text{HRV}}}, \qquad z_{\text{RHR}} = \frac{\mu_{\text{RHR}} - \text{RHR}_{\text{today}}}{s_{\text{RHR}}}$$

If no prior baseline exists yet (day 1), the component defaults to `70`. Whenever any active baseline-driven component has fewer than **7 days** of history, `calibrating: true` is flagged.

### Asymmetric Z-Score Mapping (`zScoreToSubScore`)
Clamped to $z \in [-2.5, +2.0]$ and centered at `70` when right at personal baseline, with a steeper negative slope (`-26` vs `+15` per $\sigma$) so illness, alcohol, or severe fatigue reliably registers in the Red zone:

$$\text{SubScore}(z) = \begin{cases} \operatorname{round}\bigl(\operatorname{clamp}(70 + 15z,\; 5,\; 100)\bigr), & z \ge 0 \\ \operatorname{round}\bigl(\operatorname{clamp}(70 + 26z,\; 5,\; 100)\bigr), & z < 0 \end{cases}$$

| Z-Score ($z$) | $+2.0\sigma$ | $+1.5\sigma$ | $0\sigma$ (Baseline) | $-1.0\sigma$ | $-1.5\sigma$ | $-2.5\sigma$ |
| --- | --- | --- | --- | --- | --- | --- |
| **Sub-Score** | `100` | `93` | `70` | `44` | `31` | `5` |

### Overnight $\text{SpO}_2$ Penalty & Zone Thresholds
- If overnight $\text{SpO}_2$ average drops below `94%`, a penalty is subtracted:
  $$\text{Penalty}_{\text{SpO}_2} = \min\Bigl(15,\; \operatorname{round}\bigl((94 - \text{SpO}_{2,\text{avg}}) \times 5\bigr)\Bigr)$$
- Final score is clamped to **`1–100`** and classified into:
  - **Green (`67–100`):** Primed for high strain / intense training.
  - **Yellow (`34–66`):** Moderate / steady activity recommended.
  - **Red (`1–33`):** Prioritize rest and recovery.

---

## 2. Cardiovascular Strain (`0–100%` & `0–21` Index)

**Source:** `packages/core/src/analytics/strain.ts`

Quantifies cumulative daily cardiovascular load from continuous heart-rate samples using **Banister's (1991) exponential TRIMP** model with logarithmic compression.

### Step 1 — Heart Rate Reserve & Sex-Specific Banister TRIMP
Duplicate timestamps keep the highest BPM. For each sorted sample interval:
- **Off-wrist safeguard:** If the gap from the previous sample exceeds **15 minutes** (`900 s`), only a single `1 min` slice is credited at the current HR (preventing off-wrist inflation).
- **Periodic sampling smoothing:** For gaps between `1–15 min`, duration is capped at `min(10, gapSec / 60)` minutes and evaluated at the **midpoint HR** `(prevBpm + curBpm) / 2` so isolated spikes do not inflate an entire 10-minute interval.
- **Heart Rate Reserve fraction:**
  $$\%\text{HRR} = \operatorname{clamp}\left(\frac{\text{HR} - \text{RHR}}{\max(40,\; \text{HR}_{\max} - \text{RHR})},\; 0,\; 1.05\right)$$
  *(Falls back to `RHR = 60` if no valid resting HR in `30–110 bpm` is available.)*

Only samples with $\%\text{HRR} > 0.25$ accumulate TRIMP, using a **smooth quadratic ramp** between `0.25` and `0.50` HRR so light daily movement blends smoothly into aerobic exercise without abrupt step jumps:

$$t = \min\!\left(1,\; \frac{\%\text{HRR} - 0.25}{0.25}\right), \qquad w = 0.12 + 0.88\,t^2$$

$$\Delta\text{TRIMP} = \Delta t_{\min} \times w \times \%\text{HRR} \times a \cdot e^{k \cdot \%\text{HRR}}$$

| Sex | $a$ | $k$ |
| --- | --- | --- |
| Male | `0.64` | `1.92` |
| Female | `0.86` | `1.67` |
| Other / Unspecified | `0.75` | `1.80` |

### Step 2 — Logarithmic Compression
Raw daily TRIMP is compressed logarithmically so early gains rise quickly while approaching `100%` (`21.0`) requires genuinely extreme endurance effort:

$$\text{Strain\%} = \min\!\left(100,\; \frac{\ln(1 + \text{TRIMP} / 14)}{\ln(1 + 240 / 14)} \times 100\right), \qquad \text{Strain Index} = \operatorname{round}_1\!\left(\frac{\text{Strain\%}}{100} \times 21\right)$$

| Typical Day | Raw TRIMP | Strain % | Strain Index (`0–21`) |
| --- | --- | --- | --- |
| Quiet desk day | `5–10` | `10–19%` | `2.2–4.0` |
| Brisk 40-min walk / light workout | `25–45` | `35–49%` | `7.4–10.3` |
| 45–60 min Zone 2–3 run | `60–120` | `57–78%` | `12.0–16.3` |
| Hard endurance race / long ride | `180–240+` | `91–100%` | `19.1–21.0` |

### Heart Rate Zones (Minutes)
Each integrated slice $\Delta t_{\min}$ is bucketed by `%HRmax = effectiveBpm / HRmax`:
- **Zone 1 (Recovery):** `50–60% HRmax`
- **Zone 2 (Aerobic / Fat Burn):** `60–70% HRmax`
- **Zone 3 (Tempo):** `70–80% HRmax`
- **Zone 4 (Threshold):** `80–90% HRmax`
- **Zone 5 (Anaerobic / VO₂ max):** `≥ 90% HRmax`

---

## 3. Sleep Performance (`0–100`) & Dynamic Sleep Need

**Source:** `packages/core/src/analytics/sleep.ts`

### Dynamic Sleep Need (Process S Homeostasis)
Starts from your configurable daily sleep target (`baseSleepNeedMin`, default `450 min = 7h 30m`) and adapts to yesterday's sleep debt and cardiovascular strain:

$$\text{SleepNeed} = \text{BaseNeed} + \underbrace{\operatorname{clamp}\bigl(\operatorname{round}(0.4 \times \text{PriorDeficit}),\; 0,\; 90\bigr)}_{\text{Debt repayment (max +90m)}} + \underbrace{\text{StrainAdd}}_{\text{max +45m}}$$

$$\text{StrainAdd} = \begin{cases} 0, & \text{PriorStrain\%} \le 40 \\ \min\!\left(45,\; \operatorname{round}\!\left(\dfrac{\text{PriorStrain\%} - 40}{60} \times 45\right)\right), & \text{PriorStrain\%} > 40 \end{cases}$$

### Overnight vs. Nap Rules
- **Nap-only days** (no episode $\ge 3\text{h}$) keep `score: null` and `hasOvernight: false` so a short daytime nap never triggers a false Red Recovery; naps reduce sleep debt at `35%` credit.
- On days with an overnight episode, daytime naps contribute **`35%` effective duration credit**:
  $$\text{EffectiveDuration} = \text{OvernightMin} + \operatorname{round}(0.35 \times \text{NapMin})$$

### Sleep Score Formula (3 Weighted Components + Duration Cap)
Let $r = \min\!\left(1,\; \dfrac{\text{EffectiveDuration}}{\max(180,\; \text{SleepNeed})}\right)$.

1. **Duration Achieved (70%):** Super-linear curve so cutting sleep short carries a realistic penalty:
   $$S_{\text{dur}} = r^{1.85} \times 100$$
2. **Restorative Sleep Stages (22%):** Evaluates Deep sleep against `20%` of Sleep Need and REM against `23%` of Sleep Need:
   $$S_{\text{deep}} = \min\!\left(100,\; \frac{\text{DeepMin}}{0.20 \times \text{SleepNeed}} \times 100\right), \quad S_{\text{REM}} = \min\!\left(100,\; \frac{\text{REMMin}}{0.23 \times \text{SleepNeed}} \times 100\right)$$
   $$S_{\text{stage}} = \begin{cases} 0.5\,S_{\text{deep}} + 0.5\,S_{\text{REM}}, & \text{if } \text{Deep} + \text{Light} + \text{REM} > 0 \\ S_{\text{dur}}, & \text{if band recorded no stage breakdown} \end{cases}$$
3. **Continuity & Efficiency (8%):** Tight scale (`85% → 0`, `100% → 100`) minus a penalty only for prolonged wakefulness above `20 min` (avoiding double-counting brief awakenings already reflected in efficiency):
   $$S_{\text{cont}} = \max\!\left(0,\; \operatorname{clamp}\!\left(\frac{\text{Efficiency} - 85}{15} \times 100,\; 0,\; 100\right) - \min\bigl(25,\; \max(0,\; \text{AwakeMin} - 20)\bigr)\right)$$

**Final Score** (anchored by a duration ceiling so a 5-hour night cannot score 90 just from high efficiency):

$$\text{SleepScore} = \operatorname{round}\!\left(\operatorname{clamp}\!\left(0.70\,S_{\text{dur}} + 0.22\,S_{\text{stage}} + 0.08\,S_{\text{cont}},\; 0,\; \min(100,\; \operatorname{round}(100r + 2))\right)\right)$$

---

## 4. Training Load (ACWR) & Daily Target Strain

**Source:** `packages/core/src/analytics/trainingLoad.ts`

### Acute : Chronic Workload Ratio (ACWR)
Evaluated over up to **28 days** starting from the first day with HR data (`activeSpanDays`):
- **Acute Load (`acuteTrimp7d`):** Daily mean raw TRIMP over the most recent `min(7, activeSpanDays)` days.
- **Chronic Load (`chronicTrimp28d`):** Daily mean raw TRIMP over the full active span (up to 28 days).
- **Partial-Day Protection:** If today is before `20:00` local time with `< 16 hours` of HR span, MiBand Pulse compares the window ending yesterday against the window including partial today and uses the higher acute window so morning checks never artificially drop your training load or weekly totals.
- **Calibration Gate:** Requires `activeSpanDays ≥ 14` so the 7-day acute load is at most half of the chronic denominator.
- **Ratio:**
  $$\text{ACWR} = \frac{\text{acuteTrimp7d}}{\max(8,\; \text{chronicTrimp28d})}$$
  *(The `8` TRIMP floor prevents noisy ACWR spikes for very sedentary baselines.)*

| Status | Condition | Meaning |
| --- | --- | --- |
| `calibrating` | `activeSpanDays < 14` | Building 2-week baseline |
| `overreaching` | `ACWR > 1.35` **and** `acuteTrimp7d ≥ 20` | Rapid load spike — injury/fatigue risk |
| `undertraining` | `ACWR < 0.80` **or** `acuteTrimp7d < 12` | Load below chronic baseline |
| `productive` | `1.00 ≤ ACWR ≤ 1.35` (and `acuteTrimp7d ≥ 12`) | Optimal progressive overload |
| `maintaining` | `0.80 ≤ ACWR < 1.00` (and `acuteTrimp7d ≥ 12`) | Holding fitness steady |

- **Weekly Aerobic Minutes:** Sum of daily `Zone 2 + Zone 3 + Zone 4 + Zone 5` minutes over the 7-day acute window, tracked against the WHO guideline of **`150 min/week`**.

### Daily Target Strain Guidance
Combines today's Recovery Zone with Training Load guardrails:

| Recovery State | Base Target Band (`Strain%`) | Equivalent Index (`0–21`) |
| --- | --- | --- |
| Green (`≥ 85`) | `55–75%` | `11.6–15.8` |
| Green (`67–84`) | `50–70%` | `10.5–14.7` |
| Yellow (`34–66`) | `30–50%` | `6.3–10.5` |
| Red (`1–33`) | `0–25%` | `0.0–5.3` |
| Calibrating / Pending | `35–55%` | `7.4–11.6` |

- **Overreaching Cap:** If `trainingLoad.status === 'overreaching'` and Recovery is not Red, both band bounds are reduced by `-10%` (`loadAdjustment: 'capped'`).
- **Undertraining Boost:** If `trainingLoad.status === 'undertraining'` and Recovery is Green, `loadAdjustment: 'boost'` nudges an aerobic session.

---

## 5. Cardio Fitness (`Est. VO₂ max` & `Fitness Age`)

**Source:** `packages/core/src/analytics/fitness.ts`

MiBand Pulse estimates $\text{VO}_2\max$ (`mL/kg/min`) **strictly from real outdoor aerobic workouts** over the rolling 60-day window — **never** guessing from resting heart rate alone (which falsely inflates estimates for people with genetically low RHR).

### Prerequisites & Forgotten-Timer Safeguard
1. A valid resting HR baseline (`30 ≤ RHR < HRmax − 20`).
2. **Active HR-Zone Coverage Safeguard:** Whenever the band reports heart-rate zone durations (`sum(zonesSec) > 0`), at least **`65%`** of the workout's recorded duration must fall inside active HR zones (warm-up through extreme):
   $$\frac{\text{warmup} + \text{fatBurn} + \text{aerobic} + \text{anaerobic} + \text{extreme}}{\text{durationSec}} \ge 0.65$$
   This automatically rejects workouts where the user forgot to stop the timer and sat or strolled afterward.

### Dual-Mode Exercise Calibration

#### Priority 1 — Flat Outdoor Running (`running_calibrated`)
Uses up to the **5 most recent** qualifying flat outdoor runs and takes their **median** (protecting against single-day outliers).

| Criterion | Requirement |
| --- | --- |
| Sport type | Contains `running`, excludes `trail`, `indoor`, `treadmill`, `mountain`, `cross_country`, `hike`, `walk` |
| Duration & Distance | $\ge 15\text{ min}$ (`900 s`) **and** $\ge 1.5\text{ km}$ (`1500 m`) |
| Speed | `90–350 m/min` (`5.4–21.0 km/h`, covers slow/easy jogging up to ~`11'06"/km`) |
| Cadence | $\ge 115\text{ spm}$ (when reported by the band; filters mislabeled walks) |
| Aerobic Effort | $55\% \le \%\text{HRR} \le 98\%$ |
| Active Zone Coverage | $\ge 65\%$ (when reported) |

**Formula — Pure ACSM Running Metabolic Equation:**

$$\text{VO}_{2,\text{pace}} = 0.2 \times v_{\text{m/min}} + 3.5$$

$$\text{VO}_2\max_{\text{run}} = \operatorname{clamp}\!\left(3.5 + \frac{\text{VO}_{2,\text{pace}} - 3.5}{\%\text{HRR}},\; 20,\; 78\right)$$

#### Priority 2 — Flat Outdoor Brisk Walking (`walking_calibrated`)
Used automatically when **no** qualifying outdoor runs exist in the past 60 days. Takes the **median** of up to the 5 most recent qualifying brisk walks.

| Criterion | Requirement |
| --- | --- |
| Sport type | Contains `walk`, excludes `indoor`, `treadmill`, `trail`, `mountain`, `hike` |
| Duration & Distance | $\ge 15\text{ min}$ (`900 s`) **and** $\ge 1.6\text{ km}$ (`1600 m` ≈ 1 mile) |
| Speed | `83–125 m/min` (`5.0–7.5 km/h` brisk flat walk) |
| Aerobic Effort | $30\% \le \%\text{HRR} \le 85\%$ |
| Active Zone Coverage | $\ge 65\%$ (when reported) |

**Formula — Kline et al. (1987) Rockport 1-Mile Walk Test:**

$$\text{VO}_2\max_{\text{walk}} = \operatorname{clamp}\Bigl(132.853 - 0.0769\,W_{\text{lb}} - 0.3877\,\text{Age} + 6.315\,S_{\text{sex}} - 3.2649\,T_{1\text{mi}} - 0.1565\,\text{HR}_{\text{avg}},\; 20,\; 62\Bigr)$$

where $T_{1\text{mi}} = 1609.344 / v_{\text{m/min}}$ (minutes per mile), $S_{\text{sex}}$ is `1` (male), `0` (female), or `0.5` (other), and $W_{\text{lb}} = W_{\text{kg}} \times 2.20462262$ (falls back to reference weights `72 / 58 / 65 kg` if user weight is unset).

#### Uncalibrated State (`insufficient`)
If neither mode has any qualifying workout in the past 60 days, `vo2Max` and `fitnessAge` return `null`, and the UI displays a prompt encouraging a 15+ min outdoor run or brisk outdoor walk alongside the user's age-sex reference norm.

#### Per-Workout $\text{VO}_2\max$ Display
Every individual workout in the **Workout Log** runs through the exact same `estimateWorkoutVo2Max()` function so qualifying runs and brisk walks display their individual session $\text{VO}_2\max$ directly on the workout row.

### FRIEND Registry Norms, Rating & Fitness Age
50th-percentile linear age-sex reference norm ($\text{Norm}(\text{age}) = \max(15,\; I - m \times \text{age})$):

| Sex | Intercept ($I$) | Slope ($m$) |
| --- | --- | --- |
| Male | `54.4` | `0.38` |
| Female | `45.8` | `0.34` |
| Other | `50.1` | `0.36` |

- **Fitness Age:**
  $$\text{FitnessAge} = \operatorname{round}\!\left(\operatorname{clamp}\!\left(\frac{I - \text{VO}_2\max}{m},\; \min(18, \text{age}),\; \max(80, \text{age})\right)\right)$$
- **Rating Tiers** (evaluated directly against the displayed scale thresholds):
  - **Superior:** $\ge 1.20 \times \text{Norm}$
  - **Excellent:** $1.08\text{–}1.20 \times \text{Norm}$
  - **Good:** $0.95\text{–}1.08 \times \text{Norm}$
  - **Fair:** $0.82\text{–}0.95 \times \text{Norm}$
  - **Poor:** $< 0.82 \times \text{Norm}$

---

## 6. Daily Calorie Burn (Active kcal & BMR)

**Source:** `packages/core/src/analytics/energy.ts`, `packages/core/src/analytics/dashboard.ts`

### Basal Metabolic Rate (BMR) — Mifflin–St Jeor (1990)
Requires both height (`cm`) and weight (`kg`):

$$\text{BMR} = \operatorname{round}\bigl(10\,W_{\text{kg}} + 6.25\,H_{\text{cm}} - 5\,\text{Age} + c_{\text{sex}}\bigr), \qquad c_{\text{sex}} = \begin{cases} +5 & \text{male} \\ -161 & \text{female} \\ -78 & \text{other} \end{cases}$$

### Heart-Rate Active Calories — Flex-HR (Spurr 1988) + Keytel (2005)
Estimates active burn above resting metabolism whenever body weight and HR samples exist:
1. **Flex-HR Threshold:** $\text{FlexHR} = \operatorname{round}(\text{RHR} + 0.25 \times \max(40,\; \text{HR}_{\max} - \text{RHR}))$.
   Below `FlexHR`, expenditure is assumed to be covered by BMR (`0` active kcal).
2. **Gap Handling:** Same 15-min off-wrist cap (`1 min` slice if gap `> 15 min`, midpoint HR for `1–15 min` intervals).
3. **Keytel et al. (2005) Total EE ($\text{kcal/min} = \text{kJ/min} \div 4.184$):**
   - When exercise-calibrated $\text{VO}_2\max \in [20, 85]$ is available (higher $R^2$):
     - Male: $-95.7735 + 0.634\,\text{HR} + 0.404\,\text{VO}_2\max + 0.394\,W_{\text{kg}} + 0.271\,\text{Age}$
     - Female: $-59.3954 + 0.450\,\text{HR} + 0.380\,\text{VO}_2\max + 0.103\,W_{\text{kg}} + 0.274\,\text{Age}$
   - Otherwise (standard HR-only Keytel equation):
     - Male: $-55.0969 + 0.6309\,\text{HR} + 0.1988\,W_{\text{kg}} + 0.2017\,\text{Age}$
     - Female: $-20.4022 + 0.4472\,\text{HR} - 0.1263\,W_{\text{kg}} + 0.0740\,\text{Age}$
   - Other/unspecified sex uses the exact midpoint of the male and female equations.
4. **Borderline Ramp & Net Active Burn:** Over the first `10 bpm` above `FlexHR`, active burn ramps linearly (`ramp = min(1, (HR − FlexHR + 1) / 10)`) so brief posture or stress elevations do not jump straight to exercise-level burn:
   $$\text{ActiveKcal}_{\text{slice}} = \max\!\left(0,\; \text{EE}_{\text{Keytel}} - \frac{\text{BMR}}{1440}\right) \times \text{ramp} \times \Delta t_{\min}$$

### Device Reconciliation & Total Burn
- `deviceKcal` = `max(Mi Fitness daily active calories, sum of recorded workout calories)`.
- When HR coverage $\ge 30\text{ min}$ and HR-estimated active kcal $\ge \text{deviceKcal}$, MiBand Pulse uses the HR estimate (`source: 'heart_rate'`); otherwise if `deviceKcal > 0`, it adopts `deviceKcal` (`source: 'device'`) so logged workouts are never undercounted.
- $\text{TotalCalories} = \text{BMR} + \text{ActiveCalories}$ (when BMR is available).

---

## 7. Steps, $\text{SpO}_2$ and Workout Summaries

**Source:** `packages/core/src/miclient/parsers.ts`, `packages/core/src/analytics/dashboard.ts`

- **Wearable-First Hourly Aggregation (Steps & Calories):** Raw Mi Fitness entries are bucketed by local hour. Within each hour, if hardware wearable entries exist, phone mirror streams (`mihlth.xiaomi.fitness.*`, `*.phone`, `*.app`) are ignored so steps are never double-counted; if the band wasn't worn during an hour, phone entries remain available as fallback.
- **Step Goal:** Defaults to `8,000` steps/day and can be customized per user in Settings.
- **Daily & Workout $\text{SpO}_2$:** Today's card displays the mean of overnight sleep-window $\text{SpO}_2$ readings (falling back to all readings on that date if no overnight window exists). Each workout summary aggregates $\text{SpO}_2$ readings overlapping `[startTime − 30 min, endTime + 30 min]` (`spo2Avg`, `spo2Min`, `spo2Max`).

---

## Key Scientific References

1. **Tanaka H, Monahan KD, Seals DR.** *Age-predicted maximal heart rate revisited.* J Am Coll Cardiol. 2001;37(1):153–156.
2. **Banister EW.** *Modeling elite athletic performance.* In: Physiological Testing of the High-Performance Athlete. 1991.
3. **Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M.** *Training adaptation and heart rate variability in elite endurance athletes.* Sports Med. 2013;43(9):773–781.
4. **ACSM.** *ACSM's Guidelines for Exercise Testing and Prescription* (Running metabolic equation: $\text{VO}_2 = 0.2\,v + 3.5$).
5. **Kline GM, Porcari JP, Hintermeister R, et al.** *Estimation of $\text{VO}_2\max$ from a one-mile track walk, gender, age, and body weight.* Med Sci Sports Exerc. 1987;19(3):253–259.
6. **Kaminsky LA, Arena R, Myers J.** *Reference standards for cardiorespiratory fitness measured with cardiopulmonary exercise testing: data from the FRIEND Registry.* Mayo Clin Proc. 2015;90(11):1515–1523.
7. **Mifflin MD, St Jeor ST, et al.** *A new predictive equation for resting energy expenditure in healthy individuals.* Am J Clin Nutr. 1990;51(2):241–247.
8. **Spurr GB, Prentice AM, Murgatroyd PR, et al.** *Energy expenditure from minute-by-minute heart-rate recording: comparison with indirect calorimetry (Flex-HR).* Am J Clin Nutr. 1988;48(3):552–559.
9. **Keytel LR, Goedecke JH, Noakes TD, et al.** *Prediction of energy expenditure from heart rate monitoring during submaximal exercise.* J Sports Sci. 2005;23(3):289–297.
