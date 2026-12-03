# HKCRA Cheque Request Skill

把 Cheque Request（CQ）的實務流程整理成可供 Codex／具檔案操作能力的 AI 助手使用的 Skill。涵蓋實付金額、Account Code、Job Code、資金來源、報價比較、相同科目合併及 Excel／PDF 格式檢查。

這是工作方法整理，不是機構正式政策或付款授權。公開包不含原始發票、付款截圖、簽名、銀行帳號或機構 Excel 範本。使用時請提供自己的範本和現行代碼資料；其他機構不要直接套用 HKCRA 代碼。

## 複製這一段給你的 Codex／GPT 助手

```text
請幫我安裝以下公開的 Cheque Request Skill 到我的本機：
https://github.com/leon-380/CQ-PR

Skill 子目錄：skills/hkcra-cheque-request
請先讀取該目錄的 SKILL.md 及參考文件，確認只有工作規則與介面設定。
若你有 Codex skill-installer，請用它從上述 GitHub 儲存庫安裝此子目錄。
否則，在有本機檔案權限的情況下，把完整子目錄安裝到
$CODEX_HOME/skills/hkcra-cheque-request；未設定 CODEX_HOME 時使用
使用者主目錄下的 .codex/skills/hkcra-cheque-request。
如果同名 Skill 已存在，先比較並保留舊版備份，不要直接覆蓋我的自訂規則。
不要更改其他設定，也不要上傳我的文件。
安裝後核對 SKILL.md、references 及 agents/openai.yaml，告訴我實際安裝路徑。
如果你只能網頁聊天、不能操作本機，請明確說明，改為提供手動安裝步驟，不要聲稱已完成安裝。
完成後教我以「請使用 $hkcra-cheque-request 幫我做 CQ」開始，並請我提供自己的 CQ 範本、發票／付款證明及現行 Account／Job Code 表。
```

## 手動安裝

1. 從本儲存庫的 Code → Download ZIP 下載並解壓。
2. 把 `skills/hkcra-cheque-request` 整個資料夾複製到 `$CODEX_HOME/skills`；未設定時用使用者主目錄的 `.codex/skills`。保留 `references` 與 `agents` 子目錄。
3. 若目的地同名資料夾已存在，先備份及比較自訂內容。
4. 在 Codex 下一個回合使用 `$hkcra-cheque-request`。若你的其他 AI 工具不支援 Codex Skill，可把 [SKILL.md](skills/hkcra-cheque-request/SKILL.md) 及其中引用的兩份參考文件作為工作指引提供給它；這不代表已安裝本機功能。

## 首次使用要提供甚麼

- 最新 CQ Excel 範本，以及需要輸出的語言／格式。
- 本次發票、報價、付款證明與活動資料。
- 支票／匯款收款人、付款方式、幣別及實付或申請金額。
- 現行 Account Code、Job Code、資金來源與適用採購規則。

本包不執行付款，也不會自動取得你電腦的資料。文件中保留了個別 HKCRA 案例的適用限制，避免把一次交易的選碼或人員更改變成所有交易的預設。
