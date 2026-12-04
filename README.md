# 前後端整合專案

兩個可在本機操作的前後端專案：後端使用 Java 與 Spring Boot，前端使用 Vue.js。各專案皆提供操作畫面、REST API、測試及啟動說明。

---

## 專案介紹

| 題目 | 內容 | 說明與操作 |
| --- | --- | --- |
| Q1 | 計算機：四則運算、小數精度與 Undo／Redo | [GitHub 專案](https://github.com/highhao/java-calculator-demo) |
| Q2 | 電商轉盤：活動設定、會員抽獎與共享庫存 | [GitHub 專案](https://github.com/highhao/java-lottery-demo) |

Q1 的計算狀態保存在記憶體，不需要資料庫。Q2 使用 PostgreSQL 與資料庫交易處理抽獎次數、庫存及結果。

---

## 執行與測試

兩個專案皆可透過 Docker 或本機啟動，並提供 Swagger API 文件及 Postman 測試集合。請進入各專案的 README 查看操作步驟、測試情境與設計限制。

Q1、Q2 各自使用獨立 Git 倉庫；請分別下載或於 IDE 開啟對應專案。
