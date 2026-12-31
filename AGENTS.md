# Ngobrol · 專案專屬規則與工作流程交接手冊

本檔案記錄 **Gawii** 的個人印尼文學習 App **Ngobrol** 之核心設計原則、學習者背景、資料相容鐵則與開發維護流程。在此專案中開啟任何新對話時，務必優先遵循本手冊。

---

## 1. 語言與風格鐵則
- **嚴格繁體中文（台灣用語）**：所有回覆、UI 文案、教學解析、程式碼註解**嚴禁出現任何簡體中文字**或中國大陸用語。
- **語氣與對象**：簡潔、鼓勵、實用；定位為「成人零碎時間自學的獨立設計工具」，**跳脫 Duolingo 遊戲化框架（不加回愛心扣血懲罰、不強調 XP 刷分）**。

---

## 2. 學習者檔案（Gawii）
- **目前程度**：A2（Elementary Conversational，已能寫出全印尼文零拼字錯誤的自然段落，並主動運用學習救命句與口語語氣詞）。
- **個人背景與核心生活情境**：
  - 台灣攝影師（`fotografer`），專攻人像攝影（`foto orang`），需要用溫柔敬語引導被攝者與長輩擺姿勢（`Permisi Bu`、`tidak usah senyum`、`dengan tenang`、`Kepala ke kiri sedikit`）。
  - 在台灣為移工辦學校的組織拍照，常與在台印尼移工學生（如 Siti）及朋友家的印尼移工（如 Susan）互動（`majikan`、`jaga nenek`、`Alhamdulillah`、`Aamiin`、`warung kopi`、`temenin`）。
  - 去過印尼兩次（中爪哇 Wonosobo 探望學生、峇里島 Bali）。
  - 練習調酒（Daiquiri）並用甘蔗汁（`air tebu`）取代蘭姆酒做清真無酒精調酒（`moktail` / `halal`），跨年可能去酒吧工作練調酒。
  - 喜歡黑咖啡（`kopi hitam`），不能喝牛奶（`tidak bisa minum susu`）；冬天喜歡跟朋友一起煮台式麻油雞（`soto ayam ala Taiwan`、`jahe`、`minyak wijen`），也超愛印尼料理（`rendang`、`bakso`、`gado-gado`、`sate ayam`、`soto`），並貼心準備無豬肉／無酒精菜單（`tanpa babi` / `tanpa alkohol`）。
  - 習慣在捷運（MRT）或咖啡廳零碎時間自學，新年目標是印尼文更流利（`Resolusi tahun depanku adalah bahasa Indonesia lebih lancar`），採**「雙軌學習法」**：在另一邊練習中印混搭真人對話 → 導出 JSON 數據包 → 更新／熱匯入至 Ngobrol App 複習。
- **高頻易錯＆拼字追蹤清單（v4.0）**：
  - `banget` 永遠放動詞／形容詞正後面（`Aku suka banget rendang!`，不可放前面）vs `banyak`（數量多放名詞前）
  - `Tapi`（可是，轉折）vs `Jadi`（所以，結果）
  - `bisa`（能力／做法可行）vs `boleh`（規定／禮貌允許），熱情邀約加 `yuk!`
  - 動詞 `Kamu kerja apa?`（標準 `bekerja`，無第一個 r）vs 名詞 `Kerjaan / Pekerjaan kamu apa?`
  - `ke` 只接地點不接動詞（`ke Taichung`、`pergi belanja` 不是 `ke belanja`）；名詞永遠在前（`masakan Indonesia`）；`bareng` / `bersama` 二選一；`main ke` 語序
  - `adalah`（是）vs `aja`（就好）；`lain kali`（下次）不是 `lain lagi`
  - `ajarin`（教）vs `pelajari / belajar`（學）
  - 對長輩禮貌：`Bu / Ibu / Mbah` 取代 `kamu`、`Saya` 取代 `Aku`、`tidak usah` 取代 `jangan`
  - 拼字雷區：`tidak`、`nggak`、`sedikit`、`cepat`、`kabar`、`Rendang`、`kepala`、`tiga`、`bagus`、`permisi`、`Indonesia`、`sendiri`、`rumah makan`、`sekolah`、`ke`、`atau`、`kenyang`、`terima kasih`、`lagi`、`alkohol`、`belajar`、`bekerja`。

---

## 3. App 架構與不可破壞的鐵則
- **單檔 PWA 結構**：核心檔案為 `index.html` 與 `manifest.json`（離線可用、手機底部 4 鍵導覽、Web Speech API `id-ID` 發音）。
- **4 大核心工作區**：
  1. `🏠 今日學習`（今日 5 分鐘精選、微練習卡、6 大真實生活場景、可折疊完整系統單元）
  2. `📖 情境精讀`（11 篇真實生活對話、整篇連續朗讀、遮中文、點字浮動說明卡、生詞表、筆記與課後練習）
  3. `⚡ 實戰特訓`（4 大高階實戰模式：主動回憶拼字教練、聽完秒接話・對話反應、中文情境・脫口輸出（口說／打字雙模式）、詞根剝洋蔥拆解 ＋ 128 句轉盤 ＋ 16 組骨架跟讀 ＋ 100 題語感無限快刷）
  4. `🗂️ 我的字庫`（全域搜尋 ＋ 5 顆子標籤：`單字卡＆句子本`、`全部單字庫`、`文法＆詞綴實驗室`、`錯題本`、`口語＆易錯小抄`）
- **資料 100% 向下相容鐵則**：
  - **禁止更改 `STORAGE_KEY = 'indolingo_state_v1'`**，確保使用者既有進度、不熟單字（`savedFlashcards`，含 `level: 2` 超不熟）、不熟句子（`savedSentences`）、自訂單字（`customVocab`）與自訂分類（`customCategories`）永遠不會遺失。
  - **同步碼相容**：`decodeSyncPayload` 必須同時接受 `NGOBROL:`、`INDOLINGO:` 前綴與原始 JSON。
- **已確認的產品設計決定（不可回退）**：
  - **不要加回「💬 聊天練習」分頁**（使用者已明確要求移除；保留 `.chat-word` 與 `.word-inspector` CSS 供情境精讀使用）。
  - **選擇題作答前不可洩漏答案**：含中文的 `.opt-sub` 在作答前必須隱藏，檢查答案後才顯示。
  - **單字與句子分類分離**：`ibu / mama` 等含斜槓 `/` 的並列單字不可誤判為句子。
  - **單字庫搜尋新增條**：只要搜尋字無「完全符合」項目，即使有部分模糊命中（如搜 `ini` 命中 `di sini`），頂部仍須顯示「立即檢索並新增」藍色提示條。
  - **數據包熱匯入**：設定內的 `importLearningDataPack()` 支援直接貼上 `indonesian_learning_data.json`（自動去重匯入 `vocabulary`、`practiced_sentences`、`quiz_bank`）。

---

## 4. 維護與自動部署流程
- **線上網址**：https://papaya-entremet-28e14e.netlify.app
- 本專案存放於 Mac 本機常駐資料夾（`~/Documents/ngobrol-app`），並串接 **GitHub → Netlify 自動部署**。
- 每次修改 `index.html` 或 `manifest.json` 完成後：
  1. 檢查語法與繁體中文（零簡體字）。
  2. 執行 `git add -A && git commit -m "..." && git push`，Netlify 將在 10 秒內自動部署更新到網頁與手機 PWA，無須手動拖拉。
