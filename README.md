# 白色聖誕・溫暖旅程｜北海道家庭旅遊網站

旅遊團號：`CTS05IT26D22K01`  
旅遊日期：2026-12-22 至 2026-12-26  
網站：<https://chiraytsai.github.io/cr-travel/>

## 目前版本

**V1.5.1｜聖誕插畫、每日天氣及交通估算**

以「白色聖誕・溫暖旅程」為視覺主題，採奶油白、聖誕紅、松針綠與暖金色；首頁使用 SVG 暖光雪景插畫，搭配簡潔的旅遊卡片。

## 五個主選單

1. **今日**：旅行倒數、當日重點、行程與工具捷徑。
2. **行程**：五天路線、景點故事、自由活動標示與 Google Maps；已為 22 個行程項目新增 46 段歷史、文化與地理補充說明，每項附官方資料來源連結。
3. **工具**：日圓／台幣雙向換算、Google 翻譯捷徑、六句日語放大卡片、行程城市天氣查詢、日本與台灣時間對照、飯店日文地址卡（待確認）。
4. **清單**：行前待辦，使用瀏覽器本機儲存，不跨裝置同步。
5. **資訊**：航班、行李、飯店與領隊待確認事項、緊急資訊。已移除重複的日語小卡，日語集中於「工具」。

## 已移除功能

- 已將原「購物」分頁改名為「工具」。
- 已移除購物紀錄、購物總額、消費統計與伴手禮想買清單的畫面及程式。
- 網站不使用 Google Sheets、Apps Script、Firebase 或其他雲端資料庫，也不要求 Google 帳號登入。
- 已移除先前 GitHub 專案內的 Apps Script 原始碼及部署教學。
- 原瀏覽器的舊版購物紀錄仍可能存在於舊的 localStorage 項目中，但**新版不讀取、不顯示、不上傳，亦不主動刪除**；行前清單和匯率偏好可沿用舊版紀錄。

## 景點歷史與文化補充

五天行程保留旅行社原始路線與景點狀態；每個景點的「景點故事・歷史文化」可展開閱讀。補充內容涵蓋函館開港與幕末、五稜郭星形要塞與箱館戰爭、昭和新山形成及三松正夫的觀測、小樽運河的都市保存、北海道神宮與阿伊努文化等。每篇皆提供可查證的地方政府、日本觀光局或北海道官方觀光網站延伸閱讀連結。

**景點歷史介紹不代表旅行社額外安排參觀。** 小樽運河仍僅途經、五稜郭不含上塔；自由活動與天候限制照原行程標示。

## 網站運作與限制

