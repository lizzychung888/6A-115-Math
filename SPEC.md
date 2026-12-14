# 產品技術規格書（SPEC.md）：六上數學糖果島大冒險（康軒版 6～9 單元期末篇 v2.1）

* **文件版本**：v2.1（最終定稿・零白屏容錯與無痛資料遷移強化版）
* **產品定位**：國小六年級數學（康軒版六上第 6～9 單元）遊戲化自主學習、互動幾何雙透視拆解與教師戰情評量平台
* **目標受眾**：國小六年級學生（平板／手機／桌機跨裝置操作）、國小數學科任與級任教師
* **部署與託管架構**：**零建置（Zero-Build）純前端單一 HTML 檔案（`part2.html`）**，託管於 GitHub Pages（`6A-115-Math`），教師透過 GitHub 網頁版拖拉上傳即可更新，無需架設後端或執行編譯指令。

---

## 1. 技術棧選型與防白屏容錯架構（Tech Stack & Resilience）

| 技術層級 | 選型方案 | 架構規範與防呆要求 |
| :--- | :--- | :--- |
| **部署結構** | **零建置單一 HTML（Zero-Build SPA）** | 維持單檔 `part2.html` 部署，與期中篇 `index.html`（1～5 單元）透過相對路徑雙向串接。 |
| **核心框架** | **React 18 UMD + Babel Standalone** | 透過穩定 CDN 載入；**嚴格禁止在 JSX 模板字串內出現未轉義換行**（所有換行必須明確寫成 `\n`），避免 Babel 執行期拋出 `Unterminated string constant` 導致白屏。 |
| **原生救援層** | **Native `<head>` `window.onerror` 攔截器** | 在載入 React/Babel 之前，於原生 JS 註冊全域錯誤監聽；若腳本編譯或執行異常，自動在 `#root` 渲染友善錯誤提示卡片與「🧹 一鍵清除損壞快取並重新載入」按鈕，**絕對杜絕全白畫面**。 |
| **樣式系統** | **Tailwind CSS CDN + 自訂 CSS Variables** | 響應式斷點支援手機直立（`< 480px`）、平板橫直（`820px`）與桌機；所有互動按鈕強制 `min-height: 44px` 確保觸控友善。 |
| **圖形引擎** | **參數化原生動態 SVG** | 由純 JSON 參數驅動繪圖，內建螞蟻爬行虛線動畫（`stroke-dashoffset`）與色塊平移旋轉（`transform`）。 |
| **手寫計算紙** | **HTML5 Canvas (`PointerEvent`)** | 支援滑鼠、手指觸控與觸控筆低延遲書寫，支援藍筆、螢光筆、橡皮擦與網格底紋。 |
| **資料持久化** | **Web Storage API (`localStorage`)** | 內建版本偵測與向下相容遷移引擎（Schema Migration），保護既有班級學生的過關紀錄。 |

---

## 2. 頁面視圖與狀態路由規劃（View & State Routing）

採用 **State-Driven SPA Routing（單頁視圖狀態切換）**，確保切換分頁時手寫計算紙筆跡與題目狀態不中斷：

1. **前置守門員：`IdentityGateModal`（強制實名報到卡）**
   * **觸發條件**：`localStorage` 讀取或遷移後，若 `student.seat` 或 `student.name` 為空值（防範產生「未具名探險家」）。
   * **防呆規則**：班級（預設 `601`）、座號（`1～45` 正整數）、姓名（去除前後空白後 $\ge 2$ 字元）驗證通過後方可關閉彈窗進入主地圖。
2. **視圖 A：`MapView`（冒險地圖與斷點續玩大廳）**
   * 頂部顯示 `ResumeBanner`（自動斷點續玩橫幅），一鍵跳轉至上次未完成的關卡。
   * 提供「難度切換器（🌱 基礎核心闖關 / 🔥 菁英進階挑戰）」與「四座單元小島卡片（單元 6、7、8、9）」。
   * 依據教師設定的 `openUnits`（例如 `[6, 7]`），標示「⭐ 本週開放進度」徽章。
