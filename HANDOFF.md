# 質數與合成數 Beat Challenge｜Antigravity 專案交接文件（HANDOFF）

> **專案目標**：為香港小學數學科（分辨 1–100 質數與合成數）打造一個 9:16 直度分屏互動節奏遊戲，上方顯示 2×4 數字卡跟拍跳格，下方提供前置鏡頭即時自拍預覽，並於本地即時合成同屏短片（MP4/WebM）供課堂回顧或下載分享。

---

## 1. 現有進度（已完成項目）

現已完成並通過語法與視覺檢查嘅單頁可運行原型（見本資料夾內 `index.html`）：

### 畫面與互動（9:16 直度分屏）
- **上方遊戲區（約 39% 高度）**：
  - 頂部狀態列：顯示主題標籤、當前回合（如 `回合 1 / 3`）、難度等級、實時 BPM 與節拍閃燈。
  - 階段提示條：動態切換前奏倒數、作答口令與答案揭曉提示。
  - **2×4 八格數字卡**：前奏 8 拍逐張彈出（帶縮放動畫）、作答 8 拍以粗綠框嚴格踩拍跳動、回合完結可選 4 拍著色揭曉答案（藍 = 質數、橙 = 合成數、灰 = 1 非質非合）。
- **下方鏡頭與控制區（約 61% 高度）**：
  - 支援前置／後置鏡頭切換、水平鏡像（Mirror）切換、喇叭靜音切換（靜音只關外放，錄影仍保留節拍聲）。
  - 具備「無鏡頭模擬舞台」降級畫面，方便桌面無鏡頭環境下先測試節奏與錄影流程。
  - 挑戰進行時自動隱藏底部設定與快捷按鈕，只保留右上／底部低調 `REC` 計時與「停止挑戰」按鈕。

### 數學出題引擎（1–100）
- 內置 `isPrime(n)` 與 `classifyNumber(n)`，嚴格區分**質數**、**合成數**及**1（非質非合）**。
- **加權平衡抽題**：確保每 8 格包含 3–4 個質數與 4–5 個合成數，避免純隨機出現單調連排。
- **四種難度模式**：
  - `Lv 1 入門`（2–20，預設 95 BPM）
  - `Lv 2 進階`（2–50，預設 105 BPM，加重單數合成數比例）
  - `Lv 3 大師`（2–100，預設 115 BPM，重點加入 51, 57, 63, 69, 77, 81, 87, 91, 93, 99 等偽質數陷阱）
  - `老師自訂題庫`（自由輸入 1–100 數字，自動按每 8 個分回合）
- **進階設定開關**：
  - 「1」號陷阱模式開關（加入 1，學生需叫「唔係！」）
  - 每回合後自動揭曉答案開關
  - 每回合自動加速（`+8 BPM`）開關
  - BPM 滑桿（80–140 BPM）與回合數選擇（1–5 回合）

### 節拍音效與同屏即時錄影
- **Web Audio API 精準排程器**：以 Lookahead 排程合成 Kick、Hi-hat、Clave、前奏倒數音與揭曉和弦，確保音畫零飄移。
- **內部混音防回音**：將合成節拍音軌與咪高峰人聲直接匯入 `MediaStreamAudioDestinationNode` 錄製，咪高峰唔回放至喇叭，避免嘯叫。
- **720×1280（9:16）Canvas 30fps 即時合成**：將上方卡片、綠框、倒數文字與下方鏡頭畫面實時繪製到隱藏 Canvas，交由 `MediaRecorder` 輸出（優先 `video/mp4`，不支援則自動降級 `video/webm`）。
- **成品回看彈窗**：挑戰完結自動顯示影片播放器、一鍵下載按鈕，以及本局所有回合嘅色標答案總覽（100% 本地處理，唔上傳伺服器）。

---

## 2. 檔案結構

