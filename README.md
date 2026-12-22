# 旅のしおり 前端

日式風格的旅遊行程網頁。這個 repo 只有畫面，沒有任何行程資料。

- 第一次在裝置上開啟要輸入通行密語，可以勾「記住這台裝置」。
- 行程資料由 Google Apps Script 後端提供，後端核對通行密語後才回傳。
- 通行密語只存在 Apps Script 的指令碼屬性，不在這個 repo 裡。

## 檔案

- `index.html`：畫面
- `config.js`：Apps Script 網頁應用程式的網址（以 /exec 結尾），公開沒關係
- `robots.txt`：請搜尋引擎不要收錄
