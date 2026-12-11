# MiBand Pulse Wiki

Welcome to the official documentation wiki for **MiBand Pulse** — open-source Recovery, Strain, Sleep, Training Load, Calorie Burn, and Cardio Fitness analytics built on top of Xiaomi Mi Band / Mi Fitness data.

## Documentation Pages

| Language | Page | Description |
| --- | --- | --- |
| **English** | **[Metrics & Algorithms](Metrics-and-Algorithms)** | Complete mathematical formulas, thresholds, rolling baselines, safeguards, and peer-reviewed references for every metric in `@miband-pulse/core`. |
| **繁體中文** | **[健康指標與演算法詳解](Metrics-and-Algorithms-zh-TW)** | 每一項健康分數的完整公式、權重、60 天基準線、防呆機制與學術參考依據詳解。 |

## Core Principles

- **Transparent & Open-Source Math:** Every number shown on screen is computed deterministically in `packages/core/src/analytics/` — zero black-box proprietary scores.
- **Identical Engine Everywhere:** Self-hosted Docker/Node.js servers, iOS, Android, and the interactive Demo all run the exact same `@miband-pulse/core` engine.
- **Honest Calibration Over Fake Precision:** When required physiological inputs are missing (e.g., no overnight sleep yet, fewer than 14 days for ACWR, or no qualifying outdoor cardio for VO₂ max), MiBand Pulse shows a clear calibrating/pending state rather than fabricating misleading numbers.

> **Disclaimer:** MiBand Pulse is an open-source wellness and training analytics tool, **not a medical device**. All metrics depend on optical wrist sensor accuracy and should be interpreted alongside how you feel.
