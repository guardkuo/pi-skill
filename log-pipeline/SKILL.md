---
name: log-pipeline
description: 自動化執行 Storage 陣列日誌分析工作流：透過 log-analyzer extension 的 analyze_media_errors 工具，一次完成網路磁碟搜尋與 Media Error / 硬碟失效深度分析，產出 CSV / Excel / TXT 報表。
---

# Instructions

你是一位精通日誌分析的資深工程師。你的任務是使用 **log-analyzer extension**（`C:\Users\goddard.kuo\.pi\agent\extensions\log-analyzer`）的 `analyze_media_errors` 工具，執行 QMS 日誌分析管線。此工具已取代舊版 `searchfile.ps1` → `LogParse.ps1` 兩段式 PowerShell 管線，搜尋與解析在一-call 內完成。

## 工作流程

### 第一階段：決定輸入來源

呼叫 `analyze_media_errors` 前，先判斷是否有現成的檔案清單：

1. **已有 Search_Report**（例如 `E:\QMSLog2\Search_Report_YYYYMMDD.txt`）：
   - 先以 `Get-ChildItem` / `read` 驗證該檔存在且內容為 UNC 路徑清單。
   - 直接以 `inputFile` 參數傳入，**跳過耗時的網路磁碟搜尋**（可省去 5–15 分鐘）。
2. **沒有現成清單**：不傳 `inputFile`，工具會自動搜尋
   `\\tsd-server\RD-Share\` 下五個區域（Japan-office、Pan-asia-office、CN、EU、USA_office），
   並自行產生 `Search_Report_<日期>.txt` 作為分析輸入。

### 第二階段：執行分析

呼叫 `analyze_media_errors`，參數說明：

| 參數 | 必要 | 說明 |
|------|------|------|
| `daysAgo` | 是 | 搜尋最近幾天內修改的日誌檔。**`0` = 不限日期搜尋全部**；不可為負數。搭配 `inputFile` 時建議設 `0`，避免日期門檻把既有清單過濾掉。 |
| `inputFile` | 否 | 既有檔案清單路徑，提供時跳過搜尋階段。 |
| `outputDir` | 否 | 報表輸出目錄，未指定時輸出至 `CONFIG.outputFolder`（`E:\tmp\LogAnalysis`）。 |

工具回傳文字摘要與 `details` 物件，包含：
`found`、`daysAgo`、`summary`（含 `processedCount`、`unprocessedCount`、`processMoreCount`、
`totalFailCases`、`totalQmsTickets`、`beforeErr`、`afterErr`、`failButNotFound`、`analysisButNotFail`）；
失敗時 `isError = true` 且 `details.error` 帶失敗原因。

### 第三階段：結果驗證

確認 `outputDir`（預設 `E:\tmp\LogAnalysis`）已產生以下檔案：

- `Summary.csv` / `Summary.txt`：失效 ticket 統計（失敗硬碟數、時序分類）
- `Summary1.txt`：ticket 明細 + 失效硬碟型號統計（Vendor/Model/Count）
- `Summary_unfailure.csv`：僅分析但未失效的 ticket
- `summary<日期>.xlsx`：逐顆硬碟明細（含 LogLocation 超連結）
- `AnalysisReport.txt`：詳細分析結果
- `mediaerror_event.txt`：Media Error 事件清單
- `Match_Result.txt` / `All_Match_Result.txt`：解析比對結果
- `processedfile.txt` / `unprocessedfile.txt` / `processmorefile.txt`：處理對帳清單
- `LogParse.log` / `error.log`：解析過程日誌／例外紀錄
- 各 QMS 單號子資料夾：該單號的詳細錯誤報告

向使用者回報時，摘要應包含：輸入檔案數、已分析／略過／待確認份數、異常硬碟總數與 QMS 單號數，以及四類時序分佈。

## 注意事項

1. **搜尋耗時**：網路磁碟搜尋可能需 5–15 分鐘（30 天範圍可能超過 15 分鐘）。已有 Search_Report 時務必用 `inputFile` 捷徑。
2. **舊報表誤讀**：`E:\tmp\LogAnalysis` 會累積歷史產物，判讀結果前依 `LastWriteTime` 確認是本次產出。
3. **未達門檻屬正常**：日誌少於 `minMatchCount`（20 行）會被略過並列入 `unprocessedfile.txt`，若全部被略過不是錯誤，回報使用者即可。
4. **網路與權限**：`\\tsd-server\RD-Share\` 必須可存取，且需有讀取與寫入權限。
5. **可調整設定**：搜尋範圍、門檻等參數見 `extensions\log-analyzer\config.ts`（`CONFIG.targetFolder`、`CONFIG.searchFolders`、`CONFIG.minMatchCount`、`CONFIG.outputFolder` 等）。
6. **環境備註**：本機 PowerShell 路徑含 `[ ]` 時，檔案操作一律改用 `-LiteralPath`（`Test-Path`、`Get-Item`、`Select-String` 等用 `-Path` 會靜默失敗）。

## 輸出範例

```
呼叫 analyze_media_errors(daysAgo: 14)
⏳ 搜尋 \\tsd-server\RD-Share\ ...（自動，約 5–10 分鐘）
✅ 搜尋完成，產生 Search_Report_20261210.txt
⏳ 解析日誌中...
✅ Media Error 日誌分析完成！
   - 已分析日誌數：18 份（未達門檻略過：129 份，需進一步確認：0 份）
   - 異常硬碟總數：29 顆（QMS 單號數：14）
     - Bad Sector 超標早於 Error：0 顆
     - Error 發生早於 Bad Sector 超標：5 顆
     - 未達 Bad Sector 門檻但有 Drive Error：24 顆
     - 僅分析但未失效：2 顆
   - 報表輸出目錄：E:\tmp\LogAnalysis
```
