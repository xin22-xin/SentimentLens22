# 引用的 Agent Skills

本專案（多語言情感分析 Web App）引用下列 3 個 GitHub 公開 Skill。Skill 檔案未經修改，各資料夾內附原始授權檔。

| # | Skill | GitHub 網址 | 授權 |
|---|---|---|---|
| 1 | frontend-design | https://github.com/anthropics/skills/tree/main/skills/frontend-design | Apache-2.0 |
| 2 | theme-factory | https://github.com/anthropics/skills/tree/main/skills/theme-factory | Apache-2.0 |
| 3 | charts-graphs | https://github.com/mgifford/accessibility-skills/tree/main/skills/charts-graphs | AGPL-3.0 |

取自 anthropics/skills（commit c82f95b）與 mgifford/accessibility-skills（commit 3f7adea）。

## Skill 簡介、借鏡做法與新增功能

### 1. frontend-design（[資料夾](frontend-design/SKILL.md)）
- **簡介**：引導做出有明確風格、不像範本的前端設計，先訂設計方案再實作，並守住品質底線。
- **借鏡做法**：先規劃配色／字型／版面，避開「AI 預設樣式」；只把一個元素當記憶點；動態效果只用在回應使用者操作；文案用主動語氣；鍵盤焦點可見、尊重減少動態設定。
- **新增功能**：重新設計整個介面（霧灰＋港灣青配色、Noto Serif／Sans 雙字型）；結果以「正面｜中性｜負面」比例條呈現；字數計數與超過 1000 字提示；Ctrl+Enter 送出；說明文字改為使用者導向的主動語氣。

### 2. theme-factory（[資料夾](theme-factory/SKILL.md)）
- **簡介**：提供 10 組預設配色與字型主題（每組有明確色碼），也能產生自訂主題。
- **借鏡做法**：從 `themes/*.md` 取用主題的核心色碼，依主題套用整組色彩並確保文字對比與可讀性。
- **新增功能**：頁面右上角「配色主題」選單，共 6 個選項：預設（跟隨系統）、海洋深處（Ocean Depths）、極地冰霜（Arctic Frost）、森林樹冠（Forest Canopy）、午夜銀河（Midnight Galaxy）、沙漠玫瑰（Desert Rose）。選擇會記在瀏覽器中，下次開啟自動套用。每組主題都以計算驗證文字對比至少 4.5:1。

### 3. charts-graphs（[資料夾](charts-graphs/SKILL.md)）
- **簡介**：專門講「圖表如何無障礙」：必須有文字替代說明、不能只靠顏色、使用色盲友善配色。
- **借鏡做法**：Okabe-Ito 色盲友善配色；顏色之外再用紋路區分；圖表附文字摘要與可展開的 HTML 數據表（含 caption 與 `th scope`）；非文字元素對比至少 3:1。
- **新增功能**：比例條改用色盲友善配色（取代原本的紅綠）；三個類別以紋路區分（正面＝純色、中性＝圓點、負面＝斜線）並加深色外框；結果下方加上完整文字摘要；新增「查看數據表」可展開精確百分比。

## 授權說明
- frontend-design、theme-factory：Apache License 2.0（`LICENSE.txt`）。
- charts-graphs：GNU AGPL-3.0（`charts-graphs/LICENSE`）。此授權只涵蓋該資料夾內複製的 Skill 檔案；本專案的網頁程式只是參考其做法重新實作，未複製其程式碼。
