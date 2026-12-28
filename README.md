# 州巧機櫃專案管理看板（GitHub Pages 部署包）

## 檔案說明
- `index.html`：互動式專案管理看板主頁面（樣品 25 款 / 量產 11 項、動態統計圖表、搜尋篩選、拖曳換欄、JSON 匯入匯出）。
- `jochu_kanban_board.html`：備份單檔副本。
- `data/README_data.md`：資料更新說明。

## 1 分鐘發佈到 GitHub Pages
1. 登入 GitHub，點擊右上角 **+** → **New repository**，建立一個新的 repo（例如 `jochu-kanban`），建議先設為 **Private** 或依公司規範選擇（GitHub Pages 免費版需 Public）。
2. 在 repo 頁面點擊 **Add file** → **Upload files**，將本資料夾中的 `index.html`（及 `data/` 資料夾）拖曳上傳並按 **Commit changes**。
3. 進入該 repo 的 **Settings** → 左側選單 **Pages**。
4. 在 **Build and deployment** → **Branch** 選擇 `main` 與 `/ (root)`，點擊 **Save**。
5. 約 1 分鐘後，畫面會顯示你的專屬網址：`https://<你的帳號>.github.io/jochu-kanban/`。

## 每週一更新方式
- 將最新的郵件匯出檔（CSV）或排程表（Excel）提供給助理更新 `index.html`。
- 回到 GitHub repo，直接上傳覆蓋 `index.html` 並 Commit，網址內容就會在約 1 分鐘後自動更新！
