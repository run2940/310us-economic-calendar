# 310_台美重大事件公佈日曆（GitHub Pages）

公開月曆：https://run2940.github.io/310us-economic-calendar/

美國重要經濟數據、57 家重要公司財報、台灣事件（央行理監事會、國安基金、台指期結算）與美股四巫日，全部以台灣時間顯示，★ 為重磅項目，財報標明盤前／盤後與預估。頁面右上角顯示最後更新日、最後檢查日與下次預計更新日，頁尾附免責聲明；所有日期與時間請以各發布機構與公司 IR 官網公告為準。

## 檔案
- `index.html`：月曆頁面（星期欄、全部／經濟數據／公司財報／台灣事件／美股事件篩選、上下月切換、即時倒數、分享預覽資訊）
- `data.json`：日程資料，`date`/`time` 為台灣時間；每月更新只改這個檔
- `build.py`：由內建清單重新產生 `data.json`（含筆數檢查）

## 部署（GitHub Pages）
Repo → Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`。

## 每月更新
每月 1 日檢查官方經濟數據日程（BLS、BEA、普查局、聯準會、ISM 等）、57 家公司財報日、台灣事件（央行、國安基金、台指期結算）與美股四巫日；`kind` 可用 `econ`／`earn`／`taiwan`／`market`，不可在每月重寫時遺漏台灣與美股事件，更新 `data.json`（含 `updated_at` 與 `checked_at`）後推上 repo，GitHub Pages 會自動重新部署。未經公司確認的財報日標 `estimated: true`。
