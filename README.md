# 氣壓避震互動教學

汽車氣壓避震（空氣懸吊）互動展示網站。點圖中手機或下方控制列操作 RAISE／LOWER、LOW／STANDARD／HIGH、四輪獨立控制與 AUTO LEVEL，觀察手機 → 無線訊號 → ECU → 電磁閥 → 氣囊 → 車身的完整動作流程。

## 檔案
- `index.html`：網頁本體
- `bg.jpg`：背景（已移除車子與氣囊）
- `body.webp`：車身圖層
- `wheels.webp`：輪胎與車底（固定不動）
- `sp_FL.webp`、`sp_FR.webp`、`sp_RL.webp`、`sp_RR.webp`：四個氣囊

## 部署
Render 靜態網站，Publish Directory `./`，不需要 Build Command。更新檔案 commit 到 main 後會自動重新部署。

所有數值為教學模擬值，不代表任何品牌產品規格。
