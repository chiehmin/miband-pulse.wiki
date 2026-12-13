# Metrics & Algorithms Reference

> [切換至繁體中文版 (Traditional Chinese)](Metrics-and-Algorithms-zh-TW)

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

### Heart Rate Zones (Minutes)
Each integrated slice `Δt_min` is bucketed by `%HRmax = effectiveBpm / HRmax`:
- **Zone 1 (Recovery):** `50–60% HRmax`
- **Zone 2 (Aerobic / Fat Burn):** `60–70% HRmax`
- **Zone 3 (Tempo):** `70–80% HRmax`
- **Zone 4 (Threshold):** `80–90% HRmax`
- **Zone 5 (Anaerobic / VO₂ max):** `≥ 90% HRmax`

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
- **Nap-only days** (no episode ≥ 3h) keep `score: null` and `hasOvernight: false` so a short daytime nap never triggers a false Red Recovery; naps reduce sleep debt at `35%` credit.
- On days with an overnight episode, daytime naps contribute **`35%` effective duration credit**:

```math
\mathrm{EffectiveDuration} = \mathrm{OvernightMin} + \mathrm{round}(0.35 \times \mathrm{NapMin})
```

### Sleep Score Formula (3 Weighted Components + Duration Cap)
Let `r = min(1, EffectiveDuration / max(180, SleepNeed))`.

1. **Duration Achieved (70%):** Super-linear curve so cutting sleep short carries a realistic penalty:

```math
S_{\mathrm{dur}} = r^{1.85} \times 100
```

2. **Restorative Sleep Stages (22%):** Evaluates Deep sleep against `20%` of Sleep Need and REM against `23%` of Sleep Need (falls back to `S_dur` only if the band recorded no stage breakdown):

```math
S_{\mathrm{deep}} = \min\left(100,\; \frac{\mathrm{DeepMin}}{0.20 \times \mathrm{SleepNeed}} \times 100\right), \qquad S_{\mathrm{REM}} = \min\left(100,\; \frac{\mathrm{REMMin}}{0.23 \times \mathrm{SleepNeed}} \times 100\right)
```

```math
S_{\mathrm{stage}} = \begin{cases} 0.5\,S_{\mathrm{deep}} + 0.5\,S_{\mathrm{REM}}, & \mathrm{Deep} + \mathrm{Light} + \mathrm{REM} > 0 \\ S_{\mathrm{dur}}, & \text{no stage breakdown} \end{cases}
```

3. **Continuity & Efficiency (8%):** Tight scale (`85% → 0`, `100% → 100`) minus a penalty only for prolonged wakefulness above `20 min` (avoiding double-counting brief awakenings already reflected in efficiency). For unified split-night episodes, the inter-segment awake gap between sub-sessions is included in `AwakeMin` and `Efficiency` so the score matches the awake gap shown in the hypnogram:

```math
S_{\mathrm{cont}} = \max\left(0,\; \mathrm{clamp}\left(\frac{\mathrm{Efficiency} - 85}{15} \times 100,\; 0,\; 100\right) - \min\left(25,\; \max(0,\; \mathrm{AwakeMin} - 20)\right)\right)
```

4. **Final Score** (anchored by a duration ceiling so a 5-hour night cannot score 90 just from high efficiency):

```math
\mathrm{SleepScore} = \mathrm{round}\left(\mathrm{clamp}\left(0.70\,S_{\mathrm{dur}} + 0.22\,S_{\mathrm{stage}} + 0.08\,S_{\mathrm{cont}},\; 0,\; \min(100,\; \mathrm{round}(100r + 2))\right)\right)
```

---

## 4. Training Load (ACWR) & Daily Target Strain

**Source:** `packages/core/src/analytics/trainingLoad.ts`

### Acute : Chronic Workload Ratio (ACWR)
Evaluated over up to **28 days** starting from the first day with HR data (`activeSpanDays`), normalizing strictly by **actual worn days** (`hasHrData: true`):
- **Acute Load (`acuteTrimp7d`):** Mean raw TRIMP per worn day over the most recent `min(7, activeSpanDays)` days.
- **Chronic Load (`chronicTrimp28d`):** Mean raw TRIMP per worn day over the full active span (up to 28 days). Excluding non-wear days from the denominator prevents charging/off-wrist gaps from masquerading as `0`-TRIMP rest days and triggering false overreaching upon return.
- **Partial-Day Protection:** If today is before `20:00` local time with `< 16 hours` of HR span, MiBand Pulse compares the window ending yesterday against the window including partial today and uses the higher acute window so morning checks never artificially drop your training load or weekly totals.
- **Calibration Gate:** Requires **`≥ 14` worn days** in the 28-day chronic window **and** **`≥ 4` worn days** in the 7-day acute window so ACWR is non-tautological and never fabricated from sparse non-wear gaps.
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
Uses up to the **5 most recent** qualifying flat outdoor runs and takes their **median** (protecting against single-day outliers).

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
Used automatically when **no** qualifying outdoor runs exist in the past 60 days. Takes the **median** of up to the 5 most recent qualifying brisk walks.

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

