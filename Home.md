# MiBand Pulse Wiki

Welcome to the official documentation wiki for **MiBand Pulse** — open-source Recovery, Health Monitor (Body Anomaly Radar), Strain, Sleep, Autonomic Daytime Stress, Training Load, Calorie Burn, and Cardio Fitness analytics built on top of Xiaomi Mi Band / Mi Fitness data.

## Documentation Pages

| Topic | English | 繁體中文 |
| --- | --- | --- |
| **Metrics & Algorithms** | **[Metrics & Algorithms](Metrics-and-Algorithms)** | **[健康指標與演算法詳解](Metrics-and-Algorithms-zh-TW)** |
| **System Architecture & Self-Hosting** | **[Architecture & Self-Hosting](Architecture-and-Self-Hosting)** | **[系統架構與自架部署指南](Architecture-and-Self-Hosting-zh-TW)** |
| **Xiaomi Mi Fitness API & Auth Reference** | **[Mi Fitness API Reference](Xiaomi-Mi-Fitness-API-Reference)** | **[小米運動健康 API 與登入協定參考](Xiaomi-Mi-Fitness-API-Reference-zh-TW)** |
| **iOS Sideloading Guide** | [docs/ios-sideload.md (EN)](https://github.com/chiehmin/miband-pulse/blob/main/docs/ios-sideload.md#english-guide) | [docs/ios-sideload.md (繁體中文)](https://github.com/chiehmin/miband-pulse/blob/main/docs/ios-sideload.md#繁體中文指南) |

## Core Principles

- **Transparent & Open-Source Math:** Every number shown on screen is computed deterministically in `packages/core/src/analytics/` — zero black-box proprietary scores.
- **Identical Engine Everywhere:** Mobile Apps (Android / iOS), Self-Hosted Docker/Node.js servers, and the interactive Demo all run the exact same `@miband-pulse/core` engine.
- **Honest Calibration Over Fake Precision:** When required physiological inputs are missing (e.g., no overnight sleep yet, fewer than 14 days for ACWR, or no qualifying outdoor cardio for VO₂ max), MiBand Pulse shows a clear calibrating/pending state rather than fabricating misleading numbers.

> **Disclaimer:** MiBand Pulse is an open-source wellness and training analytics tool, **not a medical device**. All metrics depend on optical wrist sensor accuracy and should be interpreted alongside how you feel.
