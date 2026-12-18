# Metrics & Algorithms Reference

> **English** · [繁體中文](Metrics-and-Algorithms-zh-TW) · [简体中文](Metrics-and-Algorithms-zh-CN)

Every metric in MiBand Pulse is computed deterministically inside `@miband-pulse/core` (`packages/core/src/analytics/`). Both the self-hosted server and the standalone iOS/Android apps execute the exact same pure TypeScript functions so numbers stay 100% consistent across devices and between **Today** and **Trends (7D / 30D / 60D)**.

---

## 0. Shared Inputs, Baselines & Data Hygiene

Before calculating daily scores, MiBand Pulse normalizes raw Xiaomi Mi Fitness streams (`dashboard.ts`, `parsers.ts`, `sleep.ts`).

### Maximum Heart Rate (HRmax)
Uses the **Tanaka et al. (2001)** age-predicted equation unless the user configures a custom HRmax (accepted range `120–230 bpm`):

```math
\mathrm{HR}_{\max} = \mathrm{round}\left(208 - 0.7 \times \mathrm{clamp}(\mathrm{age}, 12, 100)\right)
```

### Resting Heart Rate (RHR) Resolution
Resolved per local calendar day in strict priority order (`resolveRestingHr`):
1. **Explicit band RHR** from Mi Fitness (`resting_heart_rate`), if present.
2. **Overnight sleep average HR:** Duration-weighted average HR of the longest overnight sleep episode (≥ 180 min, including merged split nights) with valid HR (`25–220 bpm`).
3. **10th-percentile daily HR fallback:** Only if the day has ≥ 6 hours of elapsed HR coverage and ≥ 12 distinct minute buckets (averaging multiple readings per minute first so 1-second workout bursts never skew the percentile). Otherwise `null`.

### Overnight HRV
Extracted as the duration-weighted average `avgHrvMs` (valid physiological bounds `5–300 ms`) strictly across the **primary overnight sleep episode** (`≥ 180 min`) on that local wake date, so daytime naps never supply or skew overnight HRV.

