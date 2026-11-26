# 2026 ESG 高峰會專題論壇｜互動專題網頁

本專案為「2026 ESG 高峰會專題論壇」之單頁式互動專題網站，重點梳理 IFRS S1/S2 準則趨勢、溫室氣體盤查邊界（範疇一、二、三）解析與永續財務化實務。

## 網站特色與功能架構

- **專題總覽與趨勢剖析**：回顧 ISSB 過去三年推動 IFRS S1 與 S2 之挑戰、台灣推動現況與教育文件指引。
- **範疇排放三大維度互動比較**：
  - **營運模式**：自製（In-house）與外購/委外（Outsourcing）對範疇一與範疇三之挪移效應。
  - **衡量做法**：營運控制法 vs. 權益法之組織邊界判定。
  - **產業特性**：金融業（90%+ 投融資排放）與製造業之碳排結構對比。
- **碳排數據與試算視覺化**：整合 Chart.js 動態圖表與範疇排放模擬計算。
- **響應式排版與典雅設計**：採用 Noto Serif / Sans 字型搭配 Briefing 簡報風格，支援桌機與行動裝置瀏覽。

## 專案結構

```text
.
├── index.html       # 網站主程式（已整合 HTML5、CSS3、JavaScript、Chart.js 與 Lucide Icons）
└── README.md        # 專案說明文件
```

## 快速啟動（本機預覽）

由於本網站為純靜態（Static Web Application），無需安裝後端伺服器或建置環境：

1. 下載或複製本專案程式碼。
2. 直接使用瀏覽器（Chrome, Edge, Safari, Firefox 等）雙擊打開 `index.html` 即可瀏覽。
3. （選用）若使用 VS Code，可搭配「Live Server」擴充套件啟動本機伺服器預覽。

## 部署至 GitHub Pages 免費上線

本專案採用單一檔案結構，天然相容 GitHub Pages：

1. 在 GitHub 上建立一個新的公開儲存庫（Public Repository），例如 `esg-2026-forum`。
2. 將 `index.html` 與 `README.md` 上傳至該儲存庫根目錄（`main` 分支）：
   ```bash
   git init
   git add .
   git commit -m "feat: initial commit for ESG 2026 interactive site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. 進入 GitHub 儲存庫頁面，點選 **Settings** > **Pages**。
4. 在 **Build and deployment** > **Branch** 下拉選單選擇 `main` 分支與 `/ (root)` 資料夾，點選 **Save**。
5. 等候 1~2 分鐘，即可獲得上線公開網址（例如：`https://<your-username>.github.io/<repo-name>/`）。

## 授權與宣告

本內容依據 2026 ESG 高峰會專題論壇研討重點與公開資訊整理製作。
