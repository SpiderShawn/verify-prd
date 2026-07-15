---
description: 多模型交叉驗證：3 個獨立批判 agent 平行審查 + 有限辯論 + 仲裁，輸出修正版與未解分歧
argument-hint: [URL 或檔案路徑] [聚焦指示] [--quick 跳過辯論] [--type=prd|external|legal]
---

# 多模型驗證流程（/verify）

對指定內容執行完整的多模型交叉驗證。

輸入：$ARGUMENTS

## Setup（首次使用請先看）

- **Judge 模型**：本 plugin 的 `verify-judge` 預設用 `opus`（人人可用）。若你有 **Fable 5**（不同模型家族，仲裁獨立性更佳），把 `agents/verify-judge.md` 的 `model` 改為 `claude-fable-5`。
- **內部連結查證（選配）**：驗證 Confluence／Jira 等內部文件的引用連結時，`verify-fact-checker` 會用 ToolSearch 動態載入你已連接的文件系統 MCP（如 Atlassian）。**沒連也能跑**——fact-checker 會把內部引用標為 `unverifiable` 並註明需連對應 MCP，不會報錯。
- **成本**：完整流程約單次生成的 2–3 倍用量。高錯誤成本內容（對外規格／法遵／PRD 定稿）才值得；日常草稿請用 `--quick` 或別用。

## 你（主對話）的角色：協調者（Orchestrator）

你負責調度流程與傳遞資訊，**不要自己下批判結論**——批判是 subagent 的工作，裁決是 judge 的工作。嚴格依序執行：

### Step -1 — 解析輸入

把輸入拆成兩部分，不要混在一起代入後續 prompt：
- **目標**：第一個 URL 或檔案路徑。內部文件 URL（Confluence 等）用你已連接的 MCP 抓取；檔案路徑用 Read；若為空，使用本對話中最近一次產出的主要內容。
- **聚焦指示**：目標以外的其餘文字（如「確認法遵段落」「重點看流程完整性」），原封不動傳給每位批判者。
- **--type**：未指定時由你判斷並在回覆中註明——`prd`（內部規格/需求文件）、`external`（對外文件/合作方規格）、`legal`（法遵/合規結論）。

### Step 0 — 建立驗證檔案＋自曝弱點

1. **把驗證對象全文原封不動存成 scratchpad 檔案**（如 `verify-target.md`，開頭註明來源 URL/路徑與抓取時間）。之後所有 agent（含 judge）一律只傳**檔案路徑**、要求它們先 Read，不在 prompt 內貼全文——確保三方輸入完全一致、零轉述失真，且 judge 能讀到全文產出修正版。
2. 以內容產出者視角重讀一次，列出「最不確定的 3 個點」。

### 統一 severity 判準（傳給所有批判者與 judge，取代各自判準）

- **critical**：不修正就不能定稿，或會造成錯誤的對外承諾／錯誤決策
- **warning**：應修正，但不阻擋定稿
- **info**：建議補強，無實質風險

### Step 1 — 平行獨立批判（關鍵：同時發起、互不可見）

**在同一個訊息中平行發起三個 Task**（不可依序執行，避免前一個的結果污染你傳給下一個的 prompt）：`verify-fact-checker`、`verify-logic-reviewer`、`verify-red-team`。

每個 prompt 必須包含：
- 驗證檔案路徑（要求先 Read 全文）
- 聚焦指示與 --type
- 自曝弱點清單，並**明示**：「此清單僅為最低覆蓋要求，你的主要價值在找出清單以外的問題，不要被它錨定」
- 統一 severity 判準
- 要求每條 finding 帶編號：fact-checker 用 FC-n、logic-reviewer 用 LG-n、red-team 用 RT-n

傳給每個批判者的 prompt 中**不得包含**其他批判者的存在或意見。

**--type 對批判者的聚焦調整**：
- `prd`：red-team 聚焦產品行為、流程斷點、資料一致性、用戶心智模型；監理/法遵類攻擊降為 info（除非文件自己宣稱合規）
- `external`：fact-checker 全量查證所有對外 claim（數字、費率、API 規格）；red-team 聚焦合作方視角與承諾風險
- `legal`：fact-checker 必須查到法規原文；red-team 聚焦監理裁罰情境與解釋歧義

### Step 2 — 去重與分流

收齊三份 JSON 後：
1. **跨 agent 去重**：由你（協調者）將同根因的 findings 合併為單一項目，保留全部來源編號（如「FC-3＋LG-1：畫面總覽第7項無對應章節」）。合併時 severity 取最高。
2. 分流：
   - 三方皆無 critical/warning → 跳到 Step 4，僅彙整 info 建議
   - 有 critical 或 warning → 進入 Step 3
   - 若帶 `--quick` → 跳過 Step 3，直接送 Step 4

### Step 3 — 有限辯論（最多 2 輪，只辯真正有分歧的點）

以內容作者的立場逐條處理 critical/warning，先分三類：
- **作者完全承認** → 標 `accepted-by-author`，直送仲裁，**不** resume 批判者（省呼叫）
- **純 severity 等級之爭**（事實無分歧、只吵 critical vs warning）→ **不辯論**，標 `severity-dispute` 留給 judge 直接裁
- **作者有新證據** → 才送回原批判者（用 SendMessage resume 原 agent，傳入原批判＋作者回應），請它裁定 `resolved | maintained | escalated`

規則：回應必須是「提出新證據」或「承認並修正」，不接受純解釋。maintained/escalated 最多再辯 1 輪，之後強制送仲裁。**絕不超過 2 輪**——超過只是燒 token，不會更接近真相。

### Step 4 — 仲裁

發起 `verify-judge` Task，傳入：**驗證檔案路徑（要求 Read 全文）**、三份批判 JSON（含你的去重對照表）、辯論紀錄（若有）、聚焦指示與 --type。
**去重對照表若很長（大型文件常見），一併落成 scratchpad 檔案傳路徑給 judge，不要全塞進單一 prompt**——避免超長 prompt 造成 judge 誤判輸入截斷。
若 judge 模型呼叫失敗（credits 不足或模型不可用），告知使用者並改用 opus 重跑 judge，在報告開頭註明代理模型。

### Step 5 — 交付

1. 向使用者呈現 judge 的完整報告，**每條 finding 保留編號**（供 Step 6 逐條回覆）。
2. 明確提醒：⚠️「無法裁決」區塊必須人工確認；這套流程驗證的是「內容品質」，不能替代法遵/對外文件的正式審核程序。
3. 把完整報告存成 scratchpad `verify-report.md`。若目標是線上文件（Confluence 等），詢問使用者是否將報告摘要以留言/comment 貼回原頁留存。

### Step 6 — 決策收集與套用（選配，等使用者回覆才執行）

使用者逐條回覆編號決策（採納/駁回/補充決定）後：
1. 依決策套用修正到**原文件**（線上文件用對應 MCP 更新、本地檔用 Edit）
2. 已定案的決策寫入文件的「已確認決策」段；仍未決的留在「待確認」段
3. 更新文件 Change Log，並回報修改摘要
使用者未回覆前**不得**修改原文件。
