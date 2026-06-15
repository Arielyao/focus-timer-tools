# Focus Timer 專注計時工具

一個單一 HTML 檔案的番茄鐘計時器，不需安裝、不需伺服器，直接用瀏覽器開啟即可使用。

## 功能

- 專注時間：30 / 40 / 50 / 60 分鐘（可選）
- 休息時間：5 / 10 / 15 分鐘（可選）
- 背景執行：切換分頁後計時不中斷，回來時自動補齊
- 瀏覽器通知：專注/休息結束時推播提醒（需允許通知）
- 音效提示：Web Audio 合成音效，不依賴音效檔
- 小伙伴區塊：可上傳自己的圖片作為計時陪伴角色
- 背景顏色：8 種預設主題色 + 自訂色票
- 打氣小語：啟動、堅持到底、休息充電三個階段各有不同提示
- RWD：支援手機、平板、桌機

## 使用方式

### 直接開啟（本機）

下載 `focus-timer.html`，用瀏覽器開啟即可。

### 線上版

[https://arielyao.github.io/focus-timer-tools/focus-timer.html](https://arielyao.github.io/focus-timer-tools/focus-timer.html)

## 注意事項

- 通知功能需要 HTTPS 環境（GitHub Pages 已支援）
- 音效在部分瀏覽器需要先點擊頁面才會播放（瀏覽器安全限制）
- 建議使用 Chrome / Edge / Firefox 最新版

## 技術

純 HTML + CSS + JavaScript，零依賴，零建置步驟。

- 計時核心：`Date.now()` 基底，免疫分頁節流
- 進度環：SVG `stroke-dashoffset` 動畫
- 通知：Web Notifications API
- 音效：Web Audio API（OscillatorNode + GainNode）
- 圖片上傳：FileReader API → base64
- 字體：Google Fonts（Nunito + DM Mono）
