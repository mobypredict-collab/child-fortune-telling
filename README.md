# 子女運勢斷卦 APP

依據傳統六爻納甲與節氣曆法運算的子女運勢斷卦工具，支援手機 PWA（Progressive Web App）安裝與全螢幕離線使用。

- **製作者**：[丸島記事](https://wandown.blogspot.com)
- **網站**：https://wandown.blogspot.com

## 功能特色

1. **先選起卦日期**：自動換算節氣月建、日柱與旬空。
2. **自訂觀察區間**：支援「即時當下」及「未來 7 / 30 / 60 / 90 天」趨勢曲線與沖剋節點提醒。
3. **雙軸評估與六爻排盤**：
   - **軸一**：子女運勢（子孫用神）
   - **軸二**：外在環境（應爻）
4. **支援安裝為手機 APP（PWA）**：部署至 GitHub Pages 後，手機開啟網址並點選「加到主畫面」或「安裝應用程式」，即可像原生 APP 一樣獨立開啟與離線運作。

## GitHub Pages 部署與手機安裝步驟

1. 在 GitHub 建立一個新的公開儲存庫（Repository，例如 `child-fortune-app`）。
2. 將本壓縮包解壓縮後的所有檔案（`index.html`、`manifest.json`、`sw.js`、`icon.svg`、`README.md`）上傳至儲存庫根目錄。
3. 進入儲存庫的 **Settings → Pages**，在 **Build and deployment** 的 Branch 選擇 `main`（資料夾選 `/ (root)`）並按 **Save**。
4. 等待約 1～2 分鐘取得 `https://<你的帳號>.github.io/child-fortune-app/` 網址。
5. 用手機瀏覽器（iOS Safari 或 Android Chrome）開啟該網址，點選分享／選單中的 **「加到主畫面」** 或 **「安裝應用程式」**，即完成 APP 安裝。