- GitHub Pages 靜態網站部署於 `main` 分支根目錄。
- 換匯參考匯率透過 [Frankfurter API](https://frankfurter.dev/) 取得，並非即時成交匯率，讀取失敗可自行輸入。
- 翻譯使用 Google 翻譯外部網站；天氣按鈕開啟外部查詢，日本氣象廳為官方預報入口。即時翻譯或即時天氣需連線；日語句卡是本網站的靜態內容。
- 日台時間以裝置時鐘及 `Intl.DateTimeFormat` 計算，日本比台灣快一小時。
- 行前清單與手動匯率設定僅儲存於**目前裝置的目前瀏覽器**；清除網站資料、使用無痕視窗或換手機可能造成紀錄遺失。
- 飯店、領隊及集合資訊未獲正式通知前維持「待確認」，不填入未經確認的資訊。
- 函館聖誕嘉年華、洞爺湖燈光隧道及札幌聖誕市集為自由活動選項，非旅行社保證景點。小樽運河為行程途經，非保證下車。
- 之前建立的 Google 試算表及已部署的 Apps Script 不受 GitHub 修改影響；**如不再使用公開 Apps Script，仍須由其擁有者自行至 Apps Script 後台封存部署**。

## 修改與驗證

修改檔案：`index.html`、`app.js`、`styles.css`、`PROJECT_SPEC.md`。

已以程式靜態檢查 JavaScript 語法、HTML ID 對照、五分頁對應與舊購物程式殘留；手機瀏覽器視覺與外部服務操作仍應實際測試。

詳見 [PROJECT_SPEC.md](PROJECT_SPEC.md)。

## V1.4（2026-12-12）

參照美西 V1.6 重新整理北海道版：今日出發前隱藏準備卡，保留倒數與旅途中今日行程；六個捷徑、購物主分頁八個參考點（不記錄支出）、每日及集中天氣查詢、折扣／消費稅／退稅試算結果以台幣顯示、版本及離線管理。日本 2026-11-01 起採退款制，10%/8% 稅率依日本國稅廳及海關：https://www.customs.go.jp/kaigairyoko/taxrefund.htm 、https://www.nta.go.jp/taxes/shiraberu/taxanswer/shohi/6303.htm 。保留五天原始行程與 46 段歷史內容；每日路線按原順序，未取得可靠車程不填估計值；天氣使用外部官方／地點查詢，未宣稱當日即時預報。清單介面取消但既有 localStorage 未刪除。離線快取採 cr-travel 專屬範圍，不動美西網站。保留原 SVG 插畫，不新增外部圖片。公開部署及 iPhone 實測尚待驗證。前文 V1.3 內容為歷史版本。

## V1.5（2026-12-12）

首頁與小樽卡片採公有領域小樽冬季實拍，來源 https://commons.wikimedia.org/wiki/File:Otaru_Snow_Story_03.jpg ，作者 逃亡者，2023-12-16，經目視無可見人物；640×460 WebP 約 33 KiB，存入本站並快取。Open-Meteo 16 日預報 https://open-meteo.com/en/docs ，CC BY 4.0 標示，每地點 30 分鐘快取；每日與資訊總覽按日本日期顯示高低溫、天氣碼、最高降水機率、雨與陣雨合計、降雪量，當日另顯示目前模型氣溫。失敗保留時間標示，不編造數字。五天路線逐段距離、冬季時間區間，未確認免稅店與飯店不填精確值；原 22 個景點與 46 段歷史不改。參考：https://hokkaido-campingcar.jp/en/hokkaido-winter-model-course-by-car-en/ 、https://www.rome2rio.com/s/Noboribetsu-Station/Hakodate 、https://www.japan.travel/en/spot/1902/ 、https://www.rome2rio.com/s/Gory%C5%8Dkaku/%C5%8Cnuma-Quasi-National-Park 、https://hokkaido-campingcar.jp/en/hokkaido-drive-route-en/ 、https://www.japan-guide.com/e/e6728.html 、https://www.rome2rio.com/s/Toya-Lake/Otaru 、https://otaru-geihinkan.com/otaru-kanko/en/access-to-otaru/ 、https://www.rome2rio.com/s/New-Chitose-Airport-CTS/Hokkaid%C5%8D-Shrine 。其餘短途為區域粗估，冬季時間另保留緩衝，非導航查詢或旅行社承諾。離線版本 v150。外部預報與手機實際操作仍待驗證。

## V1.5.1

恢復首頁原有聖誕 SVG 插畫，移除小樽景點照片、現行 WebP 資產及一次性圖片匯入工作流程，取消每日天氣與天氣總覽重複說明；Open-Meteo 授權及來源集中於資訊頁的可展開「天氣資料來源」。保留原本天氣數值、路線、工具及離線功能。快取升級 v151，不重寫 Git 歷史。

## V1.5.2（2026-12-14）正式旅遊資料

依使用者提供的五福新版 14 頁 PDF：確認 12/22 05:30 高雄小港國際航站 3 樓虎航團體櫃台、原有 IT260/IT261 航班不變、四晚飯店及每日餐食。資訊頁與每日行程共用飯店資料，飯店公開地址、電話、官網與地圖捷徑。函館飯店地址以官方頁補足城市名：https://shiosai-tei.com/access/ 。札幌官網採 https://origin.tokyuhotels.co.jp/sapporo-e/ 。領隊姓名、私人電話及原 PDF 不寫入公開 repo；其餘餐飲資訊僅摘要。行李額度保留原資料並標註新版未確認。路線補住宿點，未知車程不猜填。離線快取 v152，北海道專屬，其他功能不變。
