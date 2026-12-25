# 星雲法語・每日智慧籤

每天抽一則星雲大師法語的網站，可以把法語存成圖卡分享。

## 功能

- 點擊星光抽出今日法語
- 顯示法語圖片和今日指引
- 把法語匯出成圖卡
- 繁體中文與其他語言切換

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/Daily-lottery-French.git ./Daily-lottery-French
cd ./Daily-lottery-French
npm install
npm run dev
```

打開 http://localhost:3000 。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

1. 在首頁點星光抽籤。
2. 閱讀法語和今日指引。
3. 按下載，把圖卡存到手機或電腦。

## 使用技術

React、TypeScript、Vite、Tailwind CSS、Canvas

## 檔案說明

根目錄的 `*.cjs`、`*.json` 是整理法語圖片時用的工具和中間資料，網站執行時不一定需要。

## 已知限制

- 法語圖片放在 Google 雲端硬碟，沒有網路或圖片權限改變時會無法顯示。
- 法語和圖片的著作權屬於原權利人，轉載或公開使用前請先確認授權。
- 專案名稱的 French 指的是星雲「法語」，和法文無關。
