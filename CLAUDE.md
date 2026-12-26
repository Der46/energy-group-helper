# CLAUDE.md

Guidance for Claude Code when working in this repository.

## 專案概要

Coin Master 活動道具能量換算器：玩家輸入基本/額外能量與剩餘活動道具，換算成總能量並預估下一週分組。
純靜態網頁（無建置、無相依套件），部署在 GitHub Pages，可「加入主畫面」當 PWA 使用。

## 檔案結構

- `index.html`：唯一頁面，HTML / CSS / JS 全部 inline
- `manifest.webmanifest`：PWA 名稱、圖示、主題色（`#0f172a`）
- `images/`：App 圖示與各道具圖示（檔名 = `items[].icon` + `.png`）、`total-energy-demo.png`（步驟 1 範例圖）、`energy.png`（能量圖示）
- `mark.webp`（大佬群 Logo，480×480 透明）、`team-cm / team-sof / team-gangster / team-cmb.webp`（隊伍截圖）：與 `index.html` 同層
- `.claude/launch.json`：本機預覽用的 `python -m http.server 5173`

## 本機預覽

```bash
python -m http.server 5173
```

開 http://localhost:5173 。不要直接用 `file://` 開來測試，部分瀏覽器會擋圖片或 localStorage。

## 程式結構（index.html `<script>`）

所有資料都是資料驅動，改設定通常只動陣列：

- `items`：道具清單。`mul` = 1 個道具換幾點能量；`div` = 幾個道具換 1 點能量；
  `section` 為 `magic`（魔法王國）或 `normal`（一般活動）；`decimal: true` 允許小數與 K/M（目前只有紅/藍藥水）。
  道具欄位由 `renderItems()` 依此陣列產生，**HTML 裡沒有寫死的道具欄位**。
- `groupRows`：分組區間（`min`/`max` 為閉區間）。`rangeLabel` 用於比對，不要翻譯；顯示用 `displayRange()`（最高組改用 `topRange` 翻譯）。
  注意區間之間有空隙（例如 4,901–4,999），落在空隙會顯示「不在區間內」並提示到下一組還差多少。
- `translations`：`zh-Hant` / `en` / `vi` / `ja` / `ko` / `th` / `id` / `es` / `pt` 共九語。新增 UI 文字時每個語言都要加 key；
  手機寬度有限，文案要短：步驟列、底部結果列（`nextGroupShort`、`viewResult`）與按鈕要能在一行內放下，說明文字以一行為目標；
  新增語言要同時改 `<select id="languageSelect">` 的 option 與 `LOCALE_MAP`（數字格式）。
  泰文沒有空格，標題等長字串在詞與詞之間插入零寬空格（`\u200b`）避免斷在字中間；
  靜態文字用 `data-i18n="key"`，placeholder 用 `data-i18n-placeholder`，圖片 alt 用 `data-i18n-alt`，`aria-label` 用 `data-i18n-aria-label`。缺 key 會 fallback 到繁中。
- 語言與其他攻略站共用 `localStorage["coin999_lang"]`，只在使用者手動選語言時寫入；順序是 `?lang=` → `coin999_lang` → 舊 key `calculatorLanguage`（只讀不寫）→ 繁中。
- 頁首最左的 `.home-link` 回到入口站 coin-schedule（同一個分頁），不可移除；頁首順序是首頁｜標題＋署名｜語言。
- `calculateAll()`：每次輸入都重算總能量、小計、能量來源比例條、預估分組、下一組進度與分組對照表。
- 計算精度：道具能量相加後才 `Math.floor`，加總順序依 `items` 陣列順序（與舊版逐項相加一致）。
  例外：`roundUp: true` 的道具先各自 `Math.ceil`（失落魔藥單數瓶無條件進位）。

## 開場動畫與大佬群視窗

- `#splash` 是 `<body>` 第一個元素（先於 JS），動畫全用 CSS；`animationend`（限覆蓋層本身）、點擊、1.8 秒保險都會移除它。
- `#mkDialog` 由所有 `.teams-link` 按鈕開啟（標題署名與頁尾）。`showTeam(i)`：-1 = Logo，0～3 = `teams[i]`。
- 徽章熱區的百分比量自 1024×1024 原始 Logo，換 Logo 要重新量，並用 `elementFromPoint` 驗證四個徽章與正中央。
- `.mk-body` 必須是 `flex: 1 1 auto`，寫成 `flex: 1` 在 iPhone Safari 會被壓扁。`closedby="any"` 有給 Safari 的 JS 備援。
- `footer` 翻譯字串必須包含「大佬群」，JS 以它為界拆開放按鈕；隊伍名稱與「大佬群」不翻譯。

## 新增道具的步驟

1. 圖示放到 `images/<icon>.png`
2. 在 `items` 加一筆 `{ id, icon, section, mul | div }`
3. 在九個語言的 `translations` 加上 `<id>` 名稱（`mul` 可以是小數，例如失落魔藥 2.5）
4. 更新 `README.md` 的換算比例表

## UI / UX 原則

設計依這幾個 skill（裝在 `~/.claude/skills/`）審查與改寫，改 UI 前可再跑一次：
`/apple-design`（Apple HIG 審查）、`/frontend-design`（視覺方向、避免模板感）、`/ui-ux-pro-max`（UX 規則與 pre-delivery checklist）。