3. **視圖 B：`BattleView`（雙重防猜題＋分步拆解戰鬥闖關）**
   * 左欄：題幹敘述、公式小幫手（基礎模式顯示）、參數化 SVG 幾何圖形（複合圖形附「🐜 看周長 / 🎨 看面積」透視切換）。
   * 右欄：兩段式作答面板（第一步：算式選擇 $\rightarrow$ 第二步：數值計算／分步拆解鷹架）＋ 圓圓精靈診斷提示框 ＋ 可折疊「✏️ 魔法計算紙」。
4. **視圖 C：`LabView`（複合圖形與牛羊吃草雙透視實驗室）**
   * 預設停留在**靜態原圖觀察模式**（不劇透答案），學生點擊 SVG 圖形本身才啟動拆解動畫。
   * 提供「🐜 看周長（描邊）」與「🎨 看面積（塗色）」一鍵切換開關。
5. **視圖 D：`CheatsheetView`（6～9 單元重點秘笈卡片）**
   * 條列四大單元核心公式、單位換算階梯與高頻陷阱。
6. **視圖 E：`ReportAndAdminView`（個人學習歷程 ＆ 教師戰情預警後台）**
   * 學生端：四大單元進度條、通關時間軸、錯題筆記、一鍵複製 `PI6789:...` 戰績代碼。
   * 教師端：批次貼上代碼解析器、開放計分單元勾選器（6/7/8/9）、百分制計分模式切換器、🚨 紅黃燈異常預警標記與 UTF-8 BOM CSV 匯出。

---

## 3. 前端元件樹狀結構（Component Tree）

```text
App (全域狀態管理、v1->v2 localStorage 遷移器、openUnits 設定)
├── GlobalErrorFallback        # 原生 JS 層級之白屏救援卡片（含清除快取按鈕）
├── IdentityGateModal          # 首次進入強制實名防呆彈窗（班級/座號/姓名驗證）
├── TopNavigationBar           # 品牌標題、星星計數器、5 大主視圖切換、回 1~5 單元連結
├── MapView                    # 冒險地圖主畫面
│   ├── ResumeBanner           # 自動斷點續玩提示橫幅
│   ├── DifficultyToggle       # 基礎核心 vs. 菁英進階切換器
│   ├── IslandSelectorGrid     # 單元 6、7、8、9 小島卡片
│   └── StageNodeTrack         # 4 道關卡節點路線圖（已過關 / 可挑戰 / 未解鎖）
├── BattleView                 # 戰鬥闖關畫面
│   ├── QuestionCard           # 題幹、公式提示與圖形容器
│   │   └── GeometryFigure     # 純 JSON 參數化動態 SVG 渲染器
│   ├── TwoStepAnswerPanel     # 兩段式作答狀態機
│   │   ├── Step1FormulaSelect # 第一階段：算式選擇（5 秒冷卻鎖定 + 錯 2 次換類似題）
│   │   ├── Step2NumberInput   # 第二階段：數值輸入（錯滿 3 次展開分步拆解）
│   │   ├── StepBreakdownBox   # 分步拆解鷹架小格子（逐格引導中間步驟）
│   │   └── SpiritHintBox      # 圓圓精靈錯誤診斷與引導提示框
│   └── ScratchpadCanvas       # HTML5 Canvas 手寫計算紙
├── LabView                    # 複合圖形互動拆解實驗室
│   ├── LabCategoryTabs        # 分類切換（複合鋪色面積 / 牛羊吃草轉彎專區）
│   ├── LabModeToggle          # 「🐜 看周長（描邊）」vs.「🎨 看面積（塗色）」雙切開關
│   └── InteractiveLabStage    # 共用 SVG 座標系統之點擊觸發動畫畫布 + 分步解析
├── CheatsheetView             # 四大單元重點秘笈總整理
└── ReportAndAdminView         # 學習歷程與教師戰情後台
    ├── StudentProgressCard    # 個人資料檢視、單元進度條、PI6789 代碼一鍵複製
    ├── StudentTimelineList    # 個人通關歷程時間軸與錯題診斷紀錄
    └── TeacherDashboard       # 批次匯入代碼、計分規則設定器、紅黃燈預警總表與 CSV 匯出
```

