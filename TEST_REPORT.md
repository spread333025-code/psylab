# 測試報告
Node.js v22 語法檢查 app.js/data.js/sw.js 通過。Chromium + Playwright 內嵌頁面測試通過：17 課、搜尋、完成標記、收藏、手帳新增編輯刪除、頁面切換保留、HTML 注入字串轉義、匯出、拒絕錯誤匯入、320/390/768/1440 首頁寬度、無 JavaScript pageerror。
限制：本環境政策封鎖 HTTP 與 file:// 瀏覽器導覽，因此測試使用 set_content 與模擬 localStorage；不代表真實持久化、PWA 離線、正式部署或實機相容性通過。語音未驗證。測試腳本可在本環境重現，路徑需依使用者設備調整。
