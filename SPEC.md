# 產品技術規格書（SPEC.md）：六上數學糖果島大冒險（康軒版 6～9 單元期末篇）

* **文件版本**：v2.0（架構重構版）
* **產品定位**：國小六年級數學（康軒版六上第 6～9 單元）遊戲化自主學習、互動幾何拆解與教師戰情評量平台
* **目標受眾**：國小六年級學生（平板／手機／桌機跨裝置操作）、國小數學科任與級任教師
* **部署架構**：純前端靜態單頁應用（Zero-Backend SPA），可直接託管於 GitHub Pages（如 `6A-115-Math`），無需額外架設伺服器或資料庫

---

## 1. 技術棧選型（Tech Stack）

| 技術層級 | 選型方案 | 選型理由與架構考量 |
| :--- | :--- | :--- |
| **核心框架** | **React 18** (Functional Components + Hooks) | 適合複雜的闖關狀態機（Phase S1/S2/Done）、動態題目生成與 SVG 互動狀態管理。 |
| **樣式系統** | **Tailwind CSS** + 自訂 CSS Variables | 快速實作圓角童趣卡片、觸控友善大按鈕（min-height 44px）與手機／平板響應式排版（Mobile-First）。 |
| **圖形引擎** | **原生動態 SVG + CSS Keyframes / Transitions** | 零外部繪圖套件依賴，精準控制圓弧路徑、螞蟻描邊虛線動畫（`stroke-dashoffset`）與色塊平移旋轉（`transform`）。 |
| **手寫計算紙** | **HTML5 Canvas API (`PointerEvent`)** | 支援滑鼠、觸控螢幕與 Apple Pencil／觸控筆低延遲書寫，內建藍筆、螢光筆、橡皮擦與網格底紋。 |
| **本機持久化** | **Web Storage API (`localStorage`)** | 自動保存學生實名資料、斷點關卡進度、學習歷程時間軸與教師匯入的班級名單。 |
| **資料交換協議** | **UTF-8 Base64 壓縮戰績代碼 (`PI6789:...`) + CSV 匯出** | 無後端架構下，讓學生一鍵複製代碼透過 Google 表單／Classroom 繳交，教師後台批次解碼並匯出 Excel 相容 CSV。 |

---

## 2. 頁面視圖與路由狀態規劃（View & State Routing）

因部署於靜態網頁環境，採用 **State-Driven SPA Routing（單頁視圖狀態切換）**，避免多頁面跳轉造成計算紙或闖關狀態遺失：

1. **前置守門員視圖：`IdentityGateModal`（強制實名登入卡）**
   * **觸發條件**：`localStorage` 中尚未記錄有效的 `student.seat` 或 `student.name`。
   * **防呆規則**：班級（預設 `601`）、座號（1～40 正整數驗證）、姓名（去除空白後長度 $\ge 2$）皆填寫完成後，才解鎖進入主地圖。
2. **主視圖 A：`MapView`（冒險地圖與斷點續玩大廳）**
   * 頂部顯示「斷點續玩橫幅（Resume Banner）」，一鍵跳轉至上次未完成關卡。
   * 提供「難度切換器（🌱 基礎核心闖關 / 🔥 菁英進階挑戰）」與「四座單元小島卡片（單元 6、7、8、9）」。
   * 若教師在設定中標記特定單元為「本週開放範圍」（例如單元 6、7），卡片上顯示 `⭐ 本週重點進度` 徽章。
3. **主視圖 B：`BattleView`（兩段式防猜題戰鬥闖關）**
   * 左欄：題幹敘述、公式小幫手（基礎模式顯示）、動態 SVG 幾何圖形（複合圖形附「🐜 看周長 / 🎨 看面積」雙切透視鏡）。
   * 右欄：兩段式作答面板（第一步：算式選擇 $\rightarrow$ 第二步：數值計算）＋ 圓圓精靈提示框 ＋ 可折疊「✏️ 魔法計算紙」。
4. **主視圖 C：`LabView`（複合圖形與牛羊吃草互動拆解實驗室）**
   * 預設進入**靜態原圖觀察模式**（不自動播放動畫），學生點擊 SVG 圖形本身才觸發拆解／拼圖／繞牆角折彎動畫與分步解析。
   * 支援同圖切換「🐜 周長模式（外圍描邊）」與「🎨 面積模式（內部色塊重組）」。
5. **主視圖 D：`CheatsheetView`（6～9 單元重點秘笈卡片）**
   * 條列四大單元核心公式、單位換算階梯與常見陷阱提醒。