---

## 4. 核心資料流與 Schema 設計（Data Flow & Schemas）

### 4.1 舊版資料無痛向上遷移規範（Schema Migration）

系統啟動初始化 `AppLocalState` 時，依序檢查 `candy-math-6a-part2-v6`（新版鍵值）與舊版鍵值（`candy-math-6a-part2-v5`、`candy_math_6a_part2_v2`）：
1. 若偵測到舊版資料，**完整保留** `student.classCode`、`student.seat`、`student.name`、`stars`、`completed`（已過關題目字典）與 `logs`（錯誤紀錄）。
2. 自動補齊新版預設欄位（如 `variantMap: {}`、`usedScaffold: false`），並寫入新版鍵值，確保班上已作答同學重新打開網頁時進度零遺失。

### 4.2 題庫、變體題與分步拆解 Schema（`QuestionSchema`）

所有題目與圖形均採純 JSON 宣告式結構，與視圖邏輯完全解耦：

```typescript
interface SubStep {
  prompt: string;                 // 分步引導問題（例：「第 1 步：直徑 12 公分，半徑是多少公分？」）
  answer: number;                 // 該步驟標準數值（例：6）
  unitText: string;               // 單位（例：「公分」）
}

interface QuestionVariant {
  stem: string;                   // 題幹文字
  diagram: { type: string; params: Record<string, number | string> }; // SVG 繪圖參數
  options: Array<{ id: string; expr: string; correct?: boolean; hl?: string; hint?: string }>;
  answer: number;                 // 最終標準答案
  stepHint: string;               // 算式提示
  explain: string;                // 過關詳解
  subSteps: SubStep[];            // 第二階段算錯達 3 次時展開的拆解小格子
}

interface QuestionItem {
  id: string;                     // 題目唯一識別碼（如 'u6b1'）
  unit: 6 | 7 | 8 | 9;
  level: 'basic' | 'adv';
  order: 1 | 2 | 3 | 4;
  formulaReminder?: string;       // 基礎模式常駐公式提示
  base: QuestionVariant;          // 預設主題目
  variants: QuestionVariant[];    // 第一階段選錯達 2 次時自動切換的類似題變體
}
```

### 4.3 互動實驗室共用座標系統規範（Unified SVG Lab Coordinate Spec）

* 實驗室中每組模型（如風車四葉形、勾玉割補形、操場跑道、羊吃草 20m / 30m / 50m）必須定義**單一幾何路徑集合（Single Source of Geometry Paths）**。
* 當切換 `viewMode === 'perimeter'`（周長模式）與 `viewMode === 'area'`（面積模式）時，**僅改變 SVG `<path>` 的 `fill`、`stroke` 與 `.ant-march` 動畫類別**，所有頂點座標、半徑與文字標籤位置必須 100% 維持不變，防止切換時畫面跳動。

### 4.4 戰績代碼編碼協議（`PI6789:...`）

維持 UTF-8 Base64 JSON 格式，完全向下相容既有 601 班學生繳交的代碼：

```json
{
  "c": "601",
  "s": "21",
  "n": "楊家慈",
  "st": 215,
  "u": [8, 8, 8, 0],
  "e": [3, 3]
}
```

---

## 5. 關鍵業務邏輯與計分演算法（Business Logic）

### 5.1 雙重防猜題與分步拆解狀態機

1. **階段一：算式選擇（`phase = 's1'`）**
   * **第 1 次選錯**：`s1Err + 1`，寫入錯題日誌，顯示精靈圖解提示並啟動 **5 秒強制閱讀冷卻倒數**（所有選項按鈕暫時 `disabled`）。
   * **累計選錯 $\ge 2$ 次**：觸發 **動態類似題替換（Variant Swap）**，自動切換至 `variants` 中不同數字的同觀念題目並重置選項，徹底杜絕排除法盲猜。
