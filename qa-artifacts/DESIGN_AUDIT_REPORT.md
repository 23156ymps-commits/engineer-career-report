# HTML PPT 美感評測與品質檢查報告（READ-ONLY AUDIT）

- **受測專案**：`c:\Users\user\Desktop\engineer-career-report`
- **簡報主檔**：[index.html](file:///c:/Users/user/Desktop/engineer-career-report/index.html)（單檔零相依 HTML/CSS/JS，共 1,986 行）
- **簡報總頁數**：**13 頁**（`P01`～`P13`）
- **整體設計風格**：瑞士編輯主義 × 建築／工程製圖風格（Swiss Editorial & Technical Drafting）
- **評測模式**：**嚴格唯讀模式（READ-ONLY MODE）** — 零修改、零覆蓋任何原始檔案與素材
- **縮圖總覽頁**：[thumbnails-overview.html](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/thumbnails-overview.html)

---

## 一、第一階段：已安裝設計 Skills 與評測標準

因應本機無 `git` 環境且 PowerShell 限制 `.ps1` 執行原則，經您授權後改由 PowerShell `Invoke-WebRequest` 自三個官方 GitHub 倉庫下載原始檔，獨立安裝至 `.agents/skills/`（未覆蓋任何簡報檔案）：

| Skill 名稱 | 官方來源 | 專案安裝位置 | 狀態 | 核心評審準則擷取 |
| :--- | :--- | :--- | :---: | :--- |
| **Frontend Slides** | `zarazhangrui/frontend-slides` | `.agents/skills/frontend-slides/` | ✅ 已安裝驗證 | 1920×1080 等比鎖定舞台、無溢出/無遮擋、Webfont 識別度、低密度講者型節奏與反 AI 模板感 |
| **Impeccable** | `pbakaus/impeccable` | `.agents/skills/impeccable/` | ✅ 已安裝驗證 | 設計專屬性、字重與級距階層、焦點環與鍵盤無障礙、避免同質卡片／系統字型直出／硬陰影混用 |
| **UI UX Pro Max** | `nextlevelbuilder/ui-ux-pro-max-skill` | `.agents/skills/ui-ux-pro-max/` | ✅ 已安裝驗證 | WCAG 對比與焦點規範、互動提示與觸控目標（≥44px）、動態語意、圖表視覺化而非純文字堆砌 |

---

## 二、第二階段：原始簡報盤點與架構分析

1. **主檔與素材盤點**：
   - `index.html`：包含完整 `<style>`（行 7–1230）、13 個 `<section class="slide">`（行 1244–1724）及原生 JS 控制器（行 1728–1984）。
   - `images/env-office.jpg`（研發辦公室實景，HTTP 200 正常載入）。
   - `images/env-field.jpg`（無塵室／現場實景，HTTP 200 正常載入）。
   - `images/interview.jpg`（`P11` 引用但**實際檔案不存在**，載入觸發 HTTP 404，顯示虛線佔位框）。
   - `script.md` 與 `sources.md` 為配套講稿與出處文件；經比對，`script.md` 所列熱鍵 `M`（目錄）與 `T/S/R`（計時器）並未實作於 `index.html`。
2. **視覺 Token 與排版規格**：
   - **色彩系統**：紙底 `#F7F7F5`、淺灰底 `#EFEFEA`、主墨黑 `#111827`、副文字 `#4B5563`、淡註記 `#6B7280`、細線 `#CBD5E1`、工程鈷藍 `#1D4ED8` / `#2563EB`、警戒紅 `#DC2626`（僅用於 `P09`–`P10`）。
   - **字體設定**：`--font-sans: "Microsoft JhengHei UI", "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", "Segoe UI", system-ui, sans-serif`，搭配 `font-variant-numeric: tabular-nums`。無任何外部 Google Fonts 或自託管字型。
   - **縮放與舞台**：固定 `1920×1080` `.stage`，透過 `Math.min(innerWidth/1920, innerHeight/1080)` 計算 `--scale` 置中縮放。
   - **動畫與換頁**：雙層 `leaving` + `active` 無閃白疊頁（`180ms` ±14px 水平位移動畫 + 頂部 3px 游標進度尺），另支援 `prefers-reduced-motion: reduce` 與 `@media print`（列印自動展開 P10 預防做法）。

---

## 三、第三階段：瀏覽器實測結果

- **測試工具與環境**：以唯讀本機伺服器提供 `http://127.0.0.1:8765/index.html`，透過內建瀏覽器實測 `1440×810`（16:9 桌面）、`1024×768`（4:3 平板）與 `390×844`（手機直式），共產出 **21 張實機截圖**。
- **Console / 網路錯誤監測**：
  - JS Console Errors / PageErrors：**0 筆**。
  - Network 失敗請求：**1 筆** — `GET /images/interview.jpg` 回傳 **`404 File not found`**（影響 `P11`）。
- **翻頁與導覽功能**：
  - `ArrowRight` / `ArrowLeft` / `Space` / `Home` / `End` 全部正常運作。
  - 左右隱形 8% 邊緣點擊區（`.edge-zone.left` / `.edge-zone.right`）可正常切換前後頁，並於首尾頁正確切換 `.disabled`。
  - 滑鼠滾輪具備 `600ms` 冷卻保護：連續快速滾動兩次僅翻 1 頁，過冷卻後可續翻下一頁。
  - 頂部游標進度尺 `#vernier-fill` 依頁數等比延伸（`7.69%` → `100%`），於 `P09`、`P10` 正確切換為警戒紅 `.is-alert`。
- **互動元件狀態測試（1440×810）**：
  - `P02`（[interactive-p02.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p02.png)）：點擊第 2 列可觸發藍色刪除線並淡化其餘列為 `opacity: 0.42`。
  - `P03`（[interactive-p03.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p03.png)）：點擊「製程製造」節點，SVG 藍條同步擴展至 780px，底部實務 tag 與說明即時切換、無水平溢出。
  - `P04`（[interactive-p04.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p04.png)）：點擊步驟 01 與 05 皆能藍底反白、點亮對應箭頭並更新左下說明；實測 `#p4-detail-text`（`x: 75..942.33`）與 `.p4-stat`（`x: 975.33..1365`）尚有約 `33px` 安全間距，未發生重疊。
  - `P05`（[interactive-p05.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p05.png)）：點擊「普通高中路線」，頂部藍條展開、右欄淡化至 `0.5`、底部升學細節正常更新、無溢出。
  - `P10`（[interactive-p10.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p10.png)）：點擊第 1、3 格可切換淺灰底紅邊白話預防卡片，格內無裁切溢出，但**原症狀/數據文會被 `display: none` 隱藏**。
- **多螢幕 RWD 與幾何檢查**：
  - `1440×810`（`--scale: 0.75`）：滿版 16:9 呈現，全 13 頁零捲軸、零文字折行裁切、零區塊重疊。
  - `1024×768`（`--scale: 0.5333`，[rwd-1024x768.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/rwd-1024x768.png)）：上下各留約 `96px` 同色紙底邊距，比例完整、清晰可讀。
  - `390×844`（`--scale: 0.2031`，[rwd-390x844-p01.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/rwd-390x844-p01.png)、[rwd-390x844-p04.png](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/rwd-390x844-p04.png)）：雖嚴格保持 16:9 不破版，但舞台僅佔螢幕高度 26%（上下共約 `624px` 空白），內文縮放後僅約 `8.5px` CSS 像素，且手機無左右滑動（swipe）手勢支援，邊緣點擊區寬度僅約 `31px`。

---

## 四、第四階段：專業美感評分（100 分制）

> **總評立場**：本份簡報在設計克制度與工程實作穩定度上有明確企圖心，成功避開了常見的暗黑霓虹 AI 卡片套路；但以專業簡報設計總監標準審視，**系統預設字體導致字重階層塌陷、半數以上投影片版型結構重複、8 頁缺乏視覺圖表或攝影支撐，加上 `P11`/`P12` 仍為未完工的 404 佔位模板**，因此不給予虛高分數。

### 1. 總分與九大評分項目明細

| 評分項目 | 滿分 | 實得 | 關鍵扣分與給分依據 |
| :--- | :---: | :---: | :--- |
| **整體視覺美感** | 20 | **14** | 紙感底色與瑞士製圖幾何建立良好第一印象，但字體扁平、中後段版型單調與 P11 破圖拉低完整度。 |
| **視覺層次** | 15 | **11** | 主標題（76/96px）、P06 編號（112px）與 P04 `+10%` 焦點明確；但內文（42–46px）與小標（50–52px）級距僅 ~1.15 倍，且互動元件無顯性提示。 |
| **字體與排版** | 15 | **9** | 數字等寬 `tabular-nums` 與邊界留白整齊；但微軟正黑體在 Windows 下 `600/700/800/900` 字重幾無差異，加上全頁大量 `white-space: nowrap` 缺乏彈性。 |
| **配色** | 10 | **9** | 紙白、炭墨、工程鈷藍與 P09–P10 警戒紅的語意切換精準克制，主文對比度極佳（僅 P02 淡化列暫降至 `0.42` opacity）。 |
| **留白** | 10 | **7** | P01、P03、P04、P07、P13 呼吸感佳；但 P02、P08、P09、P12 垂直置中後上下出現大片呆板空洞，手機版更有 74% 上下留白。 |
| **圖片與圖表** | 10 | **5** | P03 光譜、P04 閉環、P07 雙實景照與 P10 自繪 SVG 圖示表現佳；但 13 頁中有 8 頁無圖表/攝影，P06（66%）與 P08（82%）數據未圖表化，且 P11 缺圖 404。 |
| **頁面一致性** | 10 | **9** | 頁眉、頁碼、進度尺與引用角標高度統一；僅 P04 互動盒使用硬邊偏移陰影（Neobrutalist）與其他頁極簡細線語彙略異，P08 頂線則改用 4px 藍線。 |
| **動畫與轉場** | 5 | **3** | 零閃白 `leaving`/`active` 切換與 `prefers-reduced-motion` 寫法紮實，但 `14px / 180ms` 位移過於微弱、缺少節奏感與層次入場。 |
| **原創性** | 5 | **4** | 在國中職探簡報中採用瑞士編輯／工程藍圖美學與互動光譜十分少見且貼題，惟部分內頁仍顯結構套版感。 |
| **整體總分** | **100** | **71** | **水準評估：中上（架構克制、視覺規範完整，但細節工藝與中後段完成度不足）** |

---

### 2. 逐頁評分與設計分析（P01–P13）

| 頁碼 | 頁面標題 | 個別評分 | 視覺現況、優點與具體問題 | 截圖 |
| :---: | :--- | :---: | :--- | :--- |
| **P01** | 工程師（封面） | **82** | **優**：左文右圖非對稱比例穩重，幾何同心圓與對角藍線精準呼應工程製圖。<br>**缺**：`96px` 標題在正黑體下略顯鬆散，右側幾何圖細線於遠距投影時偏弱。 | [slide-01](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-01.png) |
| **P02** | 打破三個常見刻板印象 | **68** | **優**：點擊聚焦刪除線設計直覺（[互動截圖](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p02.png)）。<br>**缺**：預設狀態為純文字三列表，缺乏「可點擊」線索；上下留白過空且無圖示佐證。 | [slide-02](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-02.png) |
| **P03** | 工程師不只是寫程式 | **86** | **優（Top 1）**：光譜座標軸概念清楚，虛擬→實體語意精準，互動進度條與底部實務說明條整合完美。<br>**缺**：四個節點未標示「點擊切換」，且預設停在最左端易被誤認為靜態圖。 | [slide-03](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-03.png) |
| **P04** | 每天都在跑的設計循環 | **85** | **優（Top 2）**：五步驟循環圖與底部 `+10%` 數據形成全場最佳雙焦點版面。<br>**缺**：點擊後出現硬邊黑陰影（`.step-shadow`），與全套平面細線風格不搭；同樣缺少互動提示。 | [slide-04](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-04.png) |
| **P05** | 養成過程：普高與技高雙軌 | **71** | **優**：雙欄分工明確，頂部藍色動態指標線簡潔優雅。<br>**缺**：未點擊前左欄標題預設為藍、右欄為黑，造成視覺偏頗；開始與 P06/P08 出現同框線條結構重複。 | [slide-05](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-05.png) |
| **P06** | 成為工程師的三道門檻 | **76** | **優**：`112px` 藍色大編號構成極佳視覺錨點與掃視節奏。<br>**缺**：「66% 軟體業具大學學位」具說服力卻只用普通 42px 文字帶過；下緣點題文字與底部線條距離略緊。 | [slide-06](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-06.png) |
| **P07** | 從螢幕前到第一線現場 | **83** | **優（Top 3）**：兩張高解析實拍圖一冷一白、現場感極強，瞬間打破前 6 頁的純向量/文字疲乏。<br>**缺**：圖片外加 `1.5px` 實線黑框略顯生硬，下方僅有一行標題，缺少關鍵場域特徵註解。 | [slide-07](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-07.png) |
| **P08** | 工作環境的三個面向 | **64** | **優**：三欄切分清楚，藍色 4px 頂線穩定視線。<br>**缺（Bottom 3）**：與 P05/P06 版型過度相似、上下空蕩，且核心數據「**82% 遠距彈性**」完全沒有視覺放大或圖表化。 | [slide-08](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-08.png) |
| **P09** | 光鮮背後的潛在危險 | **67** | **優**：警戒紅 `#DC2626` 左線與頂部進度尺成功拉高情緒張力。<br>**缺**：與 P02 幾乎同構的三列細線版型，缺乏工地/無塵室危險符號或分級視覺差異。 | [slide-09](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-09.png) |
| **P10** | 四大常見職業病與預防 | **81** | **優**：2×2 網格節奏穩定，四個自繪雙色 SVG 醫學圖示辨識度極高。<br>**缺**：點擊展開預防做法後會**隱藏原本症狀與「6.19 億人 / 85 分貝」數據**，且未提示可點擊翻面。 | [slide-10](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/interactive-p10.png) |
| **P11** | 聽見第一線的真實聲音 | **42** | **缺（Bottom 1）**：`images/interview.jpg` 缺失導致 **404 破圖**並露出巨大虛線開發提示框；右側四列仍為 `＿＿` 空白填寫模板，尚未具備簡報交付品質。 | [slide-11](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-11.png) |
| **P12** | 職人訪談：職業甘苦談 | **54** | **缺（Bottom 2）**：第三度重複 P02/P09 的三列橫線版型，且內文皆屬占位範例描述，沒有真實引句或視覺亮點。 | [slide-12](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-12.png) |
| **P13** | 結語 | **75** | **優**：海報式留白收尾沉穩大器、與 P01 首尾呼應。<br>**缺**：右側大面積全空，視覺重量偏向左下，缺少如 P01 幾何圖形的呼應收束。 | [slide-13](file:///c:/Users/user/Desktop/engineer-career-report/qa-artifacts/screenshots/slide-13.png) |

---

### 3. 最優秀的三頁（Top 3）

1. **第 1 名 — P03《工程師不只是寫程式》（86 / 100）**：唯一將抽象概念（「工程師的跨領域光譜」）轉化為可互動 SVG 視覺座標的頁面，兼顧講者說明與聽眾視覺焦點。
2. **第 2 名 — P04《每天都在跑的設計循環》（85 / 100）**：流程閉環圖＋核心數據（`+10%`）構成最平衡的畫面重心，單頁資訊密度與美感皆達標。
3. **第 3 名 — P07《從螢幕前到第一線現場》（83 / 100）**：全場唯二真實攝影圖撐起強烈的環境反差（數位研發 vs 無塵室前線），有效切換簡報視覺節奏。

### 4. 最需要改善的三頁（Bottom 3）

1. **第 1 名 — P11《聽見第一線的真實聲音》（42 / 100）**：存在實際 HTTP 404 缺圖與未替換的 `＿＿` 模板填空字樣，對外呈現直接曝露「未完工」狀態。
2. **第 2 名 — P12《職人訪談：職業甘苦談》（54 / 100）**：版型與 P02、P09 撞型，且內容仍停留在大綱占位階段，缺乏具體訪談金句或人物視角設計。
3. **第 3 名 — P08《工作環境的三個面向》（64 / 100）**：緊接在精彩攝影頁 P07 之後卻退回單調的三欄文字框，且將「82% 遠距彈性」這個極強的數據埋沒於普通文字中。

---

## 五、AI 模板感（AI Slop）深度診斷

- **成功避開的部分（值得肯定）**：
  - 沒有濫用「深色背景＋紫藍發光漸層＋圓角玻璃卡片（Glassmorphism）＋Emoji 圖示＋Inter/Space Grotesk」的典型 AI 生成模板套路。
  - 色彩克制、邊界乾淨，確實有刻意追求瑞士平面印刷感。
- **仍殘留的「AI 系統生成味」來源**：
  1. **版型同質化循環**：P02 / P09 / P12（三列細線表）與 P05 / P06 / P08（雙線夾三欄/雙欄）占了全場近半數頁面，看得出是把內容「套進少數幾套 CSS 格子模板」，而非為每頁量身編排視覺重心。
  2. **未清洗的佔位結構**：P11 的 `建議照片：...` 與 `＿＿`、P12 的骨架占位句，帶有明顯 AI 先行搭架的半成品痕跡。
  3. **系統預設字體導致精緻度封頂**：未使用訂製中文字體（如思源黑體 / Noto Sans TC 完整字重或台北黑體 / 粉圓體混搭標題），導致正黑體在大型標題上出現略微參差的字距與僵硬筆畫，與「瑞士雜誌風」的預期拉開落差。

---

## 六、所有發現的問題總表（依嚴重度分級）

| 編號 | 嚴重度 | 分類 | 位置 | 問題說明與實測影響 |
| :--- | :---: | :--- | :--- | :--- |
| **Q1** | **Critical** | 資源缺失 / 完成度 | `P11` (`images/interview.jpg`) | 圖片載入回傳 `404`，顯示虛線佔位框與 `＿＿` 填空文案，無法直接正式上台或公開發布。 |
| **Q2** | **High** | 無障礙 (A11y) | `index.html` 行 153–159 | `.p2-myth-row:focus` 等五組互動元素直接 `outline: none` 且未補 `:focus-visible` 樣式，鍵盤 `Tab` 操作完全看不見當前焦點。 |
| **Q3** | **High** | 語意標籤 (A11y) | `P02/P03/P04/P05/P10` | 可點擊項目皆使用 `<div>` 或 SVG `<g>` 搭配 `tabindex="0"`，缺少 `role="button"` 與 `aria-pressed` / `aria-expanded` 狀態宣告。 |
| **Q4** | **High** | 版型重複與數據視覺化 | `P02, P05, P06, P08, P09, P12` | 半數頁面落入「三列細線」或「雙線分欄」重複結構；`66%`（P06）與 `82%`（P08）未做大數字或圖表視覺化。 |
| **Q5** | **Medium** | 字體系統與階層 | 全域 `:root` & `42–52px` 字級 | 微軟正黑體在多數裝置僅 400/700 兩階字重，CSS `600/800/900` 視覺塌陷；內文 42–46px 與副標 50–52px 對比不足。 |
| **Q6** | **Medium** | 互動提示與資訊保留 | `P02/P03/P04/P05/P10` | 互動元素缺乏微弱角標或提示（如小圖示／狀態圓點）；P10 點開預防卡片後會隱藏原有症狀與 `6.19 億 / 85 分貝` 數據。 |
| **Q7** | **Medium** | 風格一致性細節 | `P04` & `P05` & `P08` | `P04` 互動時出現黑色硬陰影（`.step-shadow`），與全套平面細線系統格格不入；`P05` 預設左藍右黑不對稱；`P08` 採 4px 藍頂線異於他頁。 |
| **Q8** | **Medium** | 講稿功能落差 | `script.md` vs `index.html` | `script.md` 記載之熱鍵 `M`（目錄）與 `T/S/R`（計時器）於 `index.html` 並未實作，且講稿提及「不支援點擊換頁」與實際 `.edge-zone` 衝突。 |
| **Q9** | **Low** | 行動端與轉場體驗 | `390×844` & `.slide` | 手機直式等比縮放文字僅約 8.5px 且缺觸控左右滑動手勢；`14px / 180ms` 翻頁動效偏平淡，`user-select: none` 封鎖文字選取。 |

---

## 七、具體改善建議（僅建議，本次未改動任何原始檔）

1. **立即補齊 `P11` 與 `P12` 實質內容（最高優先）**：
   - 補入真實 `images/interview.jpg`（建議與 P07 同採高解析 3:2 或 4:3 實景照）並填入受訪工程師真實年資、代表專案與 2–3 句精簡直接引語，讓 `P12` 改採「大型引文排版（Pull Quote）」而非再次複製三列細線表。
2. **引入真正的多字重中文字型以拉開排版階層**：
   - 若允許連網載入，可引入 `Noto Sans TC`（`400 / 500 / 700 / 900`）搭配英數幾何無襯線體（如 `Space Grotesk` 或 `JetBrains Mono` 用於頁碼與編號），並將內文縮收至 `34px–38px`、小標維持 `48px–52px`、主標題強化至 `84px–96px`，讓版面瞬間從「PPT 正黑體」升級為「出版級設計稿」。
3. **重塑 `P08` 與 `P09` 打破視覺疲乏**：
   - `P08` 建議將「**82%** 遠距彈性」放大為與 P04 `+10%` 同級的巨型數據指標（`96px+`），搭配簡潔比率條；`P09` 可為辦公室／無塵室／工地三場域加入與 `P10` 一致的雙色細線 SVG 風險圖示。
4. **改良互動提示與 `P10` 雙資訊並存**：
   - 為互動元件加入極克制的編輯風線索（例如左下／右下小字註記「點擊節點查看實務」、P04 預設選中第 01 步或加上細微互動指示點）；`P10` 建議改為**並排或上下雙行顯示**，讓「全球 6.19 億人 / 85 分貝」等數據與「預防做法」可同時被觀眾看見。
5. **補齊無障礙焦點環與對齊講稿功能**：
   - 將 `:focus { outline: none; }` 改為 `:focus-visible { outline: 3px solid var(--cobalt); outline-offset: 4px; }`，並補上 `role="button"` 與 `aria-pressed`；同步清理或補實作 `script.md` 中提到的 `M`（頁碼抽屜）與 `T/S/R`（角落計時器）。
6. **打磨轉場與 `P13` 結尾呼應**：
   - 翻頁可加入輕微 `opacity` 漸變與標題/內文錯落進場（Staggered Reveal，約 `40ms` 間隔）；`P13` 右側可重現 `P01` 的幾何製圖圓框或放大收束線條，達成完整的首尾視覺閉環。