6. **主視圖 E：`ReportAndAdminView`（學生學習歷程 ＆ 教師戰情計分後台）**
   * **學生區塊**：四大單元進度條、個人通關時間軸、錯題診斷筆記、一鍵複製 `PI6789:...` 戰績代碼。
   * **教師區塊**：批次貼上代碼解析器、**「開放單元勾選器（6/7/8/9）」**、**「百分制計分模式切換（鼓勵達標制 / 精熟扣分制）」**、全班成績總表與一鍵匯出 CSV。

---

## 3. 前端元件樹狀結構（Component Tree）

```text
App (全域狀態管理：student, activeUnit, level, progress, openUnits, scoringMode)
├── IdentityGateModal          # 首次進入強制實名防呆彈窗（班級/座號/姓名）
├── TopNavigationBar           # 品牌標題、星星計數器、5 大主視圖切換按鈕、回 1~5 單元連結
├── MapView                    # 冒險地圖主畫面
│   ├── ResumeBanner           # 自動斷點續玩提示橫幅
│   ├── DifficultyToggle       # 基礎核心 vs. 菁英進階切換器
│   ├── IslandSelectorGrid     # 單元 6、7、8、9 小島卡片（含開放單元徽章）
│   └── StageNodeTrack         # 4 道關卡節點路線圖（已過關 / 可挑戰 / 未解鎖）
├── BattleView                 # 戰鬥闖關畫面
│   ├── QuestionCard           # 題幹、公式提示與圖形容器
│   │   └── GeometryFigure     # 動態 SVG 幾何圖形（含周長/面積透視切換與紅光高亮）
│   ├── TwoStepAnswerPanel     # 兩段式作答引擎（含動態類似題替換與冷卻計時器）
│   │   └── SpiritHintBox      # 圓圓精靈錯誤診斷與引導提示框
│   └── ScratchpadCanvas       # HTML5 Canvas 手寫計算紙（藍筆/螢光筆/橡皮擦/清空）
├── LabView                    # 複合圖形互動拆解實驗室
│   ├── LabCategoryTabs        # 分類切換（複合鋪色面積 / 牛羊吃草轉彎專區）
│   ├── LabShapeSelector       # 經典圖形選擇按鈕列
│   └── InteractiveLabStage    # 點擊觸發動畫的 SVG 畫布 + 周長/面積雙切換 + 分步解析卡
├── CheatsheetView             # 四大單元重點秘笈總整理
└── ReportAndAdminView         # 學習歷程與教師戰情後台
    ├── StudentProgressCard    # 個人資料檢視、單元掌握度進度條、戰績代碼一鍵複製
    ├── StudentTimelineList    # 個人通關歷程時間軸與錯題診斷紀錄
    └── TeacherDashboard       # 教師批次匯入代碼、計分規則設定器、100分成績表與 CSV 匯出
```

---

## 4. 核心資料流與 Schema 設計（Data Flow & Schemas）

### 4.1 題庫與動態類似題 Schema（`QuestionSchema`）
為解決學生在第一階段「試誤猜題」的痛點，每道題目支援 `variants`（同題型不同參數變體），當同一題算式選錯達 2 次時自動切換變體重練：

```ts
interface QuestionVariant {
  params: Record<string, number>; // 例如 { radius: 12 } 替換原本 { radius: 10 }
  stem: string;
  options: { id: string; expr: string; correct?: boolean; hl?: string; hint?: string }[];
  answer: number;
  stepHint: string;
  explain: string;
}

interface QuestionItem {
  id: string;                     // 例如 'u6b1'
  unit: 6 | 7 | 8 | 9;
  level: 'basic' | 'adv';
  order: 1 | 2 | 3 | 4;
  formulaReminder?: string;
  shape: ShapeConfig;             // 傳入 GeometryFigure 的繪圖參數
  base: QuestionVariant;          // 預設題目
  variants: QuestionVariant[];    // 選錯達 2 次時切換的類似題變體
}
```

### 4.2 本機持久化資料結構（`localStorage`）

```ts
interface AppLocalState {
  student: {
    classCode: string;            // 預設 '601'
    seat: string;                 // 必填座號
    name: string;                 // 必填姓名
  };
  unitId: 6 | 7 | 8 | 9;
  level: 'basic' | 'adv';
  stars: number;
  lastQid: string | null;         // 斷點續玩指標
  completed: Record<string, {
    stars: number;
    s1Err: number;                // 算式觀念錯誤次數
    s2Err: number;                // 數值計算錯誤次數
    doneAt: number;               // Unix Timestamp
  }>;
  logs: Array<{
    ts: number;
    qid: string;
    unit: number;
    kind: 'concept' | 'calc';
    stem: string;
  }>;
}
```

