# verify — 多模型交叉驗證

用三個獨立、互不可見的批判 agent 平行審查一份內容，有限辯論後由仲裁者裁決，輸出逐處修正建議與「需人工確認」的未解分歧。專治高錯誤成本的內容：對外規格、法遵結論、策略決策、正式 PRD 定稿。

## 用法

```
/verify <URL 或檔案路徑> [聚焦指示] [--quick] [--type=prd|external|legal]
```

範例：
- `/verify https://.../PRD 確認流程完整性 --type=prd`
- `/verify ./spec.md --type=external`
- `/verify --quick`（驗本對話最近一次產出，跳過辯論輪）

## 流程

1. **自曝弱點** — 協調者先列出最不確定的 3 點
2. **平行批判** — fact-checker（事實/引用）、logic-reviewer（內部一致性）、red-team（致命弱點）同時開跑、互不可見
3. **去重分流** — 合併同根因、依 severity 分流
4. **有限辯論** — 只辯有新證據的分歧，最多 2 輪
5. **仲裁** — judge 依證據品質（不數人頭）裁決，產出修正指令與未解分歧
6. **決策套用**（選配）— 你逐條回覆採納/駁回，指令自動套回原文件

## Setup

| 項目 | 說明 |
|---|---|
| **Judge 模型** | 預設 `opus`（人人可用）。有 **Fable 5** 者可把 `agents/verify-judge.md` 的 `model` 改 `claude-fable-5`，仲裁獨立性更佳。 |
| **內部連結查證** | fact-checker 用 ToolSearch 動態載入你已連的文件系統 MCP（Atlassian 等）驗證引用連結。**沒連也能跑**，只會把內部引用標 `unverifiable`。不綁定任何特定 server ID。 |
| **成本** | 完整流程約單次生成 2–3 倍用量。日常草稿用 `--quick` 或別用。 |

## 元件

- `commands/verify.md` — 協調者（主流程）
- `agents/verify-fact-checker.md`（sonnet）
- `agents/verify-logic-reviewer.md`（sonnet）
- `agents/verify-red-team.md`（opus）
- `agents/verify-judge.md`（opus，可升級 fable-5）

## 注意

驗證的是**內容品質**，不能替代法遵/對外文件的正式審核程序。「⚠️ 無法裁決」區塊一律需人工確認才能定稿。
