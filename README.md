# Fallow × AI Coding 品質閘門｜15 分鐘 Slidev 簡報

從「能跑」到「能維護」——AI 產碼後的確定性品質閘門。
內容以 [docs.fallow.tools](https://docs.fallow.tools/) 官方文件為主，搭配網路資料整理，並參考 `fallow_ai_coding_quality_tw.pptx`。

## 檔案

| 檔案 | 說明 |
|------|------|
| `slides.md` | Slidev 簡報主檔（seriph 主題，16 張，含 presenter notes） |
| `逐字稿.md` | 每張投影片的完整逐字稿 + 時間表 + Q&A 準備 |
| `package.json` | Slidev 專案設定與指令 |

## 執行方式

需要 Node.js 18+。

```bash
# 安裝相依套件
npm install

# 本機預覽（自動開瀏覽器，預設 http://localhost:3030）
npm run dev
```

簡報操作：
- 方向鍵 / 空白鍵：換頁
- 按 `p`：開啟 **presenter mode**（左側看投影片、右側看逐字稿筆記）
- 按 `o`：總覽所有投影片
- 按 `d`：切換深／淺色

## 匯出

```bash
# 匯出成 PDF（需要 playwright-chromium，首次會提示安裝）
npm run export-pdf      # 產生 dist/fallow-ai-coding-quality.pdf

# 匯出成靜態網站（可部署到任何靜態主機）
npm run build           # 產生 dist/
```

> 提示：`npm run export` 第一次執行若提示缺少 `playwright-chromium`，
> 依指示執行 `npm i -D playwright-chromium` 後再跑即可。

## 簡報結構（約 15 分鐘）

1. 封面
2. 為什麼現在需要 Fallow（AI agent 產碼速度 > 審查速度）
3. 核心痛點：能跑 ≠ 能維護（四種壞味道）
4. Fallow 是什麼（codebase intelligence）
5. 原理：不是「問 AI」，而是建結構圖
6. **深入**：AST → Module Graph（加深原理）
7. 心智模型：靜態 vs runtime
8. 它實際檢查什麼（dead-code / dupes / health / architecture）
9. **深入**：Health Score 怎麼算（11 項 penalty 模型）
10. **深入**：Fallow vs Linter / Formatter / TypeScript
11. 報告怎麼講（風險 → 行動）
12. 交給 AI：重構 Prompt + Guardrails
13. 導入團隊工作流（Local → VS Code → CI → Agent）
14. 限制與注意事項
15. 總結
16. 資料來源與延伸閱讀

> 依使用者選擇，15 分鐘版本以「**加深原理與比較**」方式擴充（投影片 6、9、10）。
