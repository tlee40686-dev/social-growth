---
name: social-growth
description: 通用社群經營框架 — 整合 X 回覆驅動增長 + FB 發文引擎（Hao skill）。四階段自動判斷每日任務、ER 追蹤、階段切換提醒。使用時機：用戶說「開始經營」「今天做什麼」「這週 review」「追蹤 ER」「我現在哪個階段」「啟動」時觸發。
---

# social-growth

整合雙引擎增長模型（Reply Engine + Post Engine），依用戶當前粉絲數與 ER 自動路由到對應階段。

## 先決條件

- 用戶有至少一個社群平台帳號（X / FB / Threads）
- （可選）已安裝 Hao 的 `social-post` skill → 階段三/四會自動建議啟用其進階公式
- （可選）可存取 `mcp__Claude_in_Chrome__*` → 啟用自動化發文/回覆

## 路由

| 觸發 | 階段 | 讀取 |
|---|---|---|
| 初次使用 / 說「啟動」「開始經營」| **Setup** | `references/framework.md`（章節一、二）+ 寫入 `progress.md` |
| 說「今天做什麼」「今天任務」| **Daily** | `progress.md`（當前階段）+ `references/framework.md`（章節三/七）|
| 說「這週 review」「review 一下」| **Weekly Review** | `progress.md` + `references/framework.md`（章節七每兩週）|
| 說「追蹤 ER」「ER 多少」| **ER Track** | `progress.md` + 計算公式 |
| 說「我現在哪個階段」「階段評估」| **Stage Assessment** | `progress.md` + `references/framework.md`（章節三）|

路由前告知用戶要做哪階段，給糾正機會。

## 不要做

- 不自動發文/回覆（除非用戶明確授權 + `mcp__Claude_in_Chrome__*` 可用）
- 不記錄用戶未確認的數據
- 不強迫切換階段（給建議，讓用戶決定）
- 不直接複製貼上跨平台內容（S10）
- 不生成 AI 腔內容（S2/R34 🚨 硬規則）

## 🚨 安全規則（共通，不可覆寫）

- **S1**：正文不附外部連結（放回覆區或精選留言）
- **S2**：不用 AI 腔（抽象空詞/模板開場/三段式對仗）
- **S3**：發佈前必須拿到用戶「確認」字眼
- **S10**：跨平台內容不直接複製，每平台重寫

## 階段路由邏輯

讀 `progress.md` 中的 `current_stage` 與 `followers`：

```
followers < 1000  AND (無 progress.md) → Foundation
followers 1000-5000                     → Breakthrough
followers 5000-20000                    → Scale
followers 20000+                        → Mature
```

若無 `progress.md`，直接問用戶：「你目前粉絲數多少？主要想經營哪個平台？」

## Setup 流程

1. 問用戶：粉絲數、主要平台、目標、是否已安裝 Hao skill
2. 寫入 `progress.md`（初始狀態）
3. 告知當前階段與每日任務量
4. 若用戶有 Hao skill → 告知整合方式

## Daily 流程

1. 讀 `progress.md` 得知當前階段
2. 從 `references/framework.md` 章節三讀取該階段的每日動作
3. 輸出今日任務清單（回覆量、發文量、檢查項目）
4. 任務執行後更新 `progress.md`（可選）

## Weekly Review 流程

1. 讀 `progress.md` 近一週紀錄
2. 從 `references/framework.md` 章節七取得每兩週檢查項目
3. 逐一詢問用戶執行狀況：
   - 內容配比 40-25-25-10 有沒有偏掉？
   - 最近 ER 趨勢？
   - 有無觸發爆款冷卻？
   - 敘事意圖有無重複？
4. 產出調整建議
5. 若用戶有 Hao skill → 提醒跑「review 一下」

## ER 計算公式

```
ER (%) = (讚 + 回覆 + 轉發 + 收藏 + Profile點擊 + 媒體查看 + 展開閱讀 + 引用轉發) ÷ 曝光 × 100
```

簡化版（只算主要互動）：
```
ER (%) = (讚 + 回覆 + 轉發) ÷ 曝光 × 100
```

提供三種輸入方式：
- 直接給數字：幫算
- 問「ER 多少算好」：依階段給 target
- 長期趨勢：記錄到 `progress.md` 畫趨勢

## 快速參考

| 需要 | 去 |
|---|---|
| 完整框架 | `references/framework.md` |
| 用戶進度 | `progress.md` |
| Hao skill 整合 | 階段三/四時詢問是否安裝 |
| 公式細節 | Hao `social-post/references/formulas.md`（若已安裝）|
