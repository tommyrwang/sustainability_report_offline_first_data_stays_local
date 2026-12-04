# 法規檢索比對報告　2026-12-04 18:00

## ⚠️ 偵測到 4 項來源頁面變動

> 以下來源頁面內容自上次檢查後有變動，**請人工確認是否涉及系統需更新的實質法規異動**，
> 確認後再手動調整程式（app.js 合規項目、templates.js 範本、references.js 版本日期）。

### 金管會 IFRS 永續揭露準則接軌藍圖
- 主管機關：金管會證期局
- 目前系統基準版本：2023-08-17 發布；三階段 2026/2027/2028
- 來源：https://www.fsc.gov.tw/ch/home.jsp?id=96&parentpath=0,2
- 命中關鍵字：藍圖, 階段
- 備註：直接採用 ISSB 準則；2027 起逐號評估認可

### 金管會 IFRS 永續揭露準則問答集
- 主管機關：金管會
- 目前系統基準版本：2026-04-14
- 來源：https://www.fsc.gov.tw/ch/home.jsp?id=131&parentpath=0,2
- 命中關鍵字：問答集, Q&A
- 備註：2026.4.14 版共同構成官方指引，系統應追蹤改版

### 上市/上櫃公司編製與申報永續報告書作業辦法
- 主管機關：TWSE / TPEx
- 目前系統基準版本：2026-05-18 修訂
- 來源：https://twse-regulation.twse.com.tw/tw/law/DAT0201.aspx

### 碳費收費辦法／碳費費率
- 主管機關：環境部
- 目前系統基準版本：2025 開徵；費率依環境部公告
- 來源：https://www.moenv.gov.tw/
- 命中關鍵字：碳費
- 備註：2.5 萬公噸以上排放大戶適用；費率調整需追蹤

### 建議人工檢查的程式位置
- `app.js` → `runCompliance()` 的 `items` 陣列（法規條號與檢核邏輯）
- `templates.js` → 各章節範本中引用的時程與條號
- `references.js` → `References` 清單的版本日期
- `.regwatch/baseline.json` → 確認後更新對應來源的 `current_version`

## 🔌 3 項來源無法連線（僅供參考，非變動）
- 公開發行公司年報應行記載事項準則（永續資訊專章）：https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=G0400045
- 溫室氣體排放量盤查登錄及查驗管理辦法：https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=O0020102
- 氣候變遷因應法：https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=O0020098