### Rolling 60-Day Personal Baselines
For any target date `d`, HRV and RHR baselines are computed strictly over the preceding 60 calendar days **`[d - 60d, d - 1d]`** (excluding `d` itself so today's reading never contaminates its own baseline). Both `buildDailyOverview` and `buildTrends` execute the exact same per-date rolling logic (RHR 3-tier backfill, rolling VO₂ max calibration, and sleep windows) so scores never shift when switching between Today, 7D, 30D, and 60D views.

### Sleep Deduplication & Cross-Midnight Split-Night Unification
- **Cross-midnight unification before date bucketing:** Deduplication and split-night grouping (`≤ 3h` gap) run across the continuous sleep timeline **before** assigning each episode to a local wake date (determined by the episode's final wake timestamp). Waking briefly before midnight and sleeping past midnight stays unified on the morning wake date instead of splitting across two days.
- **Row deduplication (`dedupeStoredSleepRows`):** Overlapping rows from parallel Xiaomi streams (`sleep` vs `watch_night_sleep`) with ≥ 50% overlap or start times within 5 min are merged, prioritizing rows with HRV and sleep stages and donating missing fields (HRV, avg HR, stage minutes, stage timeline, and longer `durationMin` boundaries) from secondary rows. On non-wear days, phone-recorded sleep fallback is preserved rather than discarded.
- **Episode grouping (`groupSleepEpisodes`):** Consecutive sleep rows separated by ≤ 3 hours are unified into one sleep episode so a split overnight sleep (e.g., `2h 40m` + `30m awake` + `4h 30m`) is scored as one overnight sleep rather than discounting one half as a daytime nap.
- **Primary Overnight vs. Nap:** Only the single longest episode totaling ≥ 180 min (`3h`) counts as primary overnight sleep; any shorter or secondary episode on the same date receives daytime nap credit (`35%`).

### Timezone-Aware Attribution (`tzOffsetMin`)
Every stored sleep session, workout, and telemetry bucket retains the recorded local UTC offset (`tzOffsetMin`) from Mi Fitness. Historical wake dates, bedtimes, wake-up times, sleep regularity, and workout summaries are always attributed and displayed in the **local wall-clock timezone where the event occurred**, preventing overnight splits or clock shifts when traveling across time zones.

---

## 1. Recovery Score (0–100)

**Source:** `packages/core/src/analytics/recovery.ts`

Measures overnight autonomic readiness relative to your **own** rolling 60-day baseline rather than population averages.

### Components & Weights

| Component | Default Weight | Method | Baseline Floor (σ min) |
| --- | --- | --- | --- |
| **Overnight HRV** | **45%** | Natural-log Z-score (`ln(RMSSD)`, Plews / Buchheit) | `0.12` (in log space) |
| **Resting Heart Rate (RHR)** | **30%** | Inverted Z-score (lower RHR = higher score) | `2.5 bpm` |
| **Sleep Score** | **25%** | Direct Sleep Performance score (`0–100`) | — |

If HRV or RHR is missing for a day (e.g., older band without overnight HRV), the remaining weights are **dynamically renormalized to 100%**. If all three components are missing (e.g., early morning before sleeping), Recovery returns `score: null, zone: 'pending'`.

### Z-Score Calculation
Using sample standard deviation `s = max(σ_min, SD_(n-1))` over the 60-day baseline:

```math
z_{\mathrm{HRV}} = \frac{\ln(\mathrm{HRV}_{\mathrm{today}}) - \mu_{\ln\mathrm{HRV}}}{s_{\ln\mathrm{HRV}}}, \qquad z_{\mathrm{RHR}} = \frac{\mu_{\mathrm{RHR}} - \mathrm{RHR}_{\mathrm{today}}}{s_{\mathrm{RHR}}}
```

If fewer than **3 prior baseline nights** exist yet (days 1–2), the HRV/RHR component holds at neutral `70` to prevent Day-2 Z-score cliffs. Whenever any active baseline-driven component has fewer than **7 days** of history, `calibrating: true` is flagged. To avoid Jensen's inequality sign contradictions, the displayed HRV baseline mean and `hrvDeltaPct` compare against the **geometric baseline mean** `exp(mean(ln HRV))` so the `+`/`-` percentage always agrees in sign with `z_HRV`.

### Asymmetric Z-Score Mapping (`zScoreToSubScore`)
Clamped to `z ∈ [-2.5, +2.0]` and centered at `70` when right at personal baseline, with a steeper negative slope (`-26` vs `+15` per σ) so illness, alcohol, or severe fatigue reliably registers in the Red zone:

```math
\mathrm{SubScore}(z) = \begin{cases} \mathrm{round}\left(\mathrm{clamp}(70 + 15z,\; 5,\; 100)\right), & z \ge 0 \\ \mathrm{round}\left(\mathrm{clamp}(70 + 26z,\; 5,\; 100)\right), & z < 0 \end{cases}
```

| Z-Score (`z`) | `+2.0σ` | `+1.5σ` | `0σ` (Baseline) | `-1.0σ` | `-1.5σ` | `-2.5σ` |
| --- | --- | --- | --- | --- | --- | --- |
| **Sub-Score** | `100` | `93` | `70` | `44` | `31` | `5` |

### Overnight SpO₂ Penalty & Zone Thresholds
- Computed strictly from the **median** of SpO₂ readings recorded inside the primary overnight sleep window, requiring at least **`3` valid samples** (preventing a single loose-strap or daytime motion artifact from falsely penalizing Recovery). If that overnight median drops below `94%`, a penalty is subtracted:

```math
\mathrm{Penalty}_{\mathrm{SpO}_2} = \min\left(15,\; \mathrm{round}\left((94 - \mathrm{SpO}_{2,\mathrm{median}}) \times 5\right)\right)
```

- Final score is clamped to **`1–100`** and classified into:
  - **Green (`67–100`):** Primed for high strain / intense training.
  - **Yellow (`34–66`):** Moderate / steady activity recommended.
  - **Red (`1–33`):** Prioritize rest and recovery.

### 7-Day HRV Adaptation Status (`calculateHrvStatus`)
To distinguish single-night noise from multi-day autonomic trends, the **Trends** HRV card also evaluates the **7-day rolling geometric mean** of overnight `ln(RMSSD)` against the personal 60-day MAD-Winsorized baseline using the **Smallest Worthwhile Change** (`SWC = 0.5 SD`, Plews / Buchheit):
- **Requires:** `≥ 3` valid nights in the trailing 7 days and `≥ 14` nights in the 60-day prior baseline (`calibrating` otherwise).
- **Status thresholds** on $z_{7\mathrm{d}} = (\mu_{7\mathrm{d},\ln\mathrm{HRV}} - \mu_{60\mathrm{d},\ln\mathrm{HRV}}) / s_{60\mathrm{d},\ln\mathrm{HRV}}$:
  - `balanced`: `-0.5 ≤ z_7d ≤ +1.0` (absorbs positive fitness gains without false alerts)
  - `unbalanced_low`: `-1.0 ≤ z_7d < -0.5`
  - `low`: `z_7d < -1.0`
  - `unbalanced_high`: `z_7d > +1.0` (monitor for parasympathetic saturation)

---

## 2. Cardiovascular Strain (0–100% & 0–21 Index)

**Source:** `packages/core/src/analytics/strain.ts`

Quantifies cumulative daily cardiovascular load from continuous heart-rate samples using **Banister's (1991) exponential TRIMP** model with logarithmic compression.

### Step 1 — Heart Rate Reserve & Sex-Specific Banister TRIMP
Duplicate timestamps keep the highest BPM. For each sorted sample interval:
- **Off-wrist & burst-edge safeguard:** If the gap from the previous sample exceeds **15 minutes** (`900 s`), only a single slice is credited at the current HR (using the adjacent sub-minute sampling cadence for 1-second workout bursts, or `1 min` otherwise — preventing off-wrist or burst-edge inflation).
- **Periodic sampling smoothing:** For gaps between `1–15 min`, duration is capped at `min(10, gapSec / 60)` minutes and evaluated at the **midpoint HR** `(prevBpm + curBpm) / 2` so isolated spikes do not inflate an entire 10-minute interval.
- **Heart Rate Reserve fraction** (falls back to the user's 60-day RHR baseline before defaulting to `RHR = 60` when today's resting HR is unavailable):

```math
\%\mathrm{HRR} = \mathrm{clamp}\left(\frac{\mathrm{HR} - \mathrm{RHR}}{\max(40,\; \mathrm{HR}_{\max} - \mathrm{RHR})},\; 0,\; 1.05\right)
```

Only samples with `%HRR > 0.25` accumulate TRIMP, using a **smooth quadratic ramp** between `0.25` and `0.50` HRR so light daily movement blends smoothly into aerobic exercise without abrupt step jumps:

```math
t = \min\left(1,\; \frac{\%\mathrm{HRR} - 0.25}{0.25}\right), \qquad w = 0.12 + 0.88\,t^2
```

```math
\Delta\mathrm{TRIMP} = \Delta t_{\min} \times w \times \%\mathrm{HRR} \times a \cdot e^{k \cdot \%\mathrm{HRR}}
```

| Sex | `a` | `k` |
| --- | --- | --- |
| Male | `0.64` | `1.92` |
| Female | `0.86` | `1.67` |
| Other / Unspecified | `0.75` | `1.80` |

### Step 2 — Logarithmic Compression
Raw daily TRIMP is compressed logarithmically so early gains rise quickly while approaching `100%` (`21.0`) requires genuinely extreme endurance effort:

```math
\mathrm{Strain\%} = \min\left(100,\; \frac{\ln(1 + \mathrm{TRIMP} / 14)}{\ln(1 + 240 / 14)} \times 100\right), \qquad \mathrm{StrainIndex} = \mathrm{round}_1\left(\frac{\mathrm{Strain\%}}{100} \times 21\right)
```

| Typical Day | Raw TRIMP | Strain % | Strain Index (`0–21`) |
| --- | --- | --- | --- |
| Quiet desk day | `5–10` | `10–19%` | `2.2–4.0` |
| Brisk 40-min walk / light workout | `25–45` | `35–49%` | `7.4–10.3` |
| 45–60 min Zone 2–3 run | `60–120` | `57–78%` | `12.0–16.3` |
| Hard endurance race / long ride | `180–240+` | `91–100%` | `19.1–21.0` |

### Heart Rate Zones (Minutes) — Karvonen `%HRR`
Each integrated slice `Δt_min` is bucketed by **Karvonen Heart Rate Reserve (`%HRR`)** (Swain & Leutholtz 1997; ACSM), unifying the five-zone model with TRIMP, VO₂ max, and Flex-HR so individuals with low resting heart rates are not falsely credited aerobic minutes during everyday walking:
- **Zone 1 (Warm-up / Easy):** `50–60% HRR`
- **Zone 2 (Aerobic / Fat Burn):** `60–70% HRR`
- **Zone 3 (Tempo):** `70–80% HRR`
- **Zone 4 (Threshold):** `80–90% HRR`
- **Zone 5 (Anaerobic / VO₂ max):** `≥ 90% HRR`

---

## 3. Sleep Performance (0–100) & Dynamic Sleep Need

**Source:** `packages/core/src/analytics/sleep.ts`

### Dynamic Sleep Need (Process S Homeostasis)
Starts from your configurable daily sleep target (`baseSleepNeedMin`, default `450 min = 7h 30m`) and adapts to yesterday's sleep debt (`max +90m`) and cardiovascular strain (`max +45m`):

```math
\mathrm{SleepNeed} = \mathrm{BaseNeed} + \mathrm{clamp}\left(\mathrm{round}(0.4 \times \mathrm{PriorDeficit}),\; 0,\; 90\right) + \mathrm{StrainAdd}
```

```math
\mathrm{StrainAdd} = \begin{cases} 0, & \mathrm{PriorStrain\%} \le 40 \\ \min\left(45,\; \mathrm{round}\left(\dfrac{\mathrm{PriorStrain\%} - 40}{60} \times 45\right)\right), & \mathrm{PriorStrain\%} > 40 \end{cases}
```

### Overnight vs. Nap Rules
- **Nap-only days** (no episode ≥ 3h) keep `score: null` and `hasOvernight: false` so a short daytime nap never triggers a false Red Recovery; naps reduce sleep debt at `35%` credit and render a dedicated daytime-nap summary on the Sleep card.
- On days with an overnight episode, daytime naps contribute **`35%` effective duration credit**:

```math
\mathrm{EffectiveDuration} = \mathrm{OvernightMin} + \mathrm{round}(0.35 \times \mathrm{NapMin})
```

- **Local Bedtime / Wake-Up Window & Nap List:** `calculateSleepAnalysis` also exposes `bedtimeTs`, `wakeTimeTs`, `tzOffsetMin`, `primaryDurationMin`, `napMin`, `napCreditMin`, and chronologically sorted `naps[]` (`SleepNapSummary`). Bedtime/wake-up (`HH:MM → HH:MM`) and individual nap intervals always render in the recorded night's `tzOffsetMin` so cross-timezone travel never distorts wall-clock sleep times, while overnight stage proportions remain strictly based on the primary sleep episode.

### Sleep Score Formula (3 Weighted Components + Duration Cap)
Let `r = min(1, EffectiveDuration / max(180, SleepNeed))`.

1. **Duration Achieved (70%):** Super-linear curve so cutting sleep short carries a realistic penalty:

```math
S_{\mathrm{dur}} = r^{1.85} \times 100
```

2. **Restorative Sleep Stages (20%):** Evaluates Deep sleep (`20%` target) and REM (`23%` target) against **actual staged sleep duration** (`StagedMin = Deep + Light + REM`, Ohayon et al. 2004 adult PSG norms) so prior sleep debt is not double-penalized across both Duration and Stages (falls back to `S_dur` only if no stage breakdown exists):

```math
S_{\mathrm{deep}} = \min\left(100,\; \frac{\mathrm{DeepMin}}{0.20 \times \mathrm{StagedMin}} \times 100\right), \qquad S_{\mathrm{REM}} = \min\left(100,\; \frac{\mathrm{REMMin}}{0.23 \times \mathrm{StagedMin}} \times 100\right)
```

```math
S_{\mathrm{stage}} = \begin{cases} 0.5\,S_{\mathrm{deep}} + 0.5\,S_{\mathrm{REM}}, & \mathrm{StagedMin} > 0 \\ S_{\mathrm{dur}}, & \text{no stage breakdown} \end{cases}
```

3. **Continuity & Efficiency (10%) — Ohayon et al. (2017) NSF Consensus:** Scales efficiency from `75% → 0` through `85% → 50` (NSF "appropriate" threshold) to `95%+ → 100`, minus bounded penalties for prolonged wake after sleep onset (`WASO > 20 min`, max `-20`), delayed sleep onset latency (`SOL > 30 min`, `0.5/min`, max `-15`), and frequent awakenings (`> 1 bout`, `5/bout`, max `-15`). Split-night inter-segment awake gaps are included in `AwakeMin` and `Efficiency`:

```math
S_{\mathrm{cont}} = \max\left(0,\; \mathrm{clamp}\left(\frac{\mathrm{Efficiency} - 75}{20} \times 100,\; 0,\; 100\right) - P_{\mathrm{WASO}} - P_{\mathrm{SOL}} - P_{\mathrm{awk}}\right)
```

4. **Final Score** (anchored by a duration ceiling so a 5-hour night cannot score 90 just from high efficiency):

```math
\mathrm{SleepScore} = \mathrm{round}\left(\mathrm{clamp}\left(0.70\,S_{\mathrm{dur}} + 0.20\,S_{\mathrm{stage}} + 0.10\,S_{\mathrm{cont}},\; 0,\; \min(100,\; \mathrm{round}(100r + 2))\right)\right)
```

### Overnight HR Dip Timing (`calculateOvernightHrDip`)
When continuous overnight heart-rate samples cover at least `50%` of a primary sleep window (`≥ 3h`, `≥ 12` samples across `≥ 4` 15-minute bins), MiBand Pulse smooths HR into 15-minute bin medians to locate the true overnight HR nadir without optical single-sample spikes:
- **Early (`≤ 50%` of sleep span):** Rapid parasympathetic dominance and restorative recovery curve.
- **Mid (`51–75%`):** Typical overnight cardiovascular stabilization.
- **Late (`> 75%`):** Delayed HR recovery, often linked to late meals, evening intense exercise, alcohol, or acute physiological strain.

---

## 4. Training Load (ACWR) & Daily Target Strain

**Source:** `packages/core/src/analytics/trainingLoad.ts`

### Acute : Chronic Workload Ratio (ACWR) — Bias-Corrected Williams (2017) EWMA
Evaluated using **Bias-Corrected Exponentially Weighted Moving Averages (EWMA)** over a **56-day lookback** (`(1 - 2/29)^55 < 2%` tail residual, shared identically across `Today`, `Trends`, and `Activity`), eliminating the classic 7-day rolling-average "eclipse" cliff where a past hard workout dropping out of the 7-day window causes ACWR to move opposite to today's effort:
- **Decay Constants:** $\lambda_a = 2 / (7 + 1) = 0.25$ (7-day acute load) and $\lambda_c = 2 / (28 + 1) \approx 0.06897$ (28-day chronic fitness base).
- **Zero-Bias Normalization:** Accumulates $S_t = \lambda x_t + (1 - \lambda) S_{t-1}$ and $W_t = \lambda + (1 - \lambda) W_{t-1}$ with $\mathrm{EWMA}_t = S_t / W_t$, removing Day-1 anchor bias on shorter histories while converging asymptotically to exact Williams (2017) EWMA.
- **Non-Wear Gap Policy:** Short off-wrist gaps (`≤ 7` consecutive days without HR data) pause EWMA decay so charging/travel breaks do not create false overreaching upon return; prolonged gaps (`> 7` consecutive missing days) resume normal zero-load decay to reflect genuine detraining.
- **Partial-Day Protection:** If today is before `20:00` local time with `< 16 hours` of HR span, MiBand Pulse compares the EWMA ending yesterday against the EWMA including partial today and uses the higher acute window so morning checks (`TRIMP ≈ 0`) never drag acute load down by 25%.
- **Calibration Gate (trailing 28 days):** Requires **`≥ 14` worn days** in the trailing 28-day window **and** **`≥ 4` worn days** in the trailing 7-day window (an early ratio displays starting at `≥ 8` worn days in 28d).
- **Ratio** (the `8` TRIMP floor prevents noisy ACWR spikes for very sedentary baselines):

```math
\mathrm{ACWR} = \frac{\mathrm{acuteTrimp7d}}{\max(8,\; \mathrm{chronicTrimp28d})}
```

| Status | Condition | Meaning |
| --- | --- | --- |
| `calibrating` | `chronicWornDays < 14` **or** `acuteWornDays < 4` | Building reliable worn-day baseline |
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

- **Health Monitor Alert Cap:** When [Health Monitor (Body Anomaly Radar)](#8-health-monitor-body-anomaly-radar) returns `recommendRest: true` (`status === 'alert'`) and Recovery is not `pending`, the daily target band is unconditionally overridden to **`0–25%` (`0.0–5.3`)** with `loadAdjustment: 'capped'` and `adviceCode: 'health_alert_rest'`.
- **Overreaching Cap:** If `trainingLoad.status === 'overreaching'` and Recovery is not Red, both band bounds are reduced by `-10%` (`loadAdjustment: 'capped'`).
- **Undertraining Boost:** If `trainingLoad.status === 'undertraining'` and Recovery is Green, `loadAdjustment: 'boost'` nudges an aerobic session.

---

## 5. Cardio Fitness (Est. VO₂ max & Fitness Age)

**Source:** `packages/core/src/analytics/fitness.ts`

MiBand Pulse estimates VO₂ max (`mL/kg/min`) **strictly from real outdoor aerobic workouts** over the rolling 60-day window — **never** guessing from resting heart rate alone (which falsely inflates estimates for people with genetically low RHR).

### Prerequisites & Forgotten-Timer Safeguard
1. A valid resting HR baseline (`30 ≤ RHR < HRmax − 20`).
2. **Active HR-Zone Coverage Safeguard:** Whenever the band reports heart-rate zone durations (`sum(zonesSec) > 0`), the workout must spend at least **`65%`** of its recorded duration inside active HR zones for **outdoor running**, or **`35%`** for **outdoor brisk walking** (whose intensity sits closer to lower HR zones):

```math
\frac{\mathrm{warmup} + \mathrm{fatBurn} + \mathrm{aerobic} + \mathrm{anaerobic} + \mathrm{extreme}}{\mathrm{durationSec}} \ge \theta_{\mathrm{mode}} \qquad (\theta_{\mathrm{run}} = 0.65,\; \theta_{\mathrm{walk}} = 0.35)
```

This automatically rejects workouts where the user forgot to stop the timer and sat or strolled afterward.

### Dual-Mode Exercise Calibration

#### Priority 1 — Flat Outdoor Running (`running_calibrated`)
Collects up to the **10 most recent** qualifying flat outdoor runs within the 60-day window and smooths them in **chronological order (oldest → newest)** via a clamped EWMA (`α = 0.30`, anchoring the first 2 sessions via their mean and clamping any single-session jump to `±2.5 mL/kg/min`). This tracks genuine fitness progression faster than an unweighted median while resisting hot-day or fatigued-day outliers.

| Criterion | Requirement |
| --- | --- |
| Sport type | Contains `running`, excludes `trail`, `indoor`, `treadmill`, `mountain`, `cross_country`, `hike`, `walk` |
| Duration & Distance | `≥ 15 min` (`900 s`) **and** `≥ 1.5 km` (`1500 m`) |
| Speed | `90–350 m/min` (`5.4–21.0 km/h`, covers slow/easy jogging up to ~`11'06"/km`) |
| Cadence | `≥ 115 spm` (when reported by the band; filters mislabeled walks) |
| Aerobic Effort | `55% ≤ %HRR ≤ 98%` |
| Active Zone Coverage | `≥ 65%` (when reported) |
| Flat-Terrain Guard | Excludes hilly/steep sessions when elevation is reported: cumulative climb or descent `> 30 m/km` with `≥ 50 m` total, **or** net one-way grade `|gain − loss| / distance > 2.0%` with `≥ 50 m` (ignores GPS spikes `> distanceM` and keeps legacy runs with missing elevation) |

**Formula — ACSM Running Metabolic Equation with Slow-Jogging Economy Adjustment:**

The classic ACSM running equation (`0.200 × v + 3.5`) is formally validated for speeds **`≥ 134 m/min`** (`~8.0 km/h`, `7'30"/km`). Below `134 m/min` (`90–134 m/min`, slow jogging `5.4–8.0 km/h`), recreational runners exhibit higher biomechanical energy cost per meter due to greater vertical oscillation and braking (Hall et al. 2004; Loftin et al. 2010). To avoid systematically underestimating slow joggers without inflating standard/fast runners, MiBand Pulse applies a continuous, strictly monotonic linear ramp below `134 m/min` (`0.200` at `134 m/min` up to `0.220` at `90 m/min`, i.e., up to `+10%`):

```math
c(v) = \begin{cases} 0.200 & \text{if } v \ge 134\;\mathrm{m/min} \\ 0.200 + 0.020 \times \dfrac{134 - \max(90, v)}{134 - 90} & \text{if } 90 \le v < 134\;\mathrm{m/min} \end{cases}
```

```math
\mathrm{VO}_{2,\mathrm{pace}} = c(v) \times v_{\mathrm{m/min}} + 3.5
```

```math
\mathrm{VO}_2\max_{\mathrm{run}} = \mathrm{clamp}\left(3.5 + \frac{\mathrm{VO}_{2,\mathrm{pace}} - 3.5}{\%\mathrm{HRR}},\; 20,\; 78\right)
```

> **Tip on `HRmax`:** Age-based `HRmax` (`208 − 0.7 × age`) has an individual SD of ~`±10–12 bpm`. Setting your true observed **Custom Max HR** in **Settings** improves `%HRR` and VO₂ max accuracy.

#### Priority 2 — Flat Outdoor Brisk Walking (`walking_calibrated`)
Used automatically when **no** qualifying outdoor runs exist in the past 60 days, applying the same chronological clamped EWMA independently across up to the 10 most recent qualifying brisk walks.

| Criterion | Requirement |
| --- | --- |
| Sport type | Contains `walk`, excludes `indoor`, `treadmill`, `trail`, `mountain`, `hike` |
| Duration & Distance | `≥ 15 min` (`900 s`) **and** `≥ 1.6 km` (`1600 m` ≈ 1 mile) |
| Speed | `83–125 m/min` (`5.0–7.5 km/h` brisk flat walk) |
| Aerobic Effort | `30% ≤ %HRR ≤ 85%` |
| Active Zone Coverage | `≥ 35%` (when reported) |
| Flat-Terrain Guard | Excludes hilly walks when elevation is reported (`> 25 m/km` with `≥ 40 m` total, or `> 2.0%` net grade with `≥ 40 m`) |
| Profile Prerequisites | Adult age **`≥ 18`** and explicitly configured body weight (**`30–250 kg`** in Settings — never fabricated) |

**Formula — Kline et al. (1987) Rockport 1-Mile Walk Test:**

```math
\mathrm{VO}_2\max_{\mathrm{walk}} = \mathrm{clamp}\left(132.853 - 0.0769\,W_{\mathrm{lb}} - 0.3877\,\mathrm{Age} + 6.315\,S_{\mathrm{sex}} - 3.2649\,T_{1\mathrm{mi}} - 0.1565\,\mathrm{HR}_{\mathrm{avg}},\; 20,\; 62\right)
```

where `T_1mi = 1609.344 / v_(m/min)` (minutes per mile), `S_sex` is `1` (male), `0` (female), or `0.5` (other), and `W_lb = W_kg × 2.20462262`.

#### Uncalibrated State (`insufficient`)
If neither mode has any qualifying workout in the past 60 days, `vo2Max` and `fitnessAge` return `null`, and the UI displays a prompt encouraging a 15+ min outdoor run or brisk outdoor walk alongside the user's age-sex reference norm.

#### Per-Workout VO₂ max Display
Every individual workout in the **Workout Log** runs through the exact same `estimateWorkoutVo2Max()` function so qualifying runs and brisk walks display their individual session VO₂ max directly on the workout row.

### FRIEND Registry Norms, Rating & Fitness Age
50th-percentile linear age-sex reference norm (`Norm(age) = max(15, I − m × age)`):

| Sex | Intercept (`I`) | Slope (`m`) |
| --- | --- | --- |
| Male | `54.4` | `0.38` |
| Female | `45.8` | `0.34` |
| Other | `50.1` | `0.36` |

- **Fitness Age:**

```math
\mathrm{FitnessAge} = \mathrm{round}\left(\mathrm{clamp}\left(\frac{I - \mathrm{VO}_2\max}{m},\; \min(18, \mathrm{age}),\; \max(80, \mathrm{age})\right)\right)
```

- **Rating Tiers** (evaluated directly against the displayed scale thresholds):
  - **Superior:** `≥ 1.20 × Norm`
  - **Excellent:** `1.08–1.20 × Norm`
  - **Good:** `0.95–1.08 × Norm`
  - **Fair:** `0.82–0.95 × Norm`
  - **Poor:** `< 0.82 × Norm`

---

## 6. Daily Calorie Burn (Active kcal & BMR)

**Source:** `packages/core/src/analytics/energy.ts`, `packages/core/src/analytics/dashboard.ts`

### Basal Metabolic Rate (BMR) — Mifflin–St Jeor (1990)
Requires both height (`cm`) and weight (`kg`):

```math
\mathrm{BMR} = \mathrm{round}\left(10\,W_{\mathrm{kg}} + 6.25\,H_{\mathrm{cm}} - 5\,\mathrm{Age} + c_{\mathrm{sex}}\right), \qquad c_{\mathrm{sex}} = \begin{cases} +5, & \text{male} \\ -161, & \text{female} \\ -78, & \text{other} \end{cases}
```

### Heart-Rate Active Calories — Flex-HR (Spurr 1988) + Keytel Eq2 (2005) + Step NEAT
Estimates active burn above resting metabolism whenever body weight and HR samples exist:
1. **Flex-HR Threshold:** `FlexHR = max(95, round(RHR + 0.30 × max(40, HRmax − RHR)))`, using today's RHR or the 60-day personal RHR baseline before falling back to `60 bpm`. Raising the floor to `95 bpm` avoids crediting seated stress, posture changes, or caffeine as exercise.
2. **Sleep-Window Exclusion & Gap Handling:** Confirmed sleep intervals are excluded so elevated heart rate during REM dreams, warm rooms, or illness while asleep never credits active exercise calories. Gap handling matches Strain (off-wrist `> 15 min` capped to one slice; `1–15 min` periodic intervals capped at `10 min` with midpoint HR).
3. **Unified Keytel et al. (2005) Equation 2 (`kcal/min = kJ/min ÷ 4.184`):**
   - Always uses Keytel's higher-R² VO₂max-inclusive equation (which has strictly positive weight coefficients for both sexes). When exercise-calibrated `VO₂ max ∈ [20, 85]` is not yet available, it substitutes the age- and sex-matched **FRIEND Registry 50th-percentile norm**, eliminating the ~50% cliff when transitioning from uncalibrated to calibrated status:
     - Male: `-95.7735 + 0.634·HR + 0.404·VO₂max + 0.394·W_kg + 0.271·Age`
     - Female: `-59.3954 + 0.450·HR + 0.380·VO₂max + 0.103·W_kg + 0.274·Age`
     - Other/unspecified sex uses the exact midpoint of the male and female equations.
4. **Borderline Ramp & Net HR Active Burn:** Over the first `12 bpm` above `FlexHR`, active burn ramps linearly (`ramp = min(1, (HR − FlexHR + 1) / 12)`):

```math
\mathrm{ActiveKcal}_{\mathrm{slice}} = \max\left(0,\; \mathrm{EE}_{\mathrm{Keytel}} - \frac{\mathrm{BMR}}{1440}\right) \times \mathrm{ramp} \times \Delta t_{\min}
```

5. **Non-Exercise Step NEAT:** Everyday walking that remains below `FlexHR` is credited via `nonExerciseSteps = max(0, dailySteps − steppingActiveMinutes × 95)` at `0.032 kcal/step × (W_kg / 70)`. Non-step workout intervals (e.g., cycling, swimming, strength) are excluded from `steppingActiveMinutes` so bike rides never erase walking NEAT from the rest of the day.

### Device Reconciliation & Total Burn
- When body weight is configured and all-day HR coverage is **`≥ 120 min`**, MiBand Pulse directly trusts the calibrated HR + NEAT estimate (`source: 'heart_rate'`) so inflated device sedentary calories never override it, while still adding calories from any logged workout that had zero HR samples during its window.
- When body weight is unset or HR coverage is sparse (`< 120 min`), MiBand Pulse falls back to `deviceKcal = max(Mi Fitness daily active calories, sum of recorded workout calories)` (`source: 'device'`).
- `TotalCalories = BMR + ActiveCalories` (when BMR is available).

---

## 7. Steps, SpO₂ and Workout Summaries

**Source:** `packages/core/src/miclient/parsers.ts`, `packages/core/src/analytics/dashboard.ts`

- **Wearable-First Hourly Aggregation (Steps & Calories):** Raw Mi Fitness entries are bucketed by local hour. Within each hour, if hardware wearable entries exist, phone mirror streams (`mihlth.xiaomi.fitness.*`, `*.phone`, `*.app`) are ignored so steps are never double-counted; if the band wasn't worn during an hour, phone entries remain available as fallback.
- **Step Goal:** Defaults to `8,000` steps/day and can be customized per user in Settings.
- **Overlapping Workout Deduplication:** Parallel workout streams synced from multiple Xiaomi endpoints/devices with significant time overlap are deduplicated before aggregating calories, duration, and VO₂ max.
- **Daily & Workout SpO₂:** Today's card displays the mean of overnight sleep-window SpO₂ readings (falling back to all readings on that date if no overnight window exists), while Recovery's low-SpO₂ penalty strictly evaluates the overnight primary-sleep median with `≥ 3` samples. Each workout summary aggregates SpO₂ readings overlapping `[startTime − 30 min, endTime + 30 min]` (`spo2Avg`, `spo2Min`, `spo2Max`) via single-query range fetch and binary search.

---

## 8. Health Monitor (Body Anomaly Radar)

**Source:** `packages/core/src/analytics/healthMonitor.ts`, `packages/core/src/analytics/travel.ts`, `packages/core/src/analytics/trainingLoad.ts`

Early autonomic stress, overtraining, and acute illness often shift overnight physiological vitals **1–2 days before** subjective symptoms appear. `calculateHealthMonitor` screens up to **4 overnight vital signals** against your rolling **60-day MAD-Winsorized personal baselines** (shared with Recovery's `computeStats`) and escalates cleanly across four states: `calibrating`, `normal`, `watch`, and `alert`.

### Calibration & Outlier Hygiene
- **First-Week Guard (`MIN_BASELINE_DAYS = 7`):** Baseline-relative Z-score signals (`rhr` and `hrv`) require at least **7 valid prior nights** before they can fire, preventing false alarms during initial onboarding.
- **MAD Winsorization (`computeStats`):** Whenever a 60-day baseline has `≥ 7` nights, values outside `median ± 3 × max(0.5 × minStd, 1.4826 × MAD)` are Winsorized before computing `μ` and `s = max(minStd, SD_(n-1))`, ensuring a single fever night or loose-strap artifact cannot inflate your variance for the next two months.
- **Overnight SpO₂ Median:** Requires `≥ 3` valid readings inside the primary overnight sleep window to reject single-sample motion noise.

### Four Overnight Signal Thresholds

| Signal (`key`) | Valid Range | Baseline (`minStd`) | `elevated` | `alert` |
| --- | --- | --- | --- | --- |
| **Resting HR (`rhr`)** | `30–130 bpm` | `≥ 7d` (`2.5 bpm`) | `z ≥ +1.5` **AND** `Δ ≥ +3.0 bpm` | `z ≥ +2.0` **AND** `Δ ≥ +4.0 bpm` |
| **Overnight `ln(HRV)` (`hrv`)** | `5–300 ms` | `≥ 7d` (`0.12` log-space) | `z ≤ −1.0` | `z ≤ −1.5` |
| **Overnight SpO₂ Median (`spo2`)** | `70–100%` (`≥ 3` samples) | Optional `≥ 7d` (`0.8%`) | `< 95%` | `< 94%` **OR** (`≤ μ − 2.5` **AND** `< 95.5%`) |
| **Respiratory Rate (`breath_rate`)** | `6–40 br/min` *(if reported)* | Optional `≥ 7d` (`1.0 br/min`) | `≥ 20` **OR** (`z ≥ +1.5` **AND** `Δ ≥ +1.5`) | `≥ 21` **OR** (`z ≥ +2.0` **AND** `Δ ≥ +2.0`) |

> HRV `delta` is reported as percentage change relative to the **geometric baseline mean** `exp(μ_lnHRV)` so the displayed `+` / `−` sign always agrees with `z_lnHRV`.

### Overall Status Escalation & Reason Codes

Let `flagged` denote signals with severity `elevated` or `alert`, and `alertSignals` denote signals with severity `alert`.

- **`alert` ("Rest Advised", `recommendRest: true`)** — triggered when **any** of the following hold:
  1. Both `rhr` and `hrv` are `alert` (`rhrAlert && hrvAlert`),
  2. `spo2` is `alert`,
  3. At least `2` signals are `alert` (`alertSignals.length ≥ 2`), or
  4. `z_RHR ≥ +2.5` **AND** `flagged.length ≥ 2`.
- **`watch` ("Watch Closely")** — when not `alert`, triggered when:
  - **Normal mode (`jetLagProtection = false`):** `(rhrFlagged && hrvFlagged)` **OR** `rhrAlert` **OR** `breathAlert` **OR** `z_lnHRV ≤ −2.0`.
  - **Cross-Timezone Jet-Lag Protection (`jetLagProtection = true`):** Active during circadian adaptation after crossing `≥ 3 hours` of timezone offset (`travel.ts`). Suppresses marginal RHR/HRV-only `watch` alerts while retaining all `alert` triggers and strong `watch` signals (`breathAlert`, `z_RHR ≥ +2.5 ∧ Δ ≥ +6.0 bpm`, `z_lnHRV ≤ −2.5`, or one of RHR/HRV at `alert` while the other is `flagged`).
- **`normal`:** At least one signal was evaluated and neither `alert` nor `watch` fired.
- **`calibrating`:** No signal could be evaluated yet (e.g., fewer than 7 baseline nights and no overnight SpO₂ / respiratory rate).

Emitted `reasonCodes` (only when `status` is `watch` or `alert`):
- `rhr_hrv_strain` (when both RHR and HRV are flagged), otherwise individual `rhr_spike` / `hrv_drop`; plus `low_spo2` and `breath_rate_elevated`.

### Cross-Timezone Travel & Jet-Lag Adaptation (`travel.ts`)
`calculateTravelStatus` monitors daily recorded UTC offsets (`tzOffsetMin`) to detect real long-haul flights while ignoring 1-hour DST changes, 1–2 hour regional hops, 1-day layovers, and single-day firmware glitches:
- **Date-Line-Safe Circular Shift (`circularTzShiftMin`):** Computes the shortest signed circadian shift on a 24-hour clock in `(-720, +720]` minutes (e.g., Taipei `UTC+8` → Los Angeles `UTC-8` resolves to `+8h` eastward rather than `−16h`). Requires **`|shift| ≥ 3 hours`** relative to an **established origin timezone** (`≥ 2` days within the prior 30 days, allowing `≤ 60 min` DST variance) and recent data (`≤ 2` days stale).
- **Directional Circadian Adaptation Window (`2–7` days):** Because advancing the circadian clock (eastward travel) adapts slower than delaying it (westward travel, Eastman & Burgess 2009):

```math
D_{\mathrm{adapt}} = \begin{cases} \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.2} \right\rceil,\; 2,\; 7\right), & \text{Eastward } (\Delta h > 0) \\[10pt] \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.5} \right\rceil,\; 2,\; 7\right), & \text{Westward } (\Delta h < 0) \end{cases}
```

While `0 ≤ daysSinceArrival < D_adapt`, `jetLagProtection` activates automatically on Health Monitor and displays remaining adaptation days.

### Target Strain Integration & Disclaimer
- When `recommendRest === true` (i.e., `status === 'alert'`) and Recovery is not `pending`, [`calculateTargetStrain`](#daily-target-strain-guidance) overrides today's recommended strain band to **`0–25%` (`0.0–5.3`)** with `loadAdjustment: 'capped'` and `adviceCode: 'health_alert_rest'`.
- **Non-Medical Disclaimer:** Health Monitor is a wellness trend radar, **not** a medical diagnostic device. Always consult a qualified clinician if you feel persistently unwell.

---

## 9. Daytime Stress & Autonomic HR Stress (1–100)

**Source:** `packages/core/src/analytics/stress.ts`, `packages/core/src/analytics/dailyOverview.ts`, `packages/core/src/analytics/trends.ts`

Xiaomi's built-in daytime PPG/HRV stress metric frequently compresses most waking hours into a flat "relaxed" band (`~20–40`) with minimal diurnal sensitivity. Inspired by the **Whoop Stress Monitor**, MiBand Pulse defaults to its own **Autonomic HR Stress Engine** (`stressSource: 'autonomic'`), while keeping a one-click setting in **Settings → Profile & Daily Goals** to switch back to Xiaomi native device stress (`'device'`). Both `Today` and `Trends` invoke the exact same `resolveDailyStress` pipeline for 100% parity.

### Step 1 — Personal Baseline, Non-Exercise Exclusions & Adaptive Binning (`deriveAutonomicStressSamples`)
- **Prerequisites:** Valid personal resting HR anchor `RHR_base ∈ [30, 120] bpm` (60-day personal RHR baseline mean, falling back to today's RHR), heart rate reserve `HRR = HRmax − RHR_base ≥ 40 bpm`, and `≥ 3` awake HR samples (`30–230 bpm`).
- **Awake Calm Anchor:** Models normal seated waking baseline slightly above overnight resting HR:

```math
\mathrm{CalmRef} = \mathrm{RHR}_{\mathrm{base}} + 0.08 \times \mathrm{HRR}
```

- **Strict Sleep & Exercise Exclusion Windows** (preventing workouts or overnight awakenings from appearing as daytime stress):
  1. **Full Sleep Envelopes:** Excludes the complete start-to-end envelope of primary overnight sleep and daytime naps (`extractSleepEnvelopeIntervalsForDate`), ensuring brief 3 AM awakenings never leak into daytime curves.
  2. **Logged Workouts + Cross-Midnight EPOC Buffer:** Excludes `[startTime − 2 min, endTime + 45 min]` across both yesterday's and today's logged workouts so post-exercise oxygen consumption (EPOC) never creates false post-workout stress spikes.
  3. **Unlogged Exercise & Cooldown Filter:** Discards any bin whose local-hour step count is `≥ 3,000 steps/hr`, **or** where `max(HR) ≥ RHR_base + 0.50 × HRR` combined with either `hourlySteps ≥ 1,000` or `median(HR) ≥ RHR_base + 0.50 × HRR`. When `max(HR) ≥ RHR_base + 0.60 × HRR` (vigorous unlogged exertion), an additional **15-minute cooldown** is excluded after the bin.
- **Cadence-Adaptive Binning:** Automatically detects the wearable's median awake HR sampling cadence `Δt_med`:

| Detected Awake HR Cadence (`Δt_med`) | Bin Width (`binMin`) | Min Samples / Bin |
| --- | --- | --- |
| `≤ 3 min` (1-min continuous monitoring) | **`15 min`** | `3` |
| `3–12 min` (5–10 min periodic monitoring) | **`30 min`** | `2` |
| `> 12 min` (sparse 30-min monitoring) | **`60 min`** | `2` |

### Step 2 — 25th-Percentile Floor HR (`p25`), Walking-Lift Compensation & Smoothing
Inside each qualifying awake bin, MiBand Pulse evaluates the **25th-percentile floor heart rate (`HR_p25`)** instead of the bin mean so standing up, climbing a flight of stairs, or brief optical motion spikes do not fabricate stress peaks, while **sustained sympathetic arousal** still lifts the entire floor cleanly.

1. **Continuous Hourly Step-Lift Compensation:** Subtracts expected cardiovascular drift from everyday light walking above `250 steps/hr` (capped at `12 bpm`):

```math
\mathrm{WalkLift}_{\mathrm{bpm}} = \begin{cases} 0, & \mathrm{steps/hr} \le 250 \\ \min\left(12,\; \dfrac{\mathrm{steps/hr} - 250}{1000} \times 4.5\right), & \mathrm{steps/hr} > 250 \end{cases}
```

2. **HRR-Normalized Stress Score (`1–100`):**

```math
\mathrm{Score}_{\mathrm{raw}} = \mathrm{clamp}\left(20 + \frac{(\mathrm{HR}_{p25} - \mathrm{WalkLift}_{\mathrm{bpm}}) - \mathrm{CalmRef}}{\mathrm{HRR}} \times 300,\; 1,\; 100\right)
```

| Adjusted Floor HR Elevation (`(HR_p25 − WalkLift − CalmRef) / HRR`) | Raw Stress Score | Zone |
| --- | --- | --- |
| `0%` (right at calm seated anchor) | `20` | Relaxed (`1–29`) |
| `+10% HRR` (light everyday focus) | `50` | Normal (`30–59`) |
| `+15% HRR` (sustained cognitive / physiological tension) | `65` | Moderate (`60–79`) |
| `≥ +20% HRR` (strong sympathetic activation) | `80–100` | High (`80–100`) |

3. **Contiguous Triangular Smoothing:** Requires `≥ 2` scored bins and applies a light 3-point triangular filter `[0.2, 0.6, 0.2]` **strictly across adjacent bins** (`gap ≤ 2 × binWidth`), never smearing across sleep, workouts, or off-wrist gaps.

### Step 3 — Native Fallback, Zone Distribution & Stress Balance (`resolveDailyStress`, `calculateDailyStress`)
- **Graceful Fallback:** When `stressSource === 'autonomic'` yields `< 2` valid awake bins (e.g., band not worn or continuous HR disabled), `resolveDailyStress` transparently falls back to Xiaomi native device stress (`source: 'device'`, sleep-excluded with adaptive gap weighting capped at `15 min`, contiguous gap limit `30 min`). Autonomic bins integrate at their exact fixed width (`nominalStepMin`).
- **Four Stress Zones** (percentages rounded via largest-remainder method so totals always sum to `100%`):
  - **Relaxed (`1–29`)** · **Normal (`30–59`)** · **Moderate (`60–79`)** · **High (`80–100`)**
- **Autonomic Balance Score (`0–100`):** Combines time-weighted average stress with an extra penalty for prolonged moderate/high bouts:

```math
\mathrm{HighPenalty} = \min\left(20,\; 0.5 \times \%\mathrm{High} + 0.2 \times \%\mathrm{Moderate}\right)
```

```math
\mathrm{BalanceScore} = \mathrm{clamp}\left(\mathrm{round}\left(100 - 0.85 \times \mathrm{Stress}_{\mathrm{avg}} - \mathrm{HighPenalty}\right),\; 0,\; 100\right)
```

  - **`restorative` (`≥ 67`):** Calm, predominantly parasympathetic daytime profile.
  - **`balanced` (`40–66`):** Normal mix of focused load and restorative recovery.
  - **`strained` (`< 40`):** Sustained daytime sympathetic load; prioritize evening wind-down.

### Step 4 — Daytime Stress → Next-Morning HRV Correlation (`calculateStressHrvCorrelation`)
On the **Trends** page, MiBand Pulse pairs each day `d`'s daytime stress average with day `d + 1`'s overnight HRV (`5–300 ms`) to quantify how daytime tension affects overnight recovery:
- **Statistical Guardrails:** Requires **`≥ 7` valid consecutive pairs**, **`≥ 2` days** in both higher-stress and calmer buckets, and **`≥ 6` points** of mean stress contrast between buckets so sparse or flat distributions never output noisy insights.
- **Adaptive Split:** Prefers a natural **`45`-point** split (`≥ 45` vs `< 45`), automatically falling back to the user's personal median stress when most days fall on one side.
- **Reported Impact:**

```math
\mathrm{HRVDiff\%} = \mathrm{round}\left(\frac{\overline{\mathrm{HRV}}_{\text{after high-stress}} - \overline{\mathrm{HRV}}_{\text{after calm}}}{\overline{\mathrm{HRV}}_{\text{after calm}}} \times 100\right)
```

---

## Key Scientific References

1. **Tanaka H, Monahan KD, Seals DR.** *Age-predicted maximal heart rate revisited.* J Am Coll Cardiol. 2001;37(1):153–156.
2. **Banister EW.** *Modeling elite athletic performance.* In: Physiological Testing of the High-Performance Athlete. 1991.
3. **Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M.** *Training adaptation and heart rate variability in elite endurance athletes.* Sports Med. 2013;43(9):773–781.
4. **ACSM.** *ACSM's Guidelines for Exercise Testing and Prescription* (Running metabolic equation: `VO₂ = 0.2 × v + 3.5`).
5. **Kline GM, Porcari JP, Hintermeister R, et al.** *Estimation of VO₂ max from a one-mile track walk, gender, age, and body weight.* Med Sci Sports Exerc. 1987;19(3):253–259.
6. **Kaminsky LA, Arena R, Myers J.** *Reference standards for cardiorespiratory fitness measured with cardiopulmonary exercise testing: data from the FRIEND Registry.* Mayo Clin Proc. 2015;90(11):1515–1523.
7. **Mifflin MD, St Jeor ST, et al.** *A new predictive equation for resting energy expenditure in healthy individuals.* Am J Clin Nutr. 1990;51(2):241–247.
8. **Spurr GB, Prentice AM, Murgatroyd PR, et al.** *Energy expenditure from minute-by-minute heart-rate recording: comparison with indirect calorimetry (Flex-HR).* Am J Clin Nutr. 1988;48(3):552–559.
9. **Keytel LR, Goedecke JH, Noakes TD, et al.** *Prediction of energy expenditure from heart rate monitoring during submaximal exercise.* J Sports Sci. 2005;23(3):289–297.
10. **Williams S, West S, Cross MJ, Stokes KA.** *Better way to determine the acute:chronic workload ratio?* Br J Sports Med. 2017;51(3):209–210.
11. **Swain DP, Leutholtz BC.** *Heart rate reserve is equivalent to %VO₂ reserve, not to %VO₂max.* Med Sci Sports Exerc. 1997;29(3):410–414.
12. **Ohayon M, Wickwire EM, Hirshkowitz M, et al.** *National Sleep Foundation's sleep quality recommendations: first report.* Sleep Health. 2017;3(1):6–19.
13. **Ohayon MM, Carskadon MA, Guilleminault C, Vitiello MV.** *Meta-analysis of quantitative sleep parameters from childhood to old age in healthy individuals.* Sleep. 2004;27(7):1255–1273.
14. **Hall C, Figueroa A, Fernhall B, Kanaley JA.** *Energy expenditure of walking and running: comparison with prediction equations.* Med Sci Sports Exerc. 2004;36(12):2128–2134.
15. **Eastman CI, Burgess HJ.** *How to travel the world without jet lag.* Sleep Med Clin. 2009;4(2):241–255.
16. **Shaffer F, Ginsberg JP.** *An overview of heart rate variability metrics and norms.* Front Public Health. 2017;5:258.
