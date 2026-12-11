# 美國數據公布日曆（GitHub Pages）

公開月曆：美國重要經濟數據與 24 家重要公司財報，全部換算為台灣時間，★ 為重磅數據，財報標明盤前／盤後與預估。

## 檔案
- `index.html`：月曆頁面（星期欄、全部／經濟數據／公司財報篩選、上下月切換）
- `data.json`：日程資料，`date`/`time` 為台灣時間；每月更新只改這個檔
- `build.py`：由內建清單重新產生 `data.json`（含筆數檢查）

## 部署（GitHub Pages）
1. 建立公開 repo（建議名稱 `us-data-calendar`），把 `index.html` 與 `data.json` 放到 repo 根目錄（`main` 分支）。
2. Repo → Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`。
3. 網址為 `https://<帳號>.github.io/us-data-calendar/`。

## 每月更新
每月 1 日檢查官方經濟數據日程（BLS、BEA、普查局、聯準會、ISM 等）與 24 家公司財報日，更新 `data.json` 後推上 repo，GitHub Pages 會自動重新部署。未經公司確認的財報日標 `estimated: true`。
