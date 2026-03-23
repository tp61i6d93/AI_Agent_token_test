# AI Agent Token Test

單頁式 dashboard，用來記錄每次任務的 token 使用量，並比較：

- 正常流程：Louis_PM 規格 + 執行 agent
- Louis_PM-only：全部都由 Louis_PM 開發

功能：
- 新增 / 編輯 / 刪除任務紀錄
- 計算每筆與累計 token 差異
- 依每 1K token 單價計算價格差
- localStorage 持久化
- 匯出 JSON

## Deploy

這個 repo 是純靜態頁，可直接用 GitHub Pages 部署。