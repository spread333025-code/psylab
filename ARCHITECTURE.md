# 系統架構

靜態 PWA：index.html 包含 HTML、CSS、JavaScript 及 17 個課程資料。LocalStorage 保存收藏、進度、手帳；JSON 匯入匯出。manifest.webmanifest 定義安裝資訊，sw.js 快取公開靜態資產。無後端、無 API 金鑰。GitHub Pages 提供 HTTPS 靜態主機。私人資料不應加入 GitHub。