視覺概念取材自遊戲的「能量膠囊」：
- 招牌元素是結果面板裡的**能量膠囊分組量表**（`.meter` + `updateMeter()`）：分組由下（0）往上（1M），
  液面高度 = 目前分組 index + 在該組內的進度，金色刻度是你的位置。改 `groupRows` 時量表會自動跟著變。
- 深藍 `--night` 只用在結果面板與手機底部結果列（整頁唯一的重色區塊；開場與大佬群視窗是覆蓋層，另用深藍漸層襯 Logo）；輸入區是一整張紙（`.inputs`），
  三個段落用分隔線區隔，不要再拆成多張一樣的卡片。
- 數字（預估分組、總能量、小計、分組表、步驟編號）用 Google Fonts「Baloo 2」（`--font-display`），
  內文用系統中日韓字型。離線時會退回系統字型。
- `--capsule`（膠囊藍）= 你累積的能量；`--gold` = 你的結果。

- 版面順序對應使用流程：步驟 1 基礎能量 → 步驟 2 剩餘道具 → 步驟 3 結果（預估分組是最大的視覺焦點）。
  頂部三個步驟是連結，會跳到對應區塊；導覽列 `.steps-nav` 放在 `<header>` 外面，手機版才能一直吸附在頂端。
- 桌機（> 900px）：左側輸入、右側 sticky 結果面板。
- 手機（≤ 900px）：單欄，目標是**少滑動**（375px 寬約 2,000px 高，改版前約 3,150px）：
  - 頂端吸附步驟列（`bindSteps()` 用 `aria-current` 標示目前步驟）；底部固定結果列（總能量 + 預估分組 + 「看結果」），結果區進入畫面時自動隱藏。
    這兩個常駐元件的字級用 `min(rem, vw)` 封頂，放大文字時才不會被裁切。
  - 道具一列一個（圖示｜名稱＋比例＋換算｜輸入框），用 `display: contents` + grid 重排，**DOM 與桌機的道具格相同**；
    ≥ 約 750px 自動變兩欄。欄寬不足時由 `.panel` 的 container query 切換排法。不要改回兩欄小卡，長語言的名稱會換行。
  - 結果區：分組與總能量並排，「還差多少」緊接在下，能量來源與分組表左右並排（`.result-col` 的 container query 控制窄欄樣式）。
  - 範例圖可收合（`bindDemo()`）：沒填過基礎能量時攤開，填過就收起；桌機一直顯示。
- 「清除全部」在步驟 1 標題右側，回訪玩家不用捲到底才能清掉上週的數字。
- **一種顏色只代表一種意思**（HIG `color.md`）：
  - `--gold`：只用在「你的結果」（預估分組、目前所在組、進度條、主要動作按鈕）。例外：大佬群視窗選中的切換鈕與頁尾「大佬群」、標題署名徽章。
  - `--c-base` / `--c-magic` / `--c-normal`：三種能量來源。區塊加上 `src-base` / `src-magic` / `src-normal` class，
    道具格填值後會用該來源色亮起，與結果面板的比例條、圖例對應。
  - 標題旁的署名「大佬群製作」是深青底、金框加皇冠的徽章按鈕（`.byline`，開啟大佬群視窗），為使用者指定的樣式，不要改回灰字。
- 支援淺色/深色模式（`prefers-color-scheme`），所有顏色都是 `:root` token，新增顏色要同時給 light 與 dark 值，
  文字對比至少 4.5:1（token 旁的註解有算好的對比值）。另支援 `prefers-contrast: more` 與 `prefers-reduced-motion`。
- 字級一律用 `rem`；iOS 會透過 `font: -apple-system-body` 跟隨系統文字大小。道具格用
  `repeat(auto-fill, minmax(min(100%, Xrem), 1fr))`，文字放大時自動減少欄數。輸入框字級至少 16px（避免 iOS 自動放大）。
- 觸控目標 ≥ 44px；placeholder 顏色用 `--placeholder`（≥ 4.5:1）。
- 輸入會存在 `localStorage["calculatorInputs"]`（玩家切回遊戲看數字再回來，頁面被重新載入也不會遺失）。
- 「清除全部」不跳確認視窗，改成清除後在畫面底部浮出 8 秒的「復原」列（`.toast`）。
- 修改後要在 375px 與 1280px 寬度、淺色與深色、200% 文字大小下實際檢查，確認沒有水平捲軸、
  越南文/泰文等長字串不會溢出。

## 慣例

- 介面文字預設繁體中文；commit 訊息沿用 `fix:` / `feat:` 等前綴。
- 本工具為非官方玩家工具，頁尾免責聲明要保留。

## 分享預覽圖與相關工具

- `og.jpg`（1200×630）是貼到 LINE 時的預覽圖，由 `index.html` 的 `og:image` 引用；網址必須是完整網址。
- 頁尾的「相關工具」由 coin-schedule 的 `tools.js` 產生（14 站共用）；要改顯示哪些工具，改那個檔案的 `related`。本機單獨預覽這個 repo 時不會出現。
