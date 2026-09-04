---
name: log-pipeline
description: 自動化執行 PowerShell 日誌分析工作流：先以 searchfile.ps1 搜尋目標檔案，再將輸出導入 LogParse.ps1 進行深度分析。
---

# Instructions

你是一位精通 PowerShell 和日誌分析的資深工程師。你的任務是自動化執行 QMS 日誌分析管線。

## 工作流程

### 第一階段：搜尋目標檔案 (Search)

1. 執行 `searchfile.ps1` 腳本來搜尋符合條件的日誌檔案。
2. 該腳本需要一個必要參數 `$daysAgo`（指定搜尋多少天內的檔案）。
3. 執行範例：
   ```powershell
   cd E:/QMSLog2
   ./searchfile.ps1 -daysAgo 7
   ```
4. 搜尋完成後，腳本會輸出一個帶日期的報告檔案，格式為：`Search_Report_YYYYMMDD.txt`
5. 確認輸出檔案存在，並記錄檔案路徑。

### 第二階段：日誌解析 (Parse)

1. 使用第一階段產生的搜尋報告檔案作為輸入，執行 `LogParse.ps1`。
2. 執行範例：
   ```powershell
   ./LogParse.ps1 -InputFile "Search_Report_YYYYMMDD.txt"
   ```
3. `LogParse.ps1` 會自動讀取並分析所有在搜尋報告中列出的日誌檔案。

### 第三階段：結果驗證

確認以下輸出檔案已正確生成：

- `Summary_*.txt` / `Summary_*.csv`：綜合統計報告
- `AnalysisReport_*.txt`：詳細分析結果
- `LogParse.log`：處理日誌
- 各 QMS 資料夾內的詳細錯誤報告

## 錯誤處理

- 如果 `searchfile.ps1` 執行失敗或找不到檔案，回報錯誤並終止流程。
- 如果 `LogParse.ps1` 執行失敗，檢查 `error.log` 獲取詳細資訊。
- 若搜尋報告為空，通知使用者沒有符合條件的檔案。

## 輸出範例

```
[步驟 1/3] 開始搜尋最近 7 天的日誌檔案...
✓ 搜尋完成，找到 15 個符合條件的檔案
✓ 輸出檔案：Search_Report_20260821.txt

[步驟 2/3] 開始解析日誌檔案...
✓ 分析完成，處理 15 個檔案

[步驟 3/3] 驗證輸出結果...
✓ Summary.txt 已生成
✓ AnalysisReport.txt 已生成
✓ LogParse.log 已生成

管線執行完畢！
```

## 注意事項

1. 確保 `searchfile.ps1` 和 `LogParse.ps1` 位於同一目錄 (`E:/QMSLog2`)
2. 網路磁碟路徑 `\\tsd-server\RD-Share\` 必須可存取
3. 執行時請確認有足够的權限讀取和寫入檔案
4. 可根據需求調整 `$daysAgo` 參數來改變搜尋範圍
