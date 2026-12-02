# 安東道場｜3D 互動立體繪本

此資料夾是將 ChatGPT Sites 上的公開版本整理成 GitHub Pages 可部署格式的草稿。

## 內容

- 三本互動繪本：初聞大道、五一出海、道傳台灣
- 3D 場景、故事模型與音效由頁面程式即時產生
- 不使用資料庫、伺服器端程式或 ChatGPT Sites API
- `.nojekyll` 讓 GitHub Pages 直接提供網站檔案

## 外部程式庫

頁面目前會從 jsDelivr 載入 GSAP 3.13.0 與 Three.js 0.186.0。訪客瀏覽器需要能連上該 CDN，3D 場景才能載入。若未來希望完全不依賴 CDN，需要把這兩個程式庫一併放進 repository，再調整 HTML 的載入路徑。

## 發布到 GitHub Pages

1. 在 GitHub 建立名為 `andong-3d-storybook` 的 repository。
2. 將本資料夾內的 `index.html`、`.nojekyll`、`README.md` 放在 repository 根目錄。
3. 到 **Settings → Pages**，選擇 **Deploy from a branch**，分支選 `main`，資料夾選 `/ (root)`，再儲存。
4. 等待 GitHub Pages 發布，網址會是 `https://<GitHub帳號>.github.io/andong-3d-storybook/`。
5. 用電腦與手機各開一次，確認三本書、翻頁互動、音樂開關及 3D 場景都能正常載入。確認完成前，先保留原本的 ChatGPT Sites 網址。

GitHub Pages Free 需要從公開 repository 發布；repository 內容與網站檔案都會公開。