### Heart-Rate Active Calories — Flex-HR (Spurr 1988) + Keytel (2005)
Estimates active burn above resting metabolism whenever body weight and HR samples exist:
1. **Flex-HR Threshold:** `FlexHR = round(RHR + 0.25 × max(40, HRmax − RHR))`, using today's RHR or the 60-day personal RHR baseline before falling back to `60 bpm`. Below `FlexHR`, expenditure is assumed to be covered by BMR (`0` active kcal).
2. **Sleep-Window Exclusion & Gap Handling:** Confirmed sleep intervals are excluded so elevated heart rate during REM dreams, warm rooms, or illness while asleep never credits active exercise calories. Gap handling matches Strain (off-wrist `> 15 min` capped to one slice; `1–15 min` periodic intervals capped at `10 min` with midpoint HR).
3. **Keytel et al. (2005) Total EE (`kcal/min = kJ/min ÷ 4.184`):**
   - When exercise-calibrated `VO₂ max ∈ [20, 85]` is available (higher R²):
     - Male: `-95.7735 + 0.634·HR + 0.404·VO₂max + 0.394·W_kg + 0.271·Age`
     - Female: `-59.3954 + 0.450·HR + 0.380·VO₂max + 0.103·W_kg + 0.274·Age`
   - Otherwise (standard HR-only Keytel equation):
     - Male: `-55.0969 + 0.6309·HR + 0.1988·W_kg + 0.2017·Age`
     - Female: `-20.4022 + 0.4472·HR − 0.1263·W_kg + 0.0740·Age`
   - Other/unspecified sex uses the exact midpoint of the male and female equations.
4. **Borderline Ramp & Net Active Burn:** Over the first `10 bpm` above `FlexHR`, active burn ramps linearly (`ramp = min(1, (HR − FlexHR + 1) / 10)`) so brief posture or stress elevations do not jump straight to exercise-level burn:

```math
\mathrm{ActiveKcal}_{\mathrm{slice}} = \max\left(0,\; \mathrm{EE}_{\mathrm{Keytel}} - \frac{\mathrm{BMR}}{1440}\right) \times \mathrm{ramp} \times \Delta t_{\min}
```

### Device Reconciliation & Total Burn
- `deviceKcal = max(Mi Fitness daily active calories, sum of recorded workout calories)`.
- When HR coverage `≥ 30 min` and HR-estimated active kcal `≥ deviceKcal`, MiBand Pulse uses the HR estimate (`source: 'heart_rate'`); otherwise if `deviceKcal > 0`, it adopts `deviceKcal` (`source: 'device'`) so logged workouts are never undercounted.
- `TotalCalories = BMR + ActiveCalories` (when BMR is available).

---

## 7. Steps, SpO₂ and Workout Summaries

**Source:** `packages/core/src/miclient/parsers.ts`, `packages/core/src/analytics/dashboard.ts`

- **Wearable-First Hourly Aggregation (Steps & Calories):** Raw Mi Fitness entries are bucketed by local hour. Within each hour, if hardware wearable entries exist, phone mirror streams (`mihlth.xiaomi.fitness.*`, `*.phone`, `*.app`) are ignored so steps are never double-counted; if the band wasn't worn during an hour, phone entries remain available as fallback.
- **Step Goal:** Defaults to `8,000` steps/day and can be customized per user in Settings.
- **Overlapping Workout Deduplication:** Parallel workout streams synced from multiple Xiaomi endpoints/devices with significant time overlap are deduplicated before aggregating calories, duration, and VO₂ max.
- **Daily & Workout SpO₂:** Today's card displays the mean of overnight sleep-window SpO₂ readings (falling back to all readings on that date if no overnight window exists), while Recovery's low-SpO₂ penalty strictly evaluates the overnight primary-sleep median with `≥ 3` samples. Each workout summary aggregates SpO₂ readings overlapping `[startTime − 30 min, endTime + 30 min]` (`spo2Avg`, `spo2Min`, `spo2Max`) via single-query range fetch and binary search.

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
