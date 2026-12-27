# 大撒幣 · 中國對外援助與減債全紀錄（live404）

> 2000 年起中國對外無償援助、技術援助、獎學金培訓與債務減免的逐筆公開帳本，另設「隱形輸血」高價能源長約獨立分頁與每日自動抓取的最新動態。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Static Site](https://img.shields.io/badge/site-static%20HTML%2BJSON-informational)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-mk5888.github.io%2Flive404-2ea44f)

| 項目 | 網址 |
| --- | --- |
| 線上主站（canonical） | https://live404.eu.cc/ |
| GitHub Pages 鏡像 | https://mk5888.github.io/live404/ |
| 原始碼倉庫 | https://github.com/mk5888/live404 |

## 專案定位

「大撒幣」把中國對外「不用還的錢」逐筆攤開：無償援助（含人道救災）、技術援助、獎學金／培訓，以及直接一筆勾銷的債務減免。貸款、展期與改利率的重組要還，已全部剔除，不屬於本站口徑。另以獨立分頁「隱形輸血」收錄高於市場價或附帶巨額預付款的長期能源採購合約——該分頁**不計入**「總承諾額（無償＋免債）」的 US$525 億。

本站是純靜態網站（單一 `index.html` 內嵌 CSS/JS + JSON 資料），沒有後端、沒有追蹤腳本，可直接自架或部署到任何靜態主機。GitHub Pages 版本由洛杉磯 VPS 自動同步，所有資源路徑已改為相對路徑，於子路徑（`/live404/`）下即可完整運作。

## 核心功能

- **總覽 KPI**：總承諾額（無償＋免債）、項目數、國家／地區數、無償援助與債務減免金額。
- **年度堆疊柱狀圖**：2000–2026 各年承諾額，按資金類型分色。
- **排行榜**：受援國前 15、地區、類型；點擊即可帶入篩選。
- **逐筆帳本**：19,530 筆紀錄，可按關鍵字、受援國、地區、類型、資金性質、領域、年份、狀態篩選，支援排序與分頁。
- **最新動態**：自動抓取中英文新聞的中國援助／捐贈／免債報導（每日兩次）。
- **隱形輸血**：8 筆高價能源長約／預付款（2007–2014，六國），每筆附比較與來源。
- **深淺色主題**：跟隨系統，亦可用右上角按鈕手動切換。

## 資料概況（快照：2026-12-27 UTC）

| 指標 | 數值 |
| --- | --- |
| 逐筆紀錄（`gcdf.json` → `rows`） | **19,530** 筆 |
| 年份範圍 | 2000–2026 |
| 國家／地區 | 191 個國家 + 區域性條目（`R:…`） |
| 無償援助 | 16,017 筆 |
| 技術援助 | 1,896 筆 |
| 獎學金／培訓 | 1,422 筆 |
| 債務減免 | 195 筆 |
| 可加總紀錄（`agg = 1`） | 17,834 筆，承諾額合計 **US$52,542,833,994（約 525.4 億美元）** |
| 最新動態（`news.json`） | 260 筆（援助 165、人道援助 80、債務減免 15），更新於 2026-12-27 12:18 UTC |
| 隱形輸血（`energy.json`） | 8 筆，更新於 2026-12-24 |

> 金額為承諾額（名目美元）。「只看可加總紀錄」依 AidData 的 `agg` 標記，排除不宜直接相加的重複或框架性項目。

## 資料檔案與欄位

| 檔案 | 說明 | 大小 |
| --- | --- | --- |
| `index.html` | 完整前端（CSS/JS 內嵌），直接開啟即可使用 | ~23 KB |
| `gcdf.json` | 援助主資料集 | ~6.6 MB |
| `news.json` | 自動抓取的最新動態 | ~112 KB |
| `energy.json` | 「隱形輸血」高價能源長約 | ~20 KB |
| `favicon.svg`、`logo.svg`、`apple-touch-icon.png` | 站點圖示 | — |

### `gcdf.json`

```json
{
  "cols": ["id", "year", "iso", "region", "type", "class", "sector", "title", "usd", "usd23", "status", "agency", "src", "agg"],
  "countries": { "AFG": ["阿富汗", "Afghanistan"] },
  "rows": [ [103719, 2023, "AFG", "亞洲", "無償援助", "官方發展援助", "Emergency Response", "…", 4237022, 4237022, "已完成", "Unspecified Chinese Government Institution", "http://…", 1] ]
}
```

`rows` 每列為依 `cols` 順序排列的陣列：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | int | AidData 紀錄編號（2024 年起的新條目以 `N` 開頭字串表示） |
| `year` | int | 承諾年份 |
| `iso` | string | ISO3 受援國代碼；區域性條目以 `R:` 開頭 |
| `region` | string | 受援地區（中文） |
| `type` | string | 資金類型：無償援助／技術援助／獎學金／培訓／債務減免 |
| `class` | string | 資金性質：官方發展援助（ODA）／其他官方資金（OOF）／高收入國家融資（OFIC） |
| `sector` | string | 領域（AidData sector） |
| `title` | string | 項目名稱（原文） |
| `usd` | number | 承諾金額（名目美元） |
| `usd23` | number | 承諾金額（2023 年美元，AidData 平減值） |
| `status` | string | 狀態：已完成／已承諾／實施中／已表態／已取消 |
| `agency` | string | 執行機構 |
| `src` | string | 原始出處連結 |
| `agg` | 0/1 | 是否可納入總額加總（1 = 可加總） |

`countries` 為 ISO3（或 `R:…` 區域代碼）對應 `[中文名, English name]`。

### `news.json`

```json
{ "updated": "2026-12-27 12:18 UTC",
  "items": [ { "date": "2026-12-26", "title": "…", "source": "柬華日報", "link": "https://…", "lang": "zh", "tag": "援助" } ] }
```

`tag` 分三類：`援助`、`人道援助`、`債務減免`。`link` 多為 Google News 轉址連結。

### `energy.json`

```json
{ "title": "隱形輸血｜高價能源長約", "note": "獨立口徑…", "updated": "2026-12-24",
  "items": [ { "id": "turkmenistan-2007", "year": 2007, "period": "…", "country": "土庫曼", "commodity": "天然氣",
               "title": "…", "scale": "…", "contrast": "…", "summary": "…", "sources": [ { "name": "…", "url": "…" } ] } ] }
```

## 資料來源與口徑

- **2000–2023 年**：AidData《China's Global Loans and Grants Dataset（CLG-Global）, Version 1.0》（William & Mary，2025 年 11 月）。本表收錄其中不用還的無償援助、技術援助、獎學金培訓與債務減免，每筆附原始出處。
- **2024 年至今**：依中國外交部、商務部、國際發展合作署、駐外使館、新華社及受援國政府等公開報導逐筆整理，編號以 `N` 開頭，金額按當年匯率折算美元，僅供參考。
- **最新動態**：每日自動抓取 Google 新聞中英文 RSS，以關鍵詞與排除規則篩選，**未經人工核實**。
- **隱形輸血**：按公開報導、海關數據與研究逐筆整理，每筆附可點擊來源；**獨立口徑，不計入 525 億美元總額**，亦不屬 AidData 援助帳目。
- 中國沒有公布完整的官方援助帳目，本表是公開資料的最佳估計。

引用建議：

> Parks, B. C. et al. 2025. *Chasing China*. AidData at William & Mary（CLG-Global 1.0）.

## 自動更新機制

| 工作 | 排程（伺服器時區 America/New_York） | 說明 |
| --- | --- | --- |
| 新聞抓取 | `17 7,19 * * *` | `/opt/aidledger/news.py` → `news.json` |
| GitHub 鏡像同步 | 每 2 小時 | 自動同步任務從公開主站抓取最新靜態檔（剝除 Cloudflare beacon、改相對路徑），有變更才 commit & push 到 `main` |

- 資料的唯一來源是洛杉磯 VPS 上的原始站點；本倉庫是其**鏡像快照**，請勿直接在本倉庫提交自動生成檔案，變更會在下次同步時被覆蓋。
- 同步腳本只提交公開靜態檔案（不包含備份與後端腳本），並把 HTML 內以 `/` 開頭的資源路徑改寫為相對路徑，以相容 GitHub Pages 的子路徑網址。
- GitHub Pages 在每次 push 後自動重新建置（通常數十秒至一兩分鐘）。
- 發現錯漏或資料問題，歡迎直接在 [Issues](https://github.com/mk5888/live404/issues) 回報。

## 免責聲明

本站內容整理自 AidData 等公開資料、官方通報及媒體報導，僅作資料索引與公共討論之用，不構成法律意見或事實認定；金額與項目以原始來源為準。自動抓取的新聞不代表本站立場。如有錯漏，歡迎指正。

## 授權

- 本站之資料整理、編纂與前端程式碼以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權釋出，歡迎註明出處後引用、轉載與研究使用。
- 個別原始資料與新聞報導著作權歸原權利人（AidData、各媒體）所有，本站僅收錄標題、連結與摘要性整理。

## 404 系列

| 站點 | 主站 | GitHub Pages |
| --- | --- | --- |
| 大撒幣（本專案） | https://live404.eu.cc/ | https://mk5888.github.io/live404/ |
| 拉清單 | https://404live.eu.cc/ | https://mk5888.github.io/404live/ |
| 食安404 | https://food404.eu.cc/ | https://mk5888.github.io/food404/ |
| 記憶404 | https://memorie.eu.cc/ | https://mk5888.github.io/memorie/ |

---

## English Overview

**live404 — China's Foreign Aid & Debt Relief Ledger.** A static, single-page data site documenting China's grant aid, technical assistance, scholarships/training, and debt forgiveness from 2000 to 2026. Data is compiled row-by-row from AidData's China's Global Loans and Grants Dataset v1.0 (2000–2023) and public official/media reports (2024 onward), with a separate tab for long-term energy contracts that are *not* part of the US$52.5 billion aid total. A daily Google News crawler feeds the "latest news" list (unverified). The GitHub Pages copy is auto-synced from the origin VPS every two hours. Data compilation and site code are licensed CC BY 4.0; source articles remain © their publishers.