2. **階段二：數值計算與分步拆解鷹架（`phase = 's2'`）**
   * **第 1～2 次算錯**：`s2Err + 1`，顯示精靈提示引導學生使用右側「魔法計算紙」列直式驗算。
   * **累計算錯 $\ge 3$ 次**：自動展開 `subSteps` 分步拆解小格子（如先算半徑 $\rightarrow$ 再算 $r \times r$ $\rightarrow$ 最後乘 $3.14$），學生逐格填對中間步驟後即可過關。
   * **數值容許誤差**：`Math.abs(input - answer) <= 0.005`。

### 5.2 教師後台百分制計分公式（達標封頂＋抵銷扣分制）

教師於後台勾選開放採計單元集合 $U_{selected}$（預設 `[6, 7]`）：
* 開放單元總過關題數：$D_{total} = \sum_{u \in U_{selected}} \text{completedCount}(u)$
* 開放單元基礎題達標門檻：$T_{basic} = 4 \times |U_{selected}|$（勾選 6、7 單元時為 $8$ 題）
* 觀念錯誤總次數：$E_{concept}$；計算錯誤總次數：$E_{calc}$

1. **模式 A：鼓勵達標制（平時作業用）**
   $$\text{Score}_{encourage} = \min\left(100,\; 60 + 40 \times \frac{D_{total}}{T_{basic}}\right)$$
2. **模式 B：精熟扣分制（測驗評量用・含超額進階題抵銷扣分機制）**
   * 未封頂原始題數得分：$\text{RawScore} = 60 + 40 \times \frac{D_{total}}{T_{basic}}$（若學生多做進階題，超出 $T_{basic}$ 的部分可先抵銷錯誤扣分，最終再封頂 $100$ 分）。
   $$\text{Score}_{mastery} = \min\left(100,\; \max\left(60,\; \text{RawScore} - 1.0 \times E_{concept} - 0.5 \times E_{calc}\right)\right)$$

### 5.3 教師後台「🚨 學習異常紅黃燈預警」規則

| 預警燈號 | 觸發條件 | 教學診斷與輔導建議 |
| :--- | :--- | :--- |
| 🔴 **紅燈（急需介入）** | `D_total < T_basic` **且** `(E_concept + E_calc) >= 15` | 進度落後且存在嚴重觀念卡關或盲猜行為，建議優先進行一對一補救。 |
| 🟡 **黃燈（觀念試誤）** | `E_concept >= 10` | 雖有作答但第一階段選算式錯誤過多，建議抽問口頭說明列式理由。 |
| 🟠 **黃燈（計算粗心）** | `E_calc >= 10` | 列式觀念正確但 `× 3.14` 或單位換算易粗心，建議要求使用計算紙驗算。 |
| 🟢 **綠燈（表現穩健）** | 已達標且未觸發上述異常條件 | 觀念與計算皆穩健，可鼓勵挑戰進階關卡或擔任同儕小老師。 |

---

## 6. 驗收標準（Acceptance Criteria）

1. **零白屏與容錯驗收**：部署於 GitHub Pages 後頁面 100% 正常渲染；人工模擬腳本錯誤時，原生救援層能正確顯示錯誤提示與清除快取按鈕，不出現全白畫面。
2. **無痛資料遷移驗收**：瀏覽器存有舊版 `localStorage` 紀錄時，重新整理升級為新版後，原有班級、座號、姓名、星星數與過關題目完整保留不遺失。
3. **防猜題與鷹架驗收**：第一階段選錯 1 次觸發 5 秒冷卻、選錯 2 次自動換類似題；第二階段算錯 3 次自動展開分步拆解小格子。
4. **實驗室雙透視驗收**：預設顯示靜態原圖，點擊圖形才啟動動畫；切換「🐜 看周長 / 🎨 看面積」時圖形座標不跳動。
5. **教師後台與計分驗收**：貼上全班 `PI6789:...` 代碼並勾選「單元 6、7」後，準確依「達標封頂＋抵銷扣分制」算出 100 分制成績、顯示紅黃燈預警，且匯出的 CSV 檔以 Excel 開啟中文無亂碼。