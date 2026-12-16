# Kotonoha Android 1.2.0-rc.1

本目錄是可選原生專案。保留 tw.kotonoha.mobile、原簽章設定、GitHub Actions 手動建置流程、MediaSession 權限與正式網站信任限制。來源是 4bf97df 的原生專案，省略不參與 Android 建置的根目錄 v0.6 網頁殘檔。無須刪除既有遠端檔案。

本次調整 MainActivity.java 和 app/build.gradle。versionCode 16。手機同時有一般歌名和不同顯示歌名時，提供 titleHints。控制端和回報端使用相同的文字長度處理。沒有新增通知讀取範圍，仍只支援 YouTube Music。

通過本機 Java 17 目標編譯、D8、資源編譯與連結、未簽章 APK 封裝驗證。沒有執行遠端 workflow，沒有用真實簽章、實機或正式帳號。兩項既有系統列顏色設定出現 API 35 棄用警告。

目前殼仍指向既有 Pages。即使編譯原生殼，也不會把本機候選網頁自動載入 App。若日後測試，請使用隔離裝置或測試用殼，保留既有裝置本機資料與原簽章。請勿為了測試先卸載。