### 4.3 戰績代碼編碼協議（`PI6789:...`）
維持輕量化 Base64 JSON 格式，向下相容既有代碼並支援教師後台解析：

```json
{
  "c": "601",             // 班級代碼
  "s": "21",              // 座號
  "n": "楊家慈",           // 學生姓名
  "st": 215,              // 總冒險星星數
  "u": [8, 8, 8, 0],      // 依序為單元 6、7、8、9 的過關題數（每單元滿題 8 題）
  "e": [3, 3]             // [觀念錯誤總次數, 計算錯誤總次數]
}
```

---

## 5. 關鍵業務邏輯與演算法規格（Business Logic）

### 5.1 雙重防猜題狀態機（Anti-Guessing State Machine）
1. **階段一（算式選擇 `phase = 's1'`）**：
   * 學生點擊錯誤選項時：`s1Err` 加 1，記錄 `logs`（`kind: 'concept'`），顯示精靈提示並啟動 **3 秒閱讀冷卻鎖定**（按鈕暫時 `disabled` 並顯示倒數，強迫閱讀提示）。
   * **類似題重練機制**：當單題 `s1Err >= 2` 時，自動從 `variants` 抽取一組新數字的類似題替換當前題目，重置選項狀態，確保學生必須真正理解算式結構才能進入階段二。
2. **階段二（數值計算 `phase = 's2'`）**：
   * 算式選對後解鎖數字輸入框，引導使用右側手寫計算紙驗算。
   * 容許浮點數誤差 `Math.abs(input - answer) <= 0.0005`（相容小數 `0.0002` 與 `3.14` 乘法結果）。
   * 一次通關（`s1Err === 0 && s2Err === 0`）獲得 **10 顆星**；經提示或重練後通關獲得 **5 顆星**。

### 5.2 教師後台百分制成績計算演算法（`calculateScore`）
教師可於後台自由勾選「採計單元（例如 `[6, 7]`）」與「計分模式」：

* **定義參數**：
  * $U_{selected}$：教師勾選的開放單元集合（例如單元 6 與 7，共 $2$ 個單元）。
  * $D_{total} = \sum_{u \in U_{selected}} \text{completedCount}(u)$（學生在開放單元內的總過關題數）。
  * $T_{basic} = 4 \times |U_{selected}|$（開放單元的基礎題總數，如 6、7 單元為 $8$ 題）。
  * $T_{all} = 8 \times |U_{selected}|$（開放單元的基礎＋進階總題數，如 6、7 單元為 $16$ 題）。
  * $E_{concept}$：觀念錯誤總次數；$E_{calc}$：計算錯誤總次數。
* **模式 A：基礎達標制（鼓勵平時作業用）**
  $$\text{Score}_A = \min\left(100,\; 60 + 40 \times \frac{D_{total}}{T_{basic}}\right)$$
* **模式 B：全題數達標制（含進階挑戰滿分）**
  $$\text{Score}_B = \min\left(100,\; 60 + 40 \times \frac{D_{total}}{T_{all}}\right)$$
* **模式 C：精熟表現扣分制（測驗評量用）**
  $$\text{Score}_C = \max\left(60,\; \text{Score}_A - 1.0 \times E_{concept} - 0.5 \times E_{calc}\right)$$

---

## 6. 驗收標準（Acceptance Criteria）

1. **實名防呆驗收**：首次開啟網頁未填寫座號與姓名時，無法點擊地圖關卡；填寫後重新整理網頁，資料與關卡進度完整保留並可一鍵斷點續玩。
2. **防猜題驗收**：在同一題第一階段故意連續選錯 2 次算式，畫面需顯示 3 秒冷卻倒數並自動切換為不同數字的類似題變體。
3. **實驗室互動驗收**：進入實驗室任一圖形預設為靜態原圖；點擊 SVG 圖形後才播放拼圖／剪貼／轉彎動畫，且複合圖形可自由切換「🐜 看周長」與「🎨 看面積」。
4. **教師計分與匯出驗收**：貼入全班 `PI6789:...` 代碼後，勾選「僅採計單元 6、7」並切換計分模式，畫面即時更新 100 分制成績，且匯出的 CSV 檔以 Excel 開啟中文無亂碼（需含 UTF-8 BOM `\uFEFF`）。
5. **跨裝置響應式驗收**：在 iPhone 直立（375px 寬）與 iPad 橫向（1024px 寬）檢視時，文字不重疊、計算紙可正常手寫塗鴉、按鈕點擊區域皆大於 `44px × 44px`。