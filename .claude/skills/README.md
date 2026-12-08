# 引用的 Agent Skills

本專案（多語言情感分析 Web App）引用下列 GitHub 公開 Skill，內容未經修改，授權為 Apache License 2.0（各資料夾內附 LICENSE.txt）。

來源 Repo：https://github.com/anthropics/skills （取自 commit c82f95b，2026-12-04）

| Skill | 資料夾 | 簡介 | 用在本專案 |
|---|---|---|---|
| frontend-design | [frontend-design/](frontend-design/SKILL.md) | 引導做出有明確風格、不像範本的前端設計：先訂配色／字級方案再實作，並守住響應式、鍵盤焦點、減少動態等品質底線。 | 已套用：先訂設計方案（配色、字型、版面）再重寫介面；結果比例條為唯一記憶點；加入可見鍵盤焦點、減少動態支援、字數提示與主動語氣文案 |
| webapp-testing | [webapp-testing/](webapp-testing/SKILL.md) | 用 Playwright 開啟本機網頁、等待載入、截圖、檢查 DOM 與瀏覽器日誌，驗證前端功能。 | 僅引用其「先等頁面載入完成、再截圖檢視、再操作」的檢查流程；目前未安裝 Playwright，截圖以 Edge 手動完成 |
