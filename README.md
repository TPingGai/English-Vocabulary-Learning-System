本地端API串接練習

1. 解壓縮,使用VS Code開啟整個資料夾。
2. 開啟Terminal,執行 python server.py (Windows也可使用 py server.py)。
3. 瀏覽 http://127.0.0.1:8000/api/bundles 確認JSON。
4. 對index.html按右鍵,使用Open with Live Server。
5. 進入展示網站,查看主題單字集,日常生活應顯示為日常生活(API測試)。
6. 修改bundles.json中的title並儲存,重新整理網站,確認名稱改變。
7. F12的Network可查看bundles請求及Response。Console可查看成功或錯誤訊息。

此API只讀取JSON檔案,不使用MySQL,只有GET /api/bundles。
index.html保留原本介面,只增加讀取API的JavaScript。單字集ID須維持1,2,3。
若API連線失敗,前端保留原本假資料並在Console顯示錯誤。

