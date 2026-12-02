# 安東道場｜3D 互動立體繪本

此 repository 保存 ChatGPT Sites 公開版的靜態網站檔案，並透過 GitHub Pages 發布。

**網站網址：** https://v501043-ui.github.io/andong-3d-storybook/

## 內容

- 三本互動繪本：初聞大道、五一出海、道傳台灣
- 3D 場景、故事模型與音效由頁面程式即時產生
- 不使用資料庫、伺服器端程式或 ChatGPT Sites API
- `.nojekyll` 讓 GitHub Pages 直接提供網站檔案

## 外部程式庫

頁面從 jsDelivr 載入 GSAP 3.13.0 與 Three.js 0.186.0。訪客的瀏覽器需要能連上該 CDN，3D 場景才能載入。

## 更新與發布

將新的網站檔案更新至 `main` 分支根目錄後，GitHub Pages 會自動重新發布。設定位置：**Settings → Pages**，來源為 **Deploy from a branch**、分支 `main`、資料夾 `/ (root)`。

發布後請用電腦和手機確認三本書、翻頁互動、音樂開關及 3D 場景。原 ChatGPT Sites 網址先保留，待新版確認正常後再決定是否停用。

GitHub Free 的 Pages 需從公開 repository 發布，因此 repository 內的網站檔案也會公開。
