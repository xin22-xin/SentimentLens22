# 多語言情感分析：GitHub Skill 增強說明

## 作品資訊

- **作品**：多語言情感分析（貼上中文、英文等文字，判斷語氣為正面、中性或負面）
- **技術**：純 HTML + [transformers.js](https://huggingface.co/docs/transformers.js)，模型在瀏覽器中執行，文字不會上傳到伺服器
- **GitHub Repo**：https://github.com/xin22-xin/SentimentLens22
- **增強後的分支**：https://github.com/xin22-xin/SentimentLens22/tree/add-skills
- **Skill 資料夾**：https://github.com/xin22-xin/SentimentLens22/tree/add-skills/.claude/skills
- **線上版本（增強版）**：https://xinxinyang22-sentimentlens22.static.hf.space/ （Hugging Face Space：https://huggingface.co/spaces/xinxinyang22/SentimentLens22）

## 引用的 3 個 Skill

| # | Skill | GitHub 網址 | 新增功能 |
|---|---|---|---|
| 1 | frontend-design | https://github.com/anthropics/skills/tree/main/skills/frontend-design | 介面重新設計、結果比例條、字數提示 |
| 2 | theme-factory | https://github.com/anthropics/skills/tree/main/skills/theme-factory | 6 種配色主題切換 |
| 3 | charts-graphs | https://github.com/mgifford/accessibility-skills/tree/main/skills/charts-graphs | 無障礙圖表（色盲友善配色、紋路、文字摘要、數據表） |

Skill 是一份給 AI 看的操作說明（`SKILL.md`），描述某類任務的流程與原則。這 3 個 Skill 的原始檔案都放在本專案的 `.claude/skills/`，未經修改，並附原始授權檔。

---

## 1. frontend-design

**來源**：anthropics/skills（Apache-2.0）

**簡介**：引導 AI 做出有明確風格、不像套版的前端設計。要求先訂出設計方案（配色、字型、版面），檢查是否落入常見的「AI 預設樣式」，再開始實作。

**借鏡的做法**
- 先寫設計方案：4 到 6 個命名色碼、字型分工、版面構想
- 只把一個元素當記憶點，其餘保持克制
- 動態效果只用來回應使用者的操作
- 品質底線：手機版可用、鍵盤焦點可見、尊重「減少動態」設定
- 文案從使用者角度、用主動語氣（「分析情感」而不是「提交」）

**我的新增功能**
- 設計方案：霧灰底色、墨藍黑文字、港灣青主色；標題用 Noto Serif TC，介面用 Noto Sans TC
- 結果改成一條「正面｜中性｜負面」的比例條，三段順序固定，結果出現時展開
- 移除預設樣式：靛藍主色、標題 emoji、用中點串起的說明、一律圓角的卡片
- 字數計數，超過 1000 字時提示「只會分析前 1000 字」（原本會默默截掉）
- Ctrl + Enter 直接分析
- 錯誤訊息改成說明原因與處理方式

---

## 2. theme-factory

**來源**：anthropics/skills（Apache-2.0）

**簡介**：提供 10 組預設配色與字型主題，每組都有明確色碼，也可以產生自訂主題。

**借鏡的做法**
- 從 `themes/*.md` 取用各主題的核心色碼
- 依主題套用整組色彩，並確保文字對比與可讀性

**我的新增功能**
- 頁面右上角新增「配色主題」選單，共 6 個選項：預設（跟隨系統）、海洋深處（Ocean Depths）、極地冰霜（Arctic Frost）、森林樹冠（Forest Canopy）、午夜銀河（Midnight Galaxy）、沙漠玫瑰（Desert Rose）
- 選擇會記在瀏覽器中，下次開啟自動套用
- 主題色碼取自 theme-factory；卡片底色、文字色等衍生色由我另外調整。每組主題的文字對比我都用公式計算過，全部達到 4.5:1 以上

---

## 3. charts-graphs

**來源**：mgifford/accessibility-skills（AGPL-3.0）

**簡介**：專門講「圖表要怎麼做才無障礙」。核心規則是圖表一定要有文字替代說明，顏色不能是唯一的區分方式。

**借鏡的做法**
- 使用 Okabe-Ito 色盲友善配色，避免只靠紅綠區分
- 顏色之外再用紋路區分
- 提供文字摘要與可展開的 HTML 數據表（含 `caption` 與 `th scope`）
- 圖形元素對背景的對比至少 3:1

**我的新增功能**
- 比例條改用 Okabe-Ito 配色（正面 `#009E73`、中性 `#56B4E9`、負面 `#D55E00`），取代原本的紅綠
- 三類用紋路區分：正面＝純色、中性＝圓點、負面＝斜線，並加深色外框
- 結果下方加一段完整的文字摘要
- 新增「查看數據表」，可展開看精確百分比

---

## 截圖

以下為增強後的實際畫面，皆使用真實模型分析。

### 配色主題切換（theme-factory）

同一個頁面，切換不同主題的樣子：

**淺色主題「沙漠玫瑰」**

![沙漠玫瑰主題](docs/screenshots/01-desert-rose-ready.png)

**深色主題「海洋深處」**

![海洋深處主題](docs/screenshots/03-ocean-depths-ready.png)

### 無障礙圖表（charts-graphs）

**正面結果**：比例條、圖例、文字摘要，並展開「查看數據表」（沙漠玫瑰主題）

![正面結果與數據表](docs/screenshots/02-desert-rose-result.png)

**負面結果**：三個類別以紋路區分（正面純色、中性圓點、負面斜線），各類別分數接近時顯示「僅供參考」提示（海洋深處主題）

![負面結果與紋路](docs/screenshots/04-ocean-depths-negative.png)

## 驗證說明

- 6 組主題的文字對比以公式計算，全部在 4.5:1 以上。
- 截圖皆為真實模型的實際分析結果：正面範例判為整體偏正面（信心 97.4%）；負面範例「這家餐廳的餐點難吃 還有肉沒有煮熟耶」判為整體偏負面（信心 43.4%，分數接近，因此顯示「僅供參考」）。
- 已截圖的主題為「沙漠玫瑰」與「海洋深處」；其餘 3 個主題（極地冰霜、森林樹冠、午夜銀河）已計算對比度，但未截圖。

## 授權說明

- frontend-design、theme-factory：Apache License 2.0
- charts-graphs：GNU AGPL-3.0。只涵蓋 `.claude/skills/charts-graphs/` 內複製的 Skill 檔案；網頁程式是參考其做法自行實作，未複製其程式碼。