```text
prime-beat-challenge/
├── index.html      # 完整單頁互動網頁應用（已改名可直接部署至 GitHub + Vercel）
├── HANDOFF.md      # 本交接文件（進度、技術細節與後續待辦）
└── README.md       # GitHub + Vercel 快速部署說明
```

---

## 3. 之後嘅工作清單（Next Steps for Antigravity）

建議喺 Antigravity 按優先次序推進以下項目：

### P0｜部署與實機驗證（首要）
- [x] **iPadOS Safari 錄影與音訊相容性修復**：
  - 於 `startChallenge()` 內在 `await initCamera()` 之前同步解鎖 `AudioContext` 與預熱語音合成，避免 Safari 遺失 User Gesture 導致無聲。
  - 切換前後鏡頭時先斷開並重新掛接咪高峰節點（`disconnectMicFromAudioGraph` / `connectMicToAudioGraph`），解決換鏡後錄影無聲問題。
  - 將 `compositeCanvas` 由 `display: none` 改為 off-screen 定位（`.offscreen-canvas`），避免 Safari 凍結 `captureStream(30)` 畫面；並移除重複 rAF 迴圈。
  - 優化 `MediaRecorder` MIME 協商、`1000ms` timeslice、回放 `load()`，並於成品彈窗加入原生 `navigator.share({ files })`「儲存至相片／分享」按鈕。
- [ ] 將本資料夾推送到 GitHub Repository，並連結 Vercel 取得正式 `https://*.vercel.app` 網址。
- [ ] **iPad Safari 實機最終驗收**：於實體 iPad 確認前置鏡頭授權、外放節拍音量（`speakerGain = 0.42`）與咪高峰增益（`micGain = 1.15`）平衡。

### P1｜視覺與校本化升級（已完成）
- [x] **校本／班別水印設定**：設定面版已加入「校本／班別水印」欄位並自動儲存至 `localStorage`，同步顯示於即時預覽、投影模式及 `compositeCanvas` 成品短片右下角。
- [x] **粵語／英語語音倒數提示**：設定面版支援「純節拍音效／粵語語音（三、二、一、開始）／英語語音（Three, Two, One, Go）」切換，並保留 Web Audio 精準節拍音軌。
- [x] **字體與卡片視覺細節**：為 `compositeCanvas` 加上立體卡片陰影、活動卡片綠色發光效果、底部漸層與可開關的 Reels 動感音符／星星裝飾。

### P2｜課堂進階功能（已完成核心項目）
- [x] **URL 參數分享題庫與 QR Code**：支援老師於設定或投影模式一鍵產生帶 Query String（`level`、`nums`、`bpm`、`rounds`、`trap1`、`reveal`、`speedup`、`school`、`voice`、`proj`）的分享連結及本地即時 QR Code，並可下載 QR Code 海報 PNG 貼入簡報或工作紙。
- [x] **全班投影模式**：新增一鍵切換「全班投影模式」（大畫面只顯示放大數字卡與大字倒數，隱藏自拍鏡頭），方便接駁投影機或電子白板全班跟拍。
- [ ] **離線化打包（可選）**：如果學校網絡完全封鎖外部 CDN，可再轉為 Vite 本地打包（`npm run build`）。

---

## 4. 貼入 Antigravity 嘅建議開場 Prompt

你可以將以下一段直接貼去 Antigravity 開始接力開發：

> 請先閱讀專案根目錄的 `HANDOFF.md` 與 `index.html`。這是一個香港小學數學科「1–100 質數與合成數 Beat Challenge」直度同屏錄影網頁應用，準備透過 GitHub + Vercel 部署給學生在 iPad Safari 使用。請先幫我檢視 `index.html` 在 iPadOS Safari 下的 Canvas 錄影（`MediaRecorder` + `AudioContext`）相容性，並按 `HANDOFF.md` 中的 P1 項目（加入可自訂學校／班別水印，以及 URL 參數分享老師自訂題庫功能）提出修改計劃。
