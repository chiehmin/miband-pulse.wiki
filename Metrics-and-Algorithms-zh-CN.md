# 健康指标与算法详解

> [English](Metrics-and-Algorithms) · [繁體中文](Metrics-and-Algorithms-zh-TW) · **简体中文**

MiBand Pulse 的每一项健康指标均在 `@miband-pulse/core`（`packages/core/src/analytics/`）中以完全透明、可复现的公式计算。无论是自建 Docker／Node.js 服务器、iOS／Android 原生 App 还是在线 Demo，全部共用同一套核心引擎，确保「今日（Today）」与「趋势（7D / 30D / 60D）」数值 100% 一致。

---

## 0. 共用参数、60 天基线与数据清洗

在计算每日分数之前，系统会先对小米云端原始数据进行标准化与清洗（`dashboard.ts`、`parsers.ts`、`sleep.ts`）。

### 最大心率（HRmax）
若用户未在设置中自定义最大心率（允许范围 `120–230 bpm`），采用 **Tanaka et al. (2001)** 公式：

```math
\mathrm{HR}_{\max} = \mathrm{round}\left(208 - 0.7 \times \mathrm{clamp}(\mathrm{Age}, 12, 100)\right)
```

### 静息心率（RHR）三层解析优先级
每个本地日期按以下顺序获取（`resolveRestingHr`）：
1. **手环上报静息心率**：优先采用小米云端 `resting_heart_rate` 字段。
2. **夜间主睡眠加权平均心率**：若无显式字段，取当日最长夜间睡眠区段（总长 ≥ 180 分钟，含分段睡眠合并）的时长加权平均心率（限 `25–220 bpm`）。
3. **全日心率第 10 百分位（P10）兜底**：须满足全天心率时间跨度 ≥ 6 小时且覆盖 ≥ 12 个不同分钟桶（先按每分钟取平均，避免运动时的逐秒密集采样把 P10 拉偏）。若均不足则为 `null`。

### 夜间 HRV
严格取当日醒来日期下「**夜间主睡眠区段（≥ 180 分钟）**」内含有 `avgHrvMs`（有效范围 `5–300 ms`）的时长加权平均作为当日夜间 HRV，避免白天午睡干扰夜间恢复指标。

### 滚动 60 天个人基线
计算任意目标日 `d` 的指标时，HRV 与 RHR 个人基线严格取前 60 天 **`[d - 60天, d - 1天]`**（**不含当日 `d` 本身**，避免当日数值污染自己的基线）。`Today` 与 `Trends` 使用完全一致的逐日滚动回填逻辑（包含 RHR 三层兜底、逐日 VO₂ max 校准与睡眠窗口），切换 7D / 30D / 60D 不会出现任何分数跳动。

### 睡眠去重与跨午夜分段睡眠合并
- **先跨午夜合并、再归属日期**：系统会先在完整连续时间轴上完成重叠去重与分段睡眠合并（间隔 ≤ 3 小时），最后再按「整段睡眠最终醒来时间」归入该本地日期；避免半夜醒来后跨过午夜继续睡时被硬拆成两天。
- **重叠记录去重（`dedupeStoredSleepRows`）**：小米云端可能同时存在 `sleep` 与 `watch_night_sleep` 两条记录；只要重叠率 ≥ 50% 或起点差距 ≤ 5 分钟就会合并，优先保留含 HRV 与睡眠分期的记录，并从次要记录补齐缺少的 HRV、平均心率、分期数据与较完整的起止时间边界；未佩戴手环的日子则保留手机端睡眠兜底记录。
- **分段夜眠合并（`groupSleepEpisodes`）**：相邻睡眠记录间隔 ≤ 3 小时会被视为同一段连续睡眠（例如半夜醒来 30 分钟后继续睡），避免把其中一段误判成午睡。
- **主睡眠 vs. 午睡**：仅取当日最长且总长 ≥ 180 分钟（3 小时）的单一区段作为夜间主睡眠；同日其余较短或次要区段均按白天午睡权重（`35%`）计入。

### 跨时区事件归属（`tzOffsetMin`）
每条睡眠记录、运动记录与时间序列数据均保留小米端录制当下的本地 UTC 偏移量（`tzOffsetMin`）。历史醒来日期、入睡／起床时间、作息规律性与运动记录一律按**事件发生地的当地时间**归属与显示，避免跨时区飞行后回看记录时发生跨日错位或时钟偏移。

---

## 1. 恢复度 Recovery Score（0–100）

**代码：** `packages/core/src/analytics/recovery.ts`

衡量自主神经与身体相对于「**你自己的滚动 60 天基线**」的恢复状态，而非与陌生人的平均值比较。

### 组成权重

| 组成指标 | 默认权重 | 计算方式 | 标准差下限（σ min） |
| --- | --- | --- | --- |
| **夜间 HRV** | **45%** | 自然对数空间 Z-score（`ln(RMSSD)`，Plews / Buchheit） | `0.12`（对数空间） |
| **静息心率（RHR）** | **30%** | 反向 Z-score（低于平时均值 = 恢复较佳） | `2.5 bpm` |
| **睡眠分数** | **25%** | 直接代入当日睡眠分数（`0–100`） | — |

若当日缺少 HRV 或 RHR（例如旧款手环无夜间 HRV），系统会将剩余有效项目的权重**自动归一化至 100%**；若三项均尚未同步（例如凌晨还没睡觉），返回 `score: null, zone: 'pending'`（等待睡眠）。

### Z-Score 计算
以 60 天样本标准差 `s = max(σ_min, SD_(n-1))` 计算：

```math
z_{\mathrm{HRV}} = \frac{\ln(\mathrm{HRV}_{\mathrm{today}}) - \mu_{\ln\mathrm{HRV}}}{s_{\ln\mathrm{HRV}}}, \qquad z_{\mathrm{RHR}} = \frac{\mu_{\mathrm{RHR}} - \mathrm{RHR}_{\mathrm{today}}}{s_{\mathrm{RHR}}}
```

前两天尚不足 **3 晚**有效基线时，HRV／RHR 分项维持中性 `70` 分，避免第 2 天因单一前日样本造成 Z-score 断崖式剧烈震荡；只要任一有效基线项目累计天数 `< 7 天`，仍标记 `calibrating: true`（基线校准中）。此外，界面显示的 HRV 基线均值与 `hrvDeltaPct` 一律采用**几何平均** `exp(mean(ln HRV))` 计算，确保增减百分比的正负号永远与 `ln(HRV)` Z-score 一致（消除 Jensen 不等式导致的正负号矛盾）。

### 非对称 Z-Score 分数映射（`zScoreToSubScore`）
将 `z` 限制在 `[-2.5, +2.0]`，个人基线值（`z = 0`）对应 `70` 分；负向斜率（`-26/σ`）比正向（`+15/σ`）更陡峭，让生病、饮酒或过度疲劳能切实落入红区：

```math
\mathrm{SubScore}(z) = \begin{cases} \mathrm{round}\left(\mathrm{clamp}(70 + 15z,\; 5,\; 100)\right), & z \ge 0 \\ \mathrm{round}\left(\mathrm{clamp}(70 + 26z,\; 5,\; 100)\right), & z < 0 \end{cases}
```

| Z-Score（`z`） | `+2.0σ` | `+1.5σ` | `0σ`（平时均值） | `-1.0σ` | `-1.5σ` | `-2.5σ` |
| --- | --- | --- | --- | --- | --- | --- |
| **分项分数** | `100` | `93` | `70` | `44` | `31` | `5` |

### 夜间血氧扣分与分区
- 仅采集**夜间主睡眠窗口内**的血氧读数计算**中位数**，且须满足至少 **`3` 条有效读数**（避免白天单次手环松动误测造成恢复度无端扣分）。若夜间中位数 `< 94%`，扣除异常血氧惩罚：

```math
\mathrm{Penalty}_{\mathrm{SpO}_2} = \min\left(15,\; \mathrm{round}\left((94 - \mathrm{SpO}_{2,\mathrm{median}}) \times 5\right)\right)
```

- 最终分数限制在 **`1–100`**：
  - **绿灯（`67–100`）**：状态极佳，适合安排高强度训练或进阶负荷。
  - **黄灯（`34–66`）**：状态平稳，适合中度有氧或常规活动。
  - **红灯（`1–33`）**：恢复偏低，建议以休息或低强度恢复为主。

### 7 日 HRV 平衡状态（`calculateHrvStatus`）
为了区分单晚波动与连续数天的自主神经趋势，**趋势页（Trends）** HRV 卡片另以近 7 晚 `ln(RMSSD)` 几何均值对照 60 天 MAD-Winsorized 个人基线的**最小有意义变化（SWC = 0.5 SD，Plews / Buchheit）**：
- **校准条件**：近 7 天至少有 `≥ 3` 晚且 60 天先前基线累计 `≥ 14` 晚有效 HRV（未满则显示 `calibrating`）。
- **分级阈值**（以 $z_{7\mathrm{d}} = (\mu_{7\mathrm{d},\ln\mathrm{HRV}} - \mu_{60\mathrm{d},\ln\mathrm{HRV}}) / s_{60\mathrm{d},\ln\mathrm{HRV}}$ 判定）：
  - `balanced`（平衡）：`-0.5 ≤ z_7d ≤ +1.0`（涵盖正向体能进步，不误报失衡）
  - `unbalanced_low`（略低）：`-1.0 ≤ z_7d < -0.5`
  - `low`（偏低）：`z_7d < -1.0`
  - `unbalanced_high`（偏高）：`z_7d > +1.0`（副交感饱和观察）

---

## 2. 心血管运动负荷 Strain（0–100% / 0–21）

**代码：** `packages/core/src/analytics/strain.ts`

以全天连续心率数据套用 **Banister (1991) 指数 TRIMP 模型** 并做对数压缩，量化当日累计心血管负荷。

### 第一步：心率储备与分性别 Banister TRIMP
相同时间戳取最高心率去重。逐点积分时具备两层防呆：
- **离腕与高频边界防呆**：与上一条心率间隔 `> 15 分钟`（`900 秒`）时，仅计入单条采样切片（运动逐秒模式按相邻 `< 60 秒` 采样间距推算，否则计 `1 分钟`），避免离腕插值或逐秒边界膨胀。
- **低频监测平滑**：间隔介于 `1–15 分钟` 时，时间上限为 `min(10, gapSec / 60)` 分钟，并取前后两点的**中点心率** `(prev + cur) / 2`，防止单一瞬间高点拉高整个区间。
- **心率储备比例**（若当日无有效静息心率，优先使用 60 天个人 RHR 基线，最后才回退默认 `RHR = 60`）：

```math
\%\mathrm{HRR} = \mathrm{clamp}\left(\frac{\mathrm{HR} - \mathrm{RHR}}{\max(40,\; \mathrm{HR}_{\max} - \mathrm{RHR})},\; 0,\; 1.05\right)
```

仅在 `%HRR > 0.25` 时累计负荷，并在 `0.25–0.50` 之间套用**平滑二次斜坡权重**（由 `0.12` 平滑升至 `1.0`），兼顾日常走动并消除阶梯跳变：

```math
t = \min\left(1,\; \frac{\%\mathrm{HRR} - 0.25}{0.25}\right), \qquad w = 0.12 + 0.88\,t^2
```

```math
\Delta\mathrm{TRIMP} = \Delta t_{\min} \times w \times \%\mathrm{HRR} \times a \cdot e^{k \cdot \%\mathrm{HRR}}
```

| 性别 | `a` | `k` |
| --- | --- | --- |
| 男性 | `0.64` | `1.92` |
| 女性 | `0.86` | `1.67` |
| 其他／未指定 | `0.75` | `1.80` |

### 第二步：对数压缩（`0–100%` 与 `0–21` 指数）
越接近极限越难推高，符合人体体能负荷的边际递增特性：

```math
\mathrm{Strain\%} = \min\left(100,\; \frac{\ln(1 + \mathrm{TRIMP} / 14)}{\ln(1 + 240 / 14)} \times 100\right), \qquad \mathrm{StrainIndex} = \mathrm{round}_1\left(\frac{\mathrm{Strain\%}}{100} \times 21\right)
```

| 日常场景参考 | Raw TRIMP | Strain % | Strain 指数（`0–21`） |
| --- | --- | --- | --- |
| 久坐办公日 | `5–10` | `10–19%` | `2.2–4.0` |
| 健走 40 分钟／轻度训练 | `25–45` | `35–49%` | `7.4–10.3` |
| Zone 2–3 慢跑 45–60 分钟 | `60–120` | `57–78%` | `12.0–16.3` |
| 高强度耐力赛／长距离骑行 | `180–240+` | `91–100%` | `19.1–21.0` |

### 五大心率区间（分钟）— Karvonen `%HRR`
按 **Karvonen 心率储备（`%HRR`）**（Swain & Leutholtz 1997；ACSM）分区累计，与 TRIMP、VO₂ max、Flex-HR 统一采用相同储备心率基准，避免静息心率较低者在日常步行时被误计入有氧区间：
- **Zone 1（热身／轻松）**：`50–60% HRR`
- **Zone 2（有氧／燃脂）**：`60–70% HRR`
- **Zone 3（节奏／有氧强化）**：`70–80% HRR`
- **Zone 4（乳酸阈值）**：`80–90% HRR`
- **Zone 5（无氧／VO₂ max）**：`≥ 90% HRR`

---

## 3. 睡眠分数与动态睡眠需求

**代码：** `packages/core/src/analytics/sleep.ts`

### 动态睡眠需求（Process S 稳态调节）
从你在设置页自定义的每日目标睡眠（`baseSleepNeedMin`，默认 `450 分钟 = 7h 30m`）出发，根据前一日睡眠债（上限 `+90m`）与前一日负荷（上限 `+45m`）动态加成：

```math
\mathrm{SleepNeed} = \mathrm{BaseNeed} + \mathrm{clamp}\left(\mathrm{round}(0.4 \times \mathrm{PriorDeficit}),\; 0,\; 90\right) + \mathrm{StrainAdd}
```

```math
\mathrm{StrainAdd} = \begin{cases} 0, & \mathrm{PriorStrain\%} \le 40 \\ \min\left(45,\; \mathrm{round}\left(\dfrac{\mathrm{PriorStrain\%} - 40}{60} \times 45\right)\right), & \mathrm{PriorStrain\%} > 40 \end{cases}
```

### 夜间睡眠与白天午睡规则
- **仅有午睡的日子**（无 ≥ 3 小时主睡眠）维持 `score: null`，避免短暂小睡导致恢复度误判红灯；午睡按 `35%` 折抵睡眠债，并在睡眠卡片切换为专属「仅有日间小睡」视图。
- 有主睡眠时，白天午睡按 **`35%` 有效权重**计入有效总睡眠：

```math
\mathrm{EffectiveDuration} = \mathrm{OvernightMin} + \mathrm{round}(0.35 \times \mathrm{NapMin})
```

- **当地入睡／起床区间与午睡列表**：`calculateSleepAnalysis` 会同步输出 `bedtimeTs`、`wakeTimeTs`、`tzOffsetMin`、`primaryDurationMin`、`napMin`、`napCreditMin` 与按时间排序的 `naps[]`（`SleepNapSummary`）。卡片上的入睡／起床时间（`HH:MM → HH:MM`）与各段午睡起止均严格按录制当晚的 `tzOffsetMin` 显示当地时钟时间，跨时区旅行不会跑偏，同时保持夜间四阶段比例仅由主睡眠计算。

### 睡眠分数公式（三项加权＋时长上限锚定）
令达成率 `r = min(1, EffectiveDuration / max(180, SleepNeed))`：

1. **时长达成率（70%）**：超线性曲线，避免睡不满时分数虚高：

```math
S_{\mathrm{dur}} = r^{1.85} \times 100
```

2. **修复性深睡＋REM 结构（20%）**：深睡（`20%`）与 REM（`23%`）对照**实际已分期睡眠时长**（`StagedMin = Deep + Light + REM`，Ohayon et al. 2004 成人 PSG 常模），消除前日睡眠债在时长与结构两端重复扣分的问题（手环未记录分期时回退 `S_dur`）：

```math
S_{\mathrm{deep}} = \min\left(100,\; \frac{\mathrm{DeepMin}}{0.20 \times \mathrm{StagedMin}} \times 100\right), \qquad S_{\mathrm{REM}} = \min\left(100,\; \frac{\mathrm{REMMin}}{0.23 \times \mathrm{StagedMin}} \times 100\right)
```

```math
S_{\mathrm{stage}} = \begin{cases} 0.5\,S_{\mathrm{deep}} + 0.5\,S_{\mathrm{REM}}, & \mathrm{StagedMin} > 0 \\ S_{\mathrm{dur}}, & \text{no stage breakdown} \end{cases}
```

3. **连续性与睡眠效率（10%）— Ohayon et al. (2017) NSF 共识**：效率按 `75% → 0`、`85% → 50`（NSF 良好阈值）、`95%+ → 100` 计分，并对超过 `20 分钟` 的夜醒总长（`WASO`，上限扣 20）、超过 `30 分钟` 的入睡耗时（`SOL`，每分扣 0.5，上限扣 15）及超过 `1 次` 的夜醒次数（每次扣 5，上限扣 15）适度扣分；合并分段夜眠时也会将中间清醒空档纳入计算：

```math
S_{\mathrm{cont}} = \max\left(0,\; \mathrm{clamp}\left(\frac{\mathrm{Efficiency} - 75}{20} \times 100,\; 0,\; 100\right) - P_{\mathrm{WASO}} - P_{\mathrm{SOL}} - P_{\mathrm{awk}}\right)
```

4. **最终分数**（保持时长上限 `min(100, round(100r + 2))`，确保只睡 5 小时不会因高效率拿到 90 分）：

```math
\mathrm{SleepScore} = \mathrm{round}\left(\mathrm{clamp}\left(0.70\,S_{\mathrm{dur}} + 0.20\,S_{\mathrm{stage}} + 0.10\,S_{\mathrm{cont}},\; 0,\; \min(100,\; \mathrm{round}(100r + 2))\right)\right)
```

### 夜间心率最低点时机（`calculateOvernightHrDip`）
当夜间连续心率覆盖主睡眠窗口（`≥ 3 小时`）达 `50%` 以上且具 `≥ 12` 条样本（分布于 `≥ 4` 个 15 分钟区段）时，系统以 15 分钟中位数平滑滤除光学单点毛刺，找出真正夜间心率最低点所在位置：
- **前半夜回落（`≤ 50%`）**：副交感神经快速主导，代表恢复节奏良好。
- **中段回落（`51–75%`）**：一般正常的夜间心率稳定曲线。
- **延后回落（`> 75%`）**：心率整夜偏晚才降到谷底，常见于夜宵、晚间剧烈运动、饮酒或身体负荷偏高。

---

## 4. 训练负荷平衡（ACWR）与每日建议负荷区间

**代码：** `packages/core/src/analytics/trainingLoad.ts`

