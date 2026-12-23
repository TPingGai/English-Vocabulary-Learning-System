# English Vocabulary Learning System

英文圖像式單字學習系統

本專案為英文單字學習網站的前端部分，透過 REST API 與後端交換資料，提供圖像式單字學習、測驗及間隔複習功能。

## 系統功能

- 用戶登入、註冊及登出
- 學習總覽及主題單字集
- 單字圖片、翻牌及英文發音
- 左滑不熟悉、右滑熟悉及學習進度紀錄
- 單字測驗及測驗歷史
- 間隔複習及複習排程
- 單字收藏及取消收藏
- 個人資料及英文程度設定

## 使用技術

| 項目 | 技術 |
| --- | --- |
| 前端 | HTML、CSS、JavaScript |
| 資料交換 | REST API、Fetch API、JSON |
| 登入驗證 | JWT |
| 資料庫 | SQL Server，由後端管理 |
| 前端部署 | Netlify 或 GitHub Pages |

## 專案結構

```text
English-Vocabulary-Learning-System/
├── index.html
└── README.md
```

HTML、CSS、JavaScript 及 API 串接程式皆整合於 `index.html`。

## 本地端執行方式

1. 下載或使用 Git Clone 取得專案。
2. 使用 VS Code 開啟專案資料夾。
3. 安裝 Live Server 擴充套件。
4. 對 `index.html` 點擊滑鼠右鍵，選擇 Open with Live Server。
5. 開啟瀏覽器顯示的本地端網址，使用後端提供的帳號登入，或註冊帳號。

前端不需要另外安裝 Python、Node.js 或 SQL Server。後端 API 與資料庫須保持運作。

## API 設定

目前前端使用以下正式 API 基礎網址：

```text
https://desktop-p1ak8pv.tail5ea3a4.ts.net/api
```

API 文件：[HackMD](https://hackmd.io/@wphaistse/rkXUr-aeQg)

API 測試：[Swagger](https://desktop-p1ak8pv.tail5ea3a4.ts.net/swagger)

若後端更換伺服器，請修改 `index.html` 內的 `API_BASE`。若新舊 API 規格一致，不需修改其他串接程式。

```javascript
const API_BASE='https://desktop-p1ak8pv.tail5ea3a4.ts.net/api';
```

## 注意事項

- 網站須能連線至後端 API，並符合 Tailscale 存取權限及 CORS 設定。
- 舊版 `server.py` 與 `bundles.json` 僅供先前的 API 練習使用，正式前端不需要這兩個檔案。
- 登入或讀取資料失敗時，可使用瀏覽器 F12 的 Console 及 Network 檢查錯誤。
- 更新前端程式後，須重新部署網站，或透過已設定的 Git 自動部署流程更新。
- 不要將帳號密碼、JWT Token 或資料庫連線憑證提交至 GitHub。
