# 每日精力／狀態記錄（純網頁版）

一個不需要後端、不需要安裝的單頁網頁工具，適合每日記錄睡眠、步數、心情與精力狀態，之後匯出 CSV 放入 Jupyter Notebook 使用。

## 功能

- 每日表單記錄（可覆蓋同一天）
- **可自行新增 / 刪除欄位**
- 資料存在瀏覽器 localStorage
- 一鍵下載 CSV（含 BOM，Excel 可直接開）
- 可刪除單筆記錄或清空全部
- 手機與電腦皆可用

## 預設欄位

- 日期
- 睡眠時間_小時
- 全日步數
- 半夜有冇起身（0/1）
- 兼職時長_小時
- 社交媒體時間_小時
- 有特別活動（0/1）
- 精力狀態（1–10）
- 備註

## 放到 GitHub Pages

1. 在 GitHub 建立新 repository（例如 `daily-energy-logger`）
2. 把 `index.html` 和 `README.md` 上傳到該 repository
3. 進入 repository → **Settings** → **Pages**
4. Source 選擇 `Deploy from a branch` → Branch 選 `main` → 資料夾選 `/ (root)`
5. 儲存後等 1–2 分鐘，會得到網址：
   `https://你的帳號.github.io/daily-energy-logger/`

之後用手機瀏覽器打開這個網址，可以「加到主畫面」當 App 使用。

## 注意事項

- 資料只存在目前瀏覽器，換裝置或清除網站資料會消失
- **請定期按「下載 CSV」備份**
- 下載的 CSV 可直接用 `pd.read_csv()` 讀進 Notebook

## 本地預覽

直接用瀏覽器打開 `index.html` 即可，或用任何靜態伺服器。
