---
name: iphone-clean-restore
description: Generic, category-based orchestrator workflow for safely wiping and clean-restoring an iPhone without restoring a full backup. Enforces strict safety guardrails (no automated wipe, flash, restore, profile install, carrier bundle edit, backup deletion, or secret extraction) and routes users through modular category skills for backup readiness, app data classification, USB FileSharing transfer, and credentials/wallet/device-bound services.
---

# iPhone 刪機清機與乾淨重灌核心工作流（通用分類版）

本 Skill 為**通用、依分類運作**的總控工作流，協助一般用戶與 AI Agent 在執行 **「徹底清除資料、不還原整份舊備份、乾淨重灌 iOS」** 時，依循安全順序完成盤點、驗證與回復，**不預設綁定特定第三方應用程式或單一地區清單**。

## 一、模組化分類 Skills 導覽

依目前執行階段，搭配以下對應的通用分類 Skill 使用：

| 分類 Skill | 適用範圍與處理類別 |
|---|---|
| [iphone-backup-readiness](../iphone-backup-readiness/SKILL.md) | 官方加密冷備份監控、`Status.plist` 唯讀確認、系統同步、通訊／eSIM、已配對周邊、描述檔清理，以及（選用）電訊商鎖定裝置就緒檢查 |
| [iphone-app-classification](../iphone-app-classification/SKILL.md) | 依「儲存、備份與回復機制」將裝置內所有 App 歸入 6 大通用類別，逐類套用確認與備份策略 |
| [iphone-filesharing-transfer](../iphone-filesharing-transfer/SKILL.md) | 支援 `UIFileSharingEnabled=True` 之 App 的唯讀盤點、`Documents/` 匯出（pull）、寫回（push）與巢狀資料夾防護 |
| [iphone-credentials-and-wallet](../iphone-credentials-and-wallet/SKILL.md) | 驗證憑證與密鑰、數位錢包交通卡／儲值卡、硬體或保安編碼綁定服務、跨區與下架 App 分區策略 |
| [iphone-guided-restore](../iphone-guided-restore/SKILL.md) | 產出可追蹤的**回復清單（`RESTORE-MANIFEST.md`）**，並支援搭配 `iphone-control` MCP 進行安全閘門把關的半自動輔助回復 |

> **選用範例對照**：若使用者需要人類可讀的逐項勾選清單或特定地區／常見 App 的實務範例對照，可於需要時另行參考倉庫根目錄的 [CHECKLIST.md](../../CHECKLIST.md)、[guides/](../../guides/) 與 [NOTES.template.md](../../NOTES.template.md)；本組 Skills 本身維持 100% 通用分類原則。

---

## 二、嚴格安全護欄（適用所有分類 Skill）

### 1. 絕對禁止事項
AI Agent **嚴禁**執行、自動化或建議透過未經公證工具執行下列行為：
- 自動抹機、進入 Recovery／DFU 模式、刷寫系統韌體或執行全機還原
- 安裝／移除設定描述檔（Profiles／MDM）或修改／刷寫電訊商參數檔（`.ipcc`）
- 刪除、覆寫或清空任何既有的電腦端官方備份目錄
- 要求使用者貼出、記錄、保存或回顯任何 **明文密碼、加密備份密碼、端對端備份金鑰、雙重驗證救援碼、助記詞、私鑰、轉移碼、私人訊息內容或完整裝置識別碼（序號／UDID）**
- 讀取或輸出通訊／社交資料庫內的私人對話內容（僅限確認檔案存在性、大小或唯讀資料表結構）

### 2. 必須暫停並等待使用者明確確認的閘門（Human-in-the-Loop）
執行下列任一操作前，必須先說明影響範圍並等待使用者確認：
1. 於 `銀包 (Wallet)` 手動移除交通卡或儲值卡
2. 取消配對穿戴裝置
3. 透過 USB `FileSharing` 將資料寫回裝置 `Documents/`（尤其是目標路徑已存在檔案時）
4. 決定刪除或保留 eSIM
5. 執行「抹掉所有內容和設定」或官方「回復 iPhone」

---

## 三、端對端執行順序

### 階段 1：前置冷保險與系統就緒
依 [iphone-backup-readiness](../iphone-backup-readiness/SKILL.md) 確認官方加密冷備份已完成且已保護、核心雲端同步完成、安全鎖定／等待時間已評估、周邊與描述檔已整理。

