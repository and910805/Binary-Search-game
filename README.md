# 二分搜尋教學｜把每一次猜測畫在數線上

如果目標在 1 到 100 之間，猜 50 得到「太小」的提示，下一次還需要考慮 50 嗎？這個互動教材讓學生逐步移動左右界，觀察每次比較排除了哪些數字。

[閱讀二分搜尋實作](src/components/BinarySearchDemo.tsx) · [另一份猜數字遊戲](https://github.com/and910805/guess-number-game)

## 課堂示例

假設答案是 73。每次取中點，遇到小數就向下取整。

| 候選範圍 | 猜測 | 提示 | 下一輪候選範圍 |
| --- | ---: | --- | --- |
| 1–100 | 50 | 太小 | 51–100 |
| 51–100 | 75 | 太大 | 51–74 |
| 51–74 | 62 | 太小 | 63–74 |
| 63–74 | 68 | 太小 | 69–74 |
| 69–74 | 71 | 太小 | 72–74 |
| 72–74 | 73 | 命中 | 結束 |

遊戲會隨機出題，表格用固定答案示範推理方式。選擇手動前進，請學生在更新數線前預測下一次的中點，再用自動播放回顧過程。

可選上限為 100、1,000 與 10,000。本儲存庫的開發分支是 `mainer`。

## 本機開發

使用 Node.js 和 npm，在儲存庫根目錄執行以下指令。

```sh
npm ci
npm run dev
```

開啟 Vite 在終端機列出的網址。執行 `npm run build` 可產生 `dist/`，再以 `npm run preview` 檢查建置結果。維護者要發佈時才使用 `npm run deploy`，這個指令會把已建置的 `dist/` 推到 `gh-pages` 分支。

## 程式導覽

| 檔案 | 用途 |
| --- | --- |
| [App.tsx](src/App.tsx) | 切換數字範圍與遊戲畫面 |
| [RandomGuessGame.tsx](src/components/RandomGuessGame.tsx) | 處理玩家的猜測 |
| [BinarySearchDemo.tsx](src/components/BinarySearchDemo.tsx) | 計算搜尋步驟與播放進度 |
| [NumberLine.tsx](src/components/NumberLine.tsx) | 在數線上標示左右界與中點 |

React · TypeScript · Vite · Tailwind CSS

## 授權

MIT © 2025 [Kuanlin](https://github.com/and910805)