### 急慢性训练负荷比（ACWR）— 零偏差 Williams (2017) EWMA
采用 **零偏差指数加权移动平均（Bias-Corrected EWMA）** 并在 `Today`、`Trends`、`Activity` 统一回溯 **56 天**（第 56 天残余权重 `< 2%`），彻底消除等权 7 天滚动平均因 7 天前高强度训练掉出窗口造成的「断崖倒挂（Eclipse Effect）」：
- **衰减常数**：急性负荷 $\lambda_a = 2 / (7 + 1) = 0.25$、慢性体能基线 $\lambda_c = 2 / (28 + 1) \approx 0.06897$。
- **零偏差归一化**：累计 $S_t = \lambda x_t + (1 - \lambda) S_{t-1}$ 与 $W_t = \lambda + (1 - \lambda) W_{t-1}$，取 $\mathrm{EWMA}_t = S_t / W_t$，消除短期历史被 Day 1 单日运动量锚定拉偏的问题，并随天数增加收敛为标准 Williams (2017) EWMA。
- **未佩戴空档策略**：连续 `≤ 7` 天未佩戴暂停衰减（避免短途旅行／充电空档在恢复佩戴后误报过度训练）；连续超过 `7` 天未佩戴起按 `0` 负荷正常衰减以反映真实退训。
- **当日未满保护**：若今天尚未到晚上 `20:00` 且心率跨度 `< 16 小时`，比较「截至昨日 EWMA」与「含今日半天 EWMA」并取较高急性负荷，避免早上刚起床就被拉低 25%。
- **校准阈值（锁定近 28 天）**：需在近 28 天内累计满 **`14` 个佩戴日**且近 7 天至少 **`4` 个佩戴日**才脱离校准状态（满 8 天起显示早期倍数）。
- **计算公式**（分母下限 `8` 避免极低活动量时比例剧烈震荡）：

```math
\mathrm{ACWR} = \frac{\mathrm{acuteTrimp7d}}{\max(8,\; \mathrm{chronicTrimp28d})}
```

| 状态 | 条件 | 含义 |
| --- | --- | --- |
| `calibrating` | `28天佩戴日 < 14` **或** `7天佩戴日 < 4` | 累计稳定佩戴基础数据中 |
| `overreaching` | `ACWR > 1.35` **且** `acuteTrimp7d ≥ 20` | 短期负荷骤增，注意过度训练与疲劳累积 |
| `undertraining` | `ACWR < 0.80` **或** `acuteTrimp7d < 12` | 负荷低于长期水平 |
| `productive` | `1.00 ≤ ACWR ≤ 1.35`（且 `acuteTrimp7d ≥ 12`） | 最佳渐进式进步区间 |
| `maintaining` | `0.80 ≤ ACWR < 1.00`（且 `acuteTrimp7d ≥ 12`） | 稳定维持既有体能 |

- **每周有氧分钟数**：最近 7 天 `Zone 2 + Zone 3 + Zone 4 + Zone 5` 分钟数总和，对标 WHO 建议目标 **`150 分钟／周`**。

### 每日目标负荷建议（Target Strain）
根据当日恢复度分区与 ACWR 护栏动态生成：

| 恢复度状态 | 基础目标区间（`Strain%`） | 对应指数（`0–21`） |
| --- | --- | --- |
| 绿灯高档（`≥ 85`） | `55–75%` | `11.6–15.8` |
| 绿灯（`67–84`） | `50–70%` | `10.5–14.7` |
| 黄灯（`34–66`） | `30–50%` | `6.3–10.5` |
| 红灯（`1–33`） | `0–25%` | `0.0–5.3` |
| 校准中／等待睡眠 | `35–55%` | `7.4–11.6` |