### 階段 2：依類別盤點所有 App（不寫死特定 App）
請使用者提供想保留資料的**功能類別或自行檢視已安裝 App**，依 [iphone-app-classification](../iphone-app-classification/SKILL.md) 將每個重要 App 歸類並記錄（**僅記錄類別與完成狀態，勿記錄任何密碼或代碼**）：
- 純雲端同步型
- 手動觸發雲端備份型（特別檢查雙版本／多帳號與加密備份門檻）
- 電腦端客戶端備份／雙機對傳型
- 無雲端／純本機／已停運型
- 獨立帳號／轉移碼型
- 支援 USB `FileSharing` 型

### 階段 3：處理可獨立匯出的本機資料
對所有「支援 USB `FileSharing` 型」的 App，依 [iphone-filesharing-transfer](../iphone-filesharing-transfer/SKILL.md) 執行盤點、匯出並核對本機資料夾層級與檔案數量。

### 階段 4：處理憑證、錢包與綁定型服務
依 [iphone-credentials-and-wallet](../iphone-credentials-and-wallet/SKILL.md) 逐一核對：
- 動態驗證器、密碼庫、通行密鑰、救援碼與離線密鑰
- 數位錢包交通卡／儲值卡（**連網且仍登入主帳號時先手動移除**）
- 硬體綁定之金融、投資、保險、支付與公共身份認證服務之重綁條件
- 跨區帳號優先順序與已下架 App 盤點

### 階段 5：抹機前最終放行檢查（Go / No-Go）
僅當下列項目全數確認，才提示使用者自行於裝置或官方電腦工具操作乾淨重灌：
- [ ] 已根據盤點結果建立本機 **`RESTORE-MANIFEST.md`**（參考 [RESTORE-MANIFEST.template.md](../iphone-guided-restore/RESTORE-MANIFEST.template.md)），清楚列出重灌後要回復的項目、來源與批次順序
- [ ] 官方加密冷備份已完成（`SnapshotState` 完成且目錄非空）並已確保不被空白機覆蓋
- [ ] 六大類別中標記為高／中風險的項目皆已備份、匯出或確認接受遺失
- [ ] 驗證憑證、密碼庫與救援方式可獨立於舊機取得
- [ ] 交通卡／儲值卡已於連網且登入狀態下成功移除（無行程未完成卡控）
- [ ] eSIM 處置方式已確認（通常選擇「保留 eSIM」）
- [ ] （若適用）電訊商鎖定／卡貼裝置之啟用風險與備用聯絡方式已確認

### 階段 6：依回復清單分批回復（可選搭配 `iphone-control` 半自動輔助）
依 [iphone-guided-restore](../iphone-guided-restore/SKILL.md) 讀取本機 `RESTORE-MANIFEST.md` 逐批回復與對帳；若執行環境接有 `iphone-control` MCP，可由 AI Agent 協助非敏感的安裝導覽與清單核對，遇到登入、密碼、OTP／2FA、實名認證、付款／交通卡或安全設定時一律暫停由使用者親自接管：

1. 使用官方工具進行乾淨恢復安裝；設定精靈選擇 **「不轉移 App 與資料」**。
2. **先驗證行動網路、通話與 SMS 簡訊接收穩定正常**，再登入與綁定關鍵服務。
3. 依下列 7 個批次順序逐批回復並更新 `RESTORE-MANIFEST.md` 狀態：
   1. 批次 1：系統帳戶、核心雲端同步與行動訊號／SMS 確認
   2. 批次 2：驗證憑證與密碼庫
   3. 批次 3：通訊與對話紀錄（穩定無線網路與充電狀態）
   4. 批次 4：支援 USB `FileSharing` 之本機資料寫回（先驗證層級並保留本機副本）
   5. 批次 5：數位錢包交通卡／儲值卡與付款卡
   6. 批次 6：依主區 → 次區 → 備用區順序安裝跨區、創作與娛樂 App（含獨立帳號／轉移碼）
   7. 批次 7：硬體綁定服務（金融、投資、保險、支付、政府與工作）重新綁定，最後調整通知、專注模式、捷徑與藍牙周邊配對

---

> **版本基準與維護原則**：本組 Skills 最後核對基準為倉庫根目錄 [VERSION-BASELINE.json](../../VERSION-BASELINE.json)（目前 `iOS 27.3.1`，涵蓋 `iPhone 11 / SE 第 2 代` 至 `iPhone 18` 系列）。**小版本更新通常不需改寫規則**；若使用者裝置已升級至更新的 **iOS 大版本**，請主動提醒核對系統設定路徑與 `pymobiledevice3` 相容性。

## 四、開源衛生與授權

- 本組 Skills 採用 **MIT License**，完全通用且不含任何個人帳號、裝置識別碼、特定私人 App 清單或硬編碼本機路徑。
- 如需複製到本機 Agent Skills 目錄，建議一併複製 `skills/` 底下所有 `iphone-*` 子目錄以保留相互參照連結。
