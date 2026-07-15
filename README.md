# shawn-verify — Claude Code plugin marketplace

一個 Claude Code plugin marketplace，目前收錄 **verify**：多模型交叉驗證流程。

## 安裝（給使用者）

在 Claude Code 中執行：

```
/plugin marketplace add SpiderShawn/verify-prd
/plugin install verify@shawn-verify
```

安裝後即可使用 `/verify`，`verify-fact-checker`、`verify-logic-reviewer`、`verify-red-team`、`verify-judge` 四個 subagent 會一併裝好。

## 更新

```
/plugin marketplace update shawn-verify
/plugin install verify@shawn-verify
```

## 內容

| Plugin | 說明 |
|---|---|
| [verify](plugins/verify/README.md) | 3 個獨立批判 agent 平行審查 + 有限辯論 + 仲裁，輸出修正建議與未解分歧 |

## 開箱即用注意事項

- **Judge 模型預設 opus**，人人可跑；有 Fable 5 的人可自行在 `plugins/verify/agents/verify-judge.md` 改 `model: claude-fable-5`。
- **內部文件（Confluence/Jira）連結查證**依賴使用者自己連接的 MCP，透過 ToolSearch 動態載入、不綁定任何特定環境；未連接則優雅降級（標 unverifiable）。
- 詳見 [plugins/verify/README.md](plugins/verify/README.md)。

## 授權 / 維護

作者：Shawn Yang。歡迎 fork 後調整 severity 判準、agent 模型與 --type 聚焦規則。