- **身体异常雷达强制减量护栏**：当[身体异常雷达（Health Monitor）](#8-身体异常雷达health-monitor)判定 `recommendRest: true`（`status === 'alert'`）且非 `pending` 状态时，今日建议负荷区间将强制覆盖为 **`0–25%`（`0.0–5.3`）**，标记 `loadAdjustment: 'capped'` 并显示 `health_alert_rest` 优先休息建议。
- **过度负荷降速护栏**：若 `overreaching` 且非红灯，建议区间上下限同步下调 `-10%`（`capped`）。
- **负荷偏低提醒**：若 `undertraining` 且为绿灯，标记 `boost` 鼓励安排有氧运动。

---

## 5. 心肺适能（推估 VO₂ max 与体能年龄）

**代码：** `packages/core/src/analytics/fitness.ts`

MiBand Pulse **完全依据近 60 天真实户外有氧运动**推估 VO₂ max（`mL/kg/min`），**不靠静息心率硬猜**（避免天生静息心率低的人拿到虚高分数，或停止运动后分数反而暴升）。

### 前置条件与「忘记停表」防呆
1. 需具备有效 60 天静息心率基线（`30 ≤ RHR < HRmax − 20`）。
2. **五区心率覆盖率防呆**：当手环上报心率区间时长（`sum(zonesSec) > 0`）时，要求该次运动在有效运动心率区间（热身至极限区）的占比达到对应阈值——**户外跑步须 `≥ 65%`**、**户外健走须 `≥ 35%`**（健走心率较贴近中低区间）：

```math
\frac{\mathrm{warmup} + \mathrm{fatBurn} + \mathrm{aerobic} + \mathrm{anaerobic} + \mathrm{extreme}}{\mathrm{durationSec}} \ge \theta_{\mathrm{mode}} \qquad (\theta_{\mathrm{run}} = 0.65,\; \theta_{\mathrm{walk}} = 0.35)
```

若跑完忘记按停止、坐着或散步很久导致心率掉回热身区以下，该次异常记录会自动被排除。

### 双模式纯运动校准

#### 优先模式一：平地户外跑步（`running_calibrated`）
取近 60 天内最新最多 **10 次**合格平地户外跑步，按**由旧到新时间顺序**套用钳制 EWMA 平滑（`α = 0.30`，前 2 次取平均锚定、单次变动上限 `±2.5 mL/kg/min`），进步时比等权中位数更及时跟上，遇单次闷热或疲劳跑也能稳健滤除离群值。

| 校验项目 | 条件 |
| --- | --- |
| 运动类型 | 含 `running`，排除 `trail`（越野）、`indoor`/`treadmill`（跑步机）、`mountain`、`cross_country`、`hike`、`walk` |
| 时长与距离 | `≥ 15 分钟`（`900 秒`）**且** `≥ 1.5 km`（`1500 m`） |
| 平均速度 | `90–350 m/min`（时速 `5.4–21.0 km/h`，涵盖超慢跑／轻松跑至约 `11'06"/km`） |
| 步频防呆 | 若手环上报 `avgCadence`，须 `≥ 115 spm`（排除误开跑步模式的散步） |
| 心率强度 | 心率储备 `55% ≤ %HRR ≤ 98%` |
| 心率区间覆盖 | `≥ 65%`（有上报区间时） |
| 平地地形防呆 | 当手环上报爬升／下降时，自动排除起伏过大路线：累计爬升或下降 `> 30 m/km` 且总量 `≥ 50 m`，**或** 单向净坡度 `|gain − loss| / distance > 2.0%` 且 `≥ 50 m`（会忽略 `> distanceM` 的 GPS 异常毛刺，无海拔数据的旧记录不受影响） |

**公式 — ACSM 跑步代谢耗氧公式（含慢跑区间经济性补偿）：**

传统 ACSM 跑步公式（`0.200 × v + 3.5`）的官方验证适用下限为 **`v ≥ 134 m/min`**（时速约 `8.0 km/h`，配速 `7'30"/km`）。在低于 `134 m/min` 的慢跑／超慢跑区间（`90–134 m/min`，约 `5.4–8.0 km/h`），因垂直振幅与制动耗能较高，实际每米耗氧成本会略高于线性假设（Hall et al. 2004；Loftin et al. 2010）。为避免系统性低估慢跑者、同时完全不对 `≥ 7'30"/km` 的一般与进阶跑者注水，系统在 `90–134 m/min` 之间套用连续且严格单调的线性经济性补偿（在 `134 m/min` 为 `0.200` 平滑过渡至 `90 m/min` 的 `0.220`，最高 `+10%`）：

```math
c(v) = \begin{cases} 0.200 & \text{if } v \ge 134\;\mathrm{m/min} \\ 0.200 + 0.020 \times \dfrac{134 - \max(90, v)}{134 - 90} & \text{if } 90 \le v < 134\;\mathrm{m/min} \end{cases}
```

```math
\mathrm{VO}_{2,\mathrm{pace}} = c(v) \times v_{\mathrm{m/min}} + 3.5
```

```math
\mathrm{VO}_2\max_{\mathrm{run}} = \mathrm{clamp}\left(3.5 + \frac{\mathrm{VO}_{2,\mathrm{pace}} - 3.5}{\%\mathrm{HRR}},\; 20,\; 78\right)
```

> **最大心率校准小提示：** 年龄推估公式（`208 − 0.7 × Age`）的个体标准差约 `±10–12 bpm`。若你清楚自己在全力运动时实测过的最大心率，建议在 **「设置 → 自定义最大心率」** 中填入，可让 `%HRR` 与 `VO₂ max` 更贴合个人真实状态。

#### 优先模式二：平地户外健走（`walking_calibrated`）
当近 60 天内**没有**合格户外跑步时自动启用，对最新最多 10 次合格户外健走独立套用相同的由旧到新钳制 EWMA 平滑。

| 校验项目 | 条件 |
| --- | --- |
| 运动类型 | 含 `walk`，排除 `indoor`、`treadmill`、`trail`、`mountain`、`hike` |
| 时长与距离 | `≥ 15 分钟`（`900 秒`）**且** `≥ 1.6 km`（`1600 m` ≈ 1 英里） |
| 平均速度 | `83–125 m/min`（时速 `5.0–7.5 km/h` 平地健走区间） |
| 心率强度 | 心率储备 `30% ≤ %HRR ≤ 85%`（排除无强度的轻松逛街） |
| 心率区间覆盖 | `≥ 35%`（有上报区间时） |
| 平地地形防呆 | 有上报海拔时排除坡度过大路线（`> 25 m/km` 且 `≥ 40 m`，或单向净坡度 `> 2.0%` 且 `≥ 40 m`） |
| 个人资料条件 | 成人年龄 **`≥ 18 岁`** 且已在设置填写实际体重（**`30–250 kg`**，绝不代用假体重） |

**公式 — Kline et al. (1987) Rockport 一英里健走公式：**

```math
\mathrm{VO}_2\max_{\mathrm{walk}} = \mathrm{clamp}\left(132.853 - 0.0769\,W_{\mathrm{lb}} - 0.3877\,\mathrm{Age} + 6.315\,S_{\mathrm{sex}} - 3.2649\,T_{1\mathrm{mi}} - 0.1565\,\mathrm{HR}_{\mathrm{avg}},\; 20,\; 62\right)
```

其中 `T_1mi = 1609.344 / v_(m/min)`（每英里分钟数）、`S_sex` 为男性 `1`／女性 `0`／其他 `0.5`、`W_lb = W_kg × 2.20462262`。

#### 尚未校准状态（`insufficient`）
若近 60 天完全没有合格的户外跑步或户外健走，系统返回 `vo2Max: null`、`fitnessAge: null`，卡片不显示猜测分数，改为提示用户前往户外跑步或健走 15 分钟以上，并附上同龄良好参考范围。

#### 运动记录明细单次 VO₂ max
每一条运动记录均通过共用函数 `estimateWorkoutVo2Max()` 评估，凡达标的户外跑步或户外健走都会直接在「运动记录明细」行上显示该次单笔推估的 `VO₂ max`。

### FRIEND Registry 常模、分级与体能年龄
50 百分位线性年龄性别常模（`Norm(Age) = max(15, I − m × Age)`）：

| 性别 | 截距（`I`） | 斜率（`m`） |
| --- | --- | --- |
| 男性 | `54.4` | `0.38` |
| 女性 | `45.8` | `0.34` |
| 其他 | `50.1` | `0.36` |

- **体能年龄（Fitness Age）**：

```math
\mathrm{FitnessAge} = \mathrm{round}\left(\mathrm{clamp}\left(\frac{I - \mathrm{VO}_2\max}{m},\; \min(18, \mathrm{Age}),\; \max(80, \mathrm{Age})\right)\right)
```

- **分级对照**（与界面刻度条完全一致）：
  - **顶尖水平（Superior）**：`≥ 1.20 × Norm`
  - **优异（Excellent）**：`1.08–1.20 × Norm`
  - **良好（Good）**：`0.95–1.08 × Norm`
  - **普通（Fair）**：`0.82–0.95 × Norm`
  - **待加强（Poor）**：`< 0.82 × Norm`

---

## 6. 每日热量消耗（活动消耗与基础代谢 BMR）

**代码：** `packages/core/src/analytics/energy.ts`、`packages/core/src/analytics/dashboard.ts`

### 基础代谢（BMR）— Mifflin–St Jeor (1990)
需在设置填写身高（`cm`）与体重（`kg`）：

```math
\mathrm{BMR} = \mathrm{round}\left(10\,W_{\mathrm{kg}} + 6.25\,H_{\mathrm{cm}} - 5\,\mathrm{Age} + c_{\mathrm{sex}}\right), \qquad c_{\mathrm{sex}} = \begin{cases} +5, & \text{male} \\ -161, & \text{female} \\ -78, & \text{other} \end{cases}
```

### 心率活动消耗 — Flex-HR（Spurr 1988）＋ Keytel Eq2 (2005) ＋ 步行 NEAT
只要设置体重且有心率记录，即使没开启运动模式也能估算日常活动消耗：
1. **Flex-HR 阈值**：`FlexHR = max(95, round(RHR + 0.30 × max(40, HRmax − RHR)))`（无当日静息心率时优先采 60 天个人基线，最后才回退 `60 bpm`）。`95 bpm` 下限可避免静坐压力、起身姿势变化或咖啡因心率被误算成运动消耗。
2. **睡眠区间排除与断点处理**：系统会明确排除已确认的睡眠时段，避免睡梦中、室温偏高或生病时心率上升被误计为运动热量；离腕超过 15 分钟与 `1–15 分钟` 间隔（上限 `10 分钟` 取中点心率）均与 Strain 模型完全一致。
3. **全面统一 Keytel et al. (2005) Equation 2（`kcal/min = kJ/min ÷ 4.184`）**：
   - 全程使用精度较高且对男女体重均为正系数的含 VO₂ max 公式；若尚无运动校准后的 `VO₂ max ∈ [20, 85]`，自动代入同龄同性别 **FRIEND 常模中位数**，彻底消除校准前后约 50% 的跳变断崖：
     - 男性：`-95.7735 + 0.634·HR + 0.404·VO₂max + 0.394·W_kg + 0.271·Age`
     - 女性：`-59.3954 + 0.450·HR + 0.380·VO₂max + 0.103·W_kg + 0.274·Age`
     - 其他性别取男女公式中点。
4. **过渡斜坡与净心率消耗**：在超过 `FlexHR` 的前 `12 bpm` 内采用线性渐入（`ramp = min(1, (HR − FlexHR + 1) / 12)`），再扣除该分钟的基础代谢 `BMR / 1440`：

```math
\mathrm{ActiveKcal}_{\mathrm{slice}} = \max\left(0,\; \mathrm{EE}_{\mathrm{Keytel}} - \frac{\mathrm{BMR}}{1440}\right) \times \mathrm{ramp} \times \Delta t_{\min}
```

5. **低心率非运动步行 NEAT**：针对低于 `FlexHR` 的日常步行，按 `nonExerciseSteps = max(0, dailySteps − steppingActiveMinutes × 95)` 以 `0.032 kcal/步 × (W_kg / 70)` 补计真实日常消耗；且排除骑行、游泳、力量训练等非步行运动时段，避免高心率骑车把白天步行消耗归零。

### 手环热量整合与全日总消耗
- 当用户填写了体重且全日心率覆盖 **`≥ 120 分钟`** 时，系统直接信任校准后的 `HR + NEAT` 模型（`source: 'heart_rate'`），不再被手环静态虚高值覆盖；若当日存在完全无心率样本涵盖的独立运动记录，仍会额外补计该次运动热量。
- 未填体重或当日佩戴不足 2 小时时，回退 `deviceKcal = max(小米手环当日活动热量, 当日所有运动记录热量总和)`（`source: 'device'`）。
- `估算总消耗 = BMR + 活动消耗`。

---

## 7. 步数、血氧与运动明细摘要

**代码：** `packages/core/src/miclient/parsers.ts`、`packages/core/src/analytics/dashboard.ts`

- **手环优先逐小时聚合（步数与热量）**：原始数据按本地整点分桶；同一小时内只要有实体手环记录，就会忽略手机镜像来源（`mihlth.xiaomi.fitness.*`、`*.phone`、`*.app`），避免步数双重计算；没戴手环的时段仍保留手机步数作为兜底。
- **每日步数目标**：默认 `8,000` 步，可在设置页自由调整。
- **重叠运动去重**：若小米云端同时同步多来源且时间显著重叠的重复运动记录，系统会先去重再计算热量、时长与 VO₂ max。
- **血氧 SpO₂**：今日卡片优先计算夜间主睡眠窗口内的血氧均值（若无主睡眠则回退全日均值），而恢复度低血氧扣分则严格采用主睡眠 `≥ 3` 条读数的中位数；运动明细通过单次区间查询＋二分查找自动汇总与该次运动时间前后 `±30 分钟` 重叠的血氧读数（平均、最低、最高）。

---

## 8. 身体异常雷达（Health Monitor）

**代码：** `packages/core/src/analytics/healthMonitor.ts`、`packages/core/src/analytics/travel.ts`、`packages/core/src/analytics/trainingLoad.ts`

过度疲劳、免疫系统压力或发烧感冒初期，往往会比自觉症状**提早 1–2 天**反映在夜间生理数据上。`calculateHealthMonitor` 每天以滚动 **60 天 MAD 抗离群值个人基线**（与恢复度共用 `computeStats`）同步扫描最多 **4 项夜间生理信号**，并清晰分级为 `calibrating`（校准中）、`normal`（正常）、`watch`（留意身体变化）与 `alert`（建议减量休息）。

### 校准期与抗噪声机制
- **首周防误报保护（`MIN_BASELINE_DAYS = 7`）**：按个人基线计算 Z-score 的信号（`rhr`、`hrv`）至少需累计 **7 晚有效历史记录** 才会启用，避免刚佩戴第一周因样本过少误报。
- **MAD Winsorization 抗离群值（`computeStats`）**：当 60 天基线达 `≥ 7` 晚时，会先将超出 `median ± 3 × max(0.5 × minStd, 1.4826 × MAD)` 的极端夜截尾再计算 `μ` 与 `s = max(minStd, SD_(n-1))`，确保单晚发烧或手环松脱不会拉宽未来两个月的标准差而掩盖真正的异常。
- **夜间血氧中位数**：严格要求主睡眠窗口内具备 `≥ 3` 条有效读数并取中位数，过滤单次翻身或佩戴松动造成的误判。

### 四项夜间生理信号阈值

| 信号（`key`） | 有效范围 | 个人基线（`minStd`） | `elevated`（偏离） | `alert`（警示） |
| --- | --- | --- | --- | --- |
| **静息心率（`rhr`）** | `30–130 bpm` | `≥ 7 天`（`2.5 bpm`） | `z ≥ +1.5` **且** `Δ ≥ +3.0 bpm` | `z ≥ +2.0` **且** `Δ ≥ +4.0 bpm` |
| **夜间 `ln(HRV)`（`hrv`）** | `5–300 ms` | `≥ 7 天`（`0.12`，对数空间） | `z ≤ −1.0` | `z ≤ −1.5` |
| **夜间血氧中位数（`spo2`）** | `70–100%`（`≥ 3` 条） | 可选 `≥ 7 天`（`0.8%`） | `< 95%` | `< 94%` **或**（`≤ μ − 2.5` **且** `< 95.5%`） |
| **夜间呼吸频率（`breath_rate`）** | `6–40 次/分` *（视设备提供）* | 可选 `≥ 7 天`（`1.0 次/分`） | `≥ 20` **或**（`z ≥ +1.5` **且** `Δ ≥ +1.5`） | `≥ 21` **或**（`z ≥ +2.0` **且** `Δ ≥ +2.0`） |

> 夜间 HRV 的变化百分比 `delta` 是相对于**几何基线均值** `exp(μ_lnHRV)` 计算的，确保界面上的 `+` / `−` 号永远与 `z_lnHRV` 方向一致。

### 整体状态升级规则与原因代码

令 `flagged` 代表状态为 `elevated` 或 `alert` 的信号、`alertSignals` 代表状态为 `alert` 的信号：

- **`alert`（「建议减量休息」，`recommendRest: true`）** — 符合下列**任一**条件即触发：
  1. `rhr` 与 `hrv` 同时为 `alert`（`rhrAlert && hrvAlert`）；
  2. `spo2` 为 `alert`；
  3. 至少 `2` 项信号为 `alert`（`alertSignals.length ≥ 2`）；或
  4. `z_RHR ≥ +2.5` **且** `flagged.length ≥ 2`。
- **`watch`（「留意身体变化」）** — 未达 `alert` 时，按是否处于跨时区飞行适应期判定：
  - **常规模式（`jetLagProtection = false`）**：`(rhrFlagged && hrvFlagged)` **或** `rhrAlert` **或** `breathAlert` **或** `z_lnHRV ≤ −2.0`。
  - **跨时区飞行保护（`jetLagProtection = true`）**：在检测到跨越 `≥ 3 小时` 时区后的生理适应期间自动启用（`travel.ts`），会过滤仅由 RHR／HRV 轻微波动引发的边界 `watch` 噪声，同时完整保留所有 `alert` 以及较强的 `watch` 条件（`breathAlert`、`z_RHR ≥ +2.5 ∧ Δ ≥ +6.0 bpm`、`z_lnHRV ≤ −2.5`，或 RHR／HRV 其中一项达 `alert` 且另一项达 `flagged`）。
- **`normal`（正常）**：至少有 1 项信号完成评估，且未触发 `alert` 或 `watch`。
- **`calibrating`（校准中）**：尚无任何信号可评估（例如累计未满 7 晚基线且无夜间血氧／呼吸频率）。

触发 `watch` 或 `alert` 时生成的 `reasonCodes`：
- 若 RHR 与 HRV 同时偏离则合并输出 `rhr_hrv_strain`，否则分别输出 `rhr_spike` / `hrv_drop`；并视情况附上 `low_spo2` 与 `breath_rate_elevated`。

### 跨时区飞行检测与昼夜节律适应窗口（`travel.ts`）
`calculateTravelStatus` 持续追踪每日录制的 UTC 偏移量（`tzOffsetMin`），自动识别真正的跨时区长途飞行，同时免疫 1 小时夏令时切换、1–2 小时邻近区域飞行（如上海↔东京）、单日转机停留与单日固件时区异常：
- **跨国际日期变更线最短相位差（`circularTzShiftMin`）**：在 24 小时环形时钟上取最短有符号位移 `(-720, +720]` 分钟（例如北京 `UTC+8` → 洛杉矶 `UTC-8` 正确解析为向东 `+8h` 而非 `−16h`）。需相对**已建立的出发地基线时区**（前 30 天内至少 `≥ 2` 天，容许 `≤ 60 分钟` 夏令时差）偏移 **`≥ 3 小时`**，且最新数据距目标日不超过 `2 天`。
- **分方向适应天数（`2–7 天`）**：人体生物钟向东飞行（相位提前）较向西飞行（相位延后）更难适应（Eastman & Burgess 2009）：

```math
D_{\mathrm{adapt}} = \begin{cases} \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.2} \right\rceil,\; 2,\; 7\right), & \text{向东飞行 } (\Delta h > 0) \\[10pt] \mathrm{clamp}\left(\left\lceil \dfrac{|\Delta h|}{1.5} \right\rceil,\; 2,\; 7\right), & \text{向西飞行 } (\Delta h < 0) \end{cases}
```

只要落在 `0 ≤ daysSinceArrival < D_adapt` 期间，身体异常雷达就会自动启用 `jetLagProtection` 并在界面显示剩余适应天数。

### 每日建议负荷联动与免责声明
- 一旦判定 `recommendRest === true`（即 `status === 'alert'`）且非 `pending` 状态，[每日目标负荷建议](#每日目标负荷建议target-strain)会自动将今日目标负荷锁定为 **`0–25%`（`0.0–5.3`）**，标记 `loadAdjustment: 'capped'` 与 `adviceCode: 'health_alert_rest'`。
- **非医疗免责声明**：身体异常雷达仅供日常健康趋势与训练减量参考，**并非医疗诊断工具**；若持续感到身体不适，请务必咨询专业医生。

---

## 9. 全天压力与自研心率压力模型（1–100）

**代码：** `packages/core/src/analytics/stress.ts`、`packages/core/src/analytics/dailyOverview.ts`、`packages/core/src/analytics/trends.ts`

小米原生的全天 PPG／HRV 压力算法常将多数清醒时段压缩在「放松」低档区间（约 `20–40`），难以分辨高张力工作日与放松休息日的昼夜变化。参考 **Whoop Stress Monitor** 的非运动自主神经心率原理，MiBand Pulse 默认采用自研的 **自主神经心率压力引擎（`stressSource: 'autonomic'`）**，同时在 **设置 → 个人资料与每日目标** 保留一键切回小米手环原生压力（`'device'`）的选项。`Today` 与 `Trends` 共用同一条 `resolveDailyStress` 管线，确保双页数值 100% 一致。

### 第一步：个人基线、非运动排除窗口与自适应分桶（`deriveAutonomicStressSamples`）
- **前置条件**：需具备有效个人静息心率基线 `RHR_base ∈ [30, 120] bpm`（优先采 60 天个人 RHR 基线均值，无则回退当日 RHR）、心率储备 `HRR = HRmax − RHR_base ≥ 40 bpm`，以及至少 `≥ 3` 条有效清醒心率（`30–230 bpm`）。
- **清醒平静参考锚点（`CalmRef`）**：以略高于睡眠静息心率的清醒静坐心率为基准：

```math
\mathrm{CalmRef} = \mathrm{RHR}_{\mathrm{base}} + 0.08 \times \mathrm{HRR}
```

- **严格睡眠与运动排除机制**（防止运动心率或半夜醒来被误判成白天压力）：
  1. **完整睡眠包络排除**：直接排除主睡眠与白天午睡的完整起止包络区间（`extractSleepEnvelopeIntervalsForDate`），避免凌晨短暂清醒渗漏进全天压力曲线。
  2. **已记录运动 ＋ 跨午夜 EPOC 恢复缓冲**：排除昨日与今日所有已记录运动的 `[startTime − 2 分钟, endTime + 45 分钟]`，避免运动后过量耗氧（EPOC）心率偏高造成误报。
  3. **未开运动模式的高强度活动与冷却保护**：若该小时步数 `≥ 3,000 步/小时`，或区段内 `max(HR) ≥ RHR_base + 0.50 × HRR` 且同时满足 `hourlySteps ≥ 1,000` 或 `median(HR) ≥ RHR_base + 0.50 × HRR`，则自动排除该区段；若 `max(HR) ≥ RHR_base + 0.60 × HRR`（中高强度未记录运动），会再额外排除其后 **15 分钟冷却期**。
- **按手环心率采样频率自适应分桶**：系统自动检测当日清醒心率间隔中位数 `Δt_med`：

| 检测到的清醒心率采样间隔（`Δt_med`） | 时间桶宽度（`binMin`） | 每桶最少样本数 |
| --- | --- | --- |
| `≤ 3 分钟`（1 分钟连续监测） | **`15 分钟`** | `3` |
| `3–12 分钟`（5–10 分钟周期监测） | **`30 分钟`** | `2` |
| `> 12 分钟`（30 分钟稀疏监测） | **`60 分钟`** | `2` |

### 第二步：第 25 百分位下界心率（`p25`）、步数爬升补偿与连续平滑
每个有效清醒时间桶均以 **第 25 百分位下界心率（`HR_p25`）** 取代平均值，因此短暂起身、爬一层楼梯或单点光学噪声不会制造假压力尖峰，而**持续性的交感神经紧绷**则会稳定抬升整段下界心率。

1. **连续每小时步行心率补偿**：针对超过 `250 步/小时` 的日常轻度走动扣除预期心率抬升（上限 `12 bpm`）：

```math
\mathrm{WalkLift}_{\mathrm{bpm}} = \begin{cases} 0, & \mathrm{steps/hr} \le 250 \\ \min\left(12,\; \dfrac{\mathrm{steps/hr} - 250}{1000} \times 4.5\right), & \mathrm{steps/hr} > 250 \end{cases}
```

2. **心率储备归一化压力分数（`1–100`）**：

```math
\mathrm{Score}_{\mathrm{raw}} = \mathrm{clamp}\left(20 + \frac{(\mathrm{HR}_{p25} - \mathrm{WalkLift}_{\mathrm{bpm}}) - \mathrm{CalmRef}}{\mathrm{HRR}} \times 300,\; 1,\; 100\right)
```

| 补偿后下界心率抬升幅度（`(HR_p25 − WalkLift − CalmRef) / HRR`） | 原始压力分数 | 所属区间 |
| --- | --- | --- |
| `0%`（贴合个人清醒平静基准） | `20` | 放松（`1–29`） |
| `+10% HRR`（日常专注活动） | `50` | 正常（`30–59`） |
| `+15% HRR`（持续精神／生理紧绷） | `65` | 中度（`60–79`） |
| `≥ +20% HRR`（显著交感神经亢奋） | `80–100` | 高压（`80–100`） |

3. **仅限相邻桶的三角平滑**：需至少具备 `≥ 2` 个有效区段，并仅对**相邻时间桶**（间隔 `≤ 2 × binWidth`）套用轻量 `[0.2, 0.6, 0.2]` 三点三角滤波，绝不跨越睡眠、运动或离腕缺口涂抹。

### 第三步：原生兜底、四区间分布与压力平衡分数（`resolveDailyStress`、`calculateDailyStress`）
- **无缝兜底**：若 `stressSource === 'autonomic'` 无法产出至少 `2` 个清醒区段（例如未佩戴或未开启连续心率），`resolveDailyStress` 会自动回退使用小米手环原生压力（`source: 'device'`，排除睡眠并采用自适应间隔加权，单点上限 `15 分钟`、连续断点 `30 分钟`）；自研模式则严格按固定桶宽（`nominalStepMin`）累计各区间时长。
- **四大压力区间**（采用最大余数法取整，确保四项百分比总和精确等于 `100%`）：
  - **放松（`1–29`）** · **正常（`30–59`）** · **中度（`60–79`）** · **高压（`80–100`）**
- **压力恢复平衡分数（`0–100`）**：结合时间加权平均压力与中高压力时段额外惩罚：

```math
\mathrm{HighPenalty} = \min\left(20,\; 0.5 \times \%\mathrm{High} + 0.2 \times \%\mathrm{Moderate}\right)
```

```math
\mathrm{BalanceScore} = \mathrm{clamp}\left(\mathrm{round}\left(100 - 0.85 \times \mathrm{Stress}_{\mathrm{avg}} - \mathrm{HighPenalty}\right),\; 0,\; 100\right)
```

  - **`restorative`（恢复主导，`≥ 67`）**：全天以副交感放松状态为主。
  - **`balanced`（平衡，`40–66`）**：工作张力与放松切换均衡。
  - **`strained`（偏紧绷，`< 40`）**：全天交感负荷偏高，建议晚间提早放慢节奏。

### 第四步：白天压力 → 次日夜间 HRV 关联分析（`calculateStressHrvCorrelation`）
在 **趋势页（Trends）** 中，系统自动配对相邻两日的「第 `d` 天平均压力」与「第 `d + 1` 天早晨夜间 HRV（`5–300 ms`）」，量化白天张力对次晚自主神经恢复的实质影响：
- **统计防呆阈值**：须累计 **`≥ 7` 组连续配对**、较高压与较平静组各自 **`≥ 2` 天**，且两组平均压力差 **`≥ 6` 分**，避免样本过少或全期平坦时给出无根据的结论。
- **自适应切分点**：优先以自然分界 **`45` 分** 切分（`≥ 45` vs `< 45`）；若个人分布偏单侧，自动改采个人压力中位数切分。
- **HRV 影响幅度**：

```math
\mathrm{HRVDiff\%} = \mathrm{round}\left(\frac{\overline{\mathrm{HRV}}_{\text{高压次日}} - \overline{\mathrm{HRV}}_{\text{平静次日}}}{\overline{\mathrm{HRV}}_{\text{平静次日}}} \times 100\right)
```

---

## 主要学术参考文献

1. **Tanaka H, Monahan KD, Seals DR.** *Age-predicted maximal heart rate revisited.* J Am Coll Cardiol. 2001;37(1):153–156.
2. **Banister EW.** *Modeling elite athletic performance.* Physiological Testing of the High-Performance Athlete. 1991.
3. **Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M.** *Training adaptation and heart rate variability in elite endurance athletes.* Sports Med. 2013;43(9):773–781.
4. **ACSM.** *ACSM's Guidelines for Exercise Testing and Prescription*（跑步代谢耗氧公式：`VO₂ = 0.2 × v + 3.5`）。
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
