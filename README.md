# 溫度監測：互動網頁 Demo

此公開儲存庫只包含虛構資料的網頁展示。正式專案維持私人；這裡不包含正式後端、主機設定、金鑰、資料庫或任何真實醫院資料。

- [直接開啟：樹莓派溫度監測](https://wenweichiu.github.io/temperature-monitoring-demo/)
- [直接開啟：200 台設備集中管理](https://wenweichiu.github.io/temperature-monitoring-demo/remote.html)
- [下載免安裝離線 ZIP](https://wenweichiu.github.io/temperature-monitoring-demo/temperature-monitoring-web-demo.zip)
- [ZIP SHA256 校驗檔](https://wenweichiu.github.io/temperature-monitoring-demo/temperature-monitoring-web-demo.zip.sha256)

## 展示登入

- 帳號：`demo-admin`
- 密碼：`DemoOnly-Temperature-2026`

此登入只模擬前端管理員操作，不是正式的權限防護。請勿輸入真實的帳密、醫院名稱、電話或其他個人資料。

## 可以操作的內容

- 切換綜合異常、全部正常、高溫、低溫及感測器故障。
- 設定醫院與放置地點、最多八支溫針的啟停、警報上下限、校正偏移、多位中文聯絡人與通知間隔。
- 查看模擬歷史曲線、事件紀錄與 CSV，快轉 15 分鐘查看模擬通知。
- 瀏覽 200 台虛構設備的集中管理總覽、醫院與設備搜尋、溫針明細及原始紀錄畫面。

所有應用資料均在瀏覽器內模擬，不連接 PT100、GPIO、USB、SIM、MQTT、PostgreSQL 或 ClickHouse，也不發送簡訊。設定保存在目前瀏覽器的網站儲存空間；「重設展示」只清除此展示設定。歷史及事件在重新整理後重新產生，帳號表單不保存輸入的密碼，也不會建立真正帳號。

GitHub Pages 會依 GitHub 的網站服務政策處理一般網站存取紀錄；本展示程式沒有分析追蹤碼或遠端 API。

## 離線使用

下載 ZIP 並解壓後，雙擊 `index.html`，或開啟 `remote.html`。不需要安裝 Node.js、樹莓派或資料庫。若瀏覽器禁止儲存空間，展示將使用本次開啟的記憶體；`file://` 下兩頁是否共享儲存資料取決於瀏覽器。

儲存庫只發布 `index.html`、`remote.html`、本說明、`.nojekyll`、離線 ZIP 與其 SHA256 檔案。
