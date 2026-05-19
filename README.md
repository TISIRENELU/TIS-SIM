# TIS Licensor 分潤模擬器

> Multi-Package Royalty Simulator for IP Suppliers
> 多包專利 × 多 Licensor × 多季度分潤模擬

## 🌐 線上使用

直接打開 → **https://tisirenelu.github.io/TIS-SIM/**

(若連結尚未生效，請至 repo 設定 → Pages → 啟用 GitHub Pages)

## 📋 功能

- **隨機產生 1~100 個專利包**：點右上角「🔄 重新生成樣本」即可
- **動態季度範圍**：依產出的包之最早起始日與最晚結束日自動計算
- **5 級分潤明細**：點任一專利包列展開 S/A/B/C/D 分級分潤
- **3 方分潤**：Licensor A / B / C + TIS + 國稅局 VAT 5%
- **離線可用**：純 HTML+JS 自包含，無外部依賴

## 🧮 計算邏輯

依 TIS 商業計畫 §6.3 Per-Patent-Per-Day 精算公式：

| 項目 | 比率 |
|---|---|
| 含稅授權營收 | 100.00% |
| VAT 5% (國稅局) | 4.76% |
| TIS 平台費 + 池分潤 | 34.52% |
| Licensor 池 (依加權分配) | 60.71% |

## 🚀 部署

GitHub Pages 啟用後即可使用線上版本；如需離線使用，下載 `index.html` 雙擊即可。

## 📦 版本歷程

- **v4.1** (2026-05-19) — 動態季度、SABCD 分級展開、meta 簡化
- **v4.0** (2026-05-19) — 初版 HTML，100 包隨機 + 5 季摘要
- **v3.x** — Excel 版本 (Per-Patent-Per-Day 多包模擬)
- **v1.x ~ v2.x** — Excel 版本 (情境比較模擬)

---

© 2026 Talent Intelligence Strategies Global Inc. (TIS)
