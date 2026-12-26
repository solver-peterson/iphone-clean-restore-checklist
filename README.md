# iPhone 刪機與乾淨重灌清單（香港適用・公用版）

這是一份為打算執行 **「徹底清除資料 + 乾淨重灌系統（不還原整份舊備份）」** 的 iPhone 用戶整理的通用操作清單，特別涵蓋香港日常環境常見的交通卡、銀行／政府驗證、跨區 App Store 帳號、通訊軟體本機紀錄與遊戲存檔盲點。

> [!WARNING]
> **公開版本提醒**：若你 Fork 或 Clone 本倉庫作個人紀錄，**切勿**將真實密碼、備份加密密碼、2FA 救援碼、錢包助記詞、遊戲引繼碼、Apple 帳號、手機序號或個人資料庫提交（commit）到公開倉庫。`.gitignore` 已預設排除 `NOTES.md` 與常見備份／資料庫副檔名。

## 適用情境與目前版本基準

- **目前適用最新基準**：**iOS 27.3.1**（Build `24C101`，2026-12-21 釋出；最後核對日期：`2026-12-26`，機器可讀來源見 [VERSION-BASELINE.json](./VERSION-BASELINE.json)）
- **支援機型範圍**：**iPhone 11／iPhone SE（第 2 代）起至 iPhone 18 Pro／iPhone 18 Pro Max／iPhone Duo**（共 35 個 iPhone 機型識別碼）
- 適用狀況：
  - 升級／測試版系統後出現異常，想排除舊設定與升級殘留
  - 裝置長期使用後累積大量快取與雜亂 App，想重設為乾淨系統
  - 希望改採「iCloud 同步 + 個別 App 獨立備份」，避免日後被全機備份的 iOS 版本號鎖定

### 每次 iOS 更新都要改寫文件嗎？

**不需要每個小版本都改寫。** 本專案與 `skills/` 以「通用資料儲存分類與安全原則」為核心：

| 更新類型 | 是否需要更新文件 | 建議檢查重點 |
|---|---|---|
| **小版本／安全更新**（如 `27.3.x`） | 通常**不需要** | 僅在變更影響備份、還原、`Status.plist`、eSIM 或銀包行為時調整 |
| **大版本更新／新機發表**（如 `27 → 28`） | **建議每年檢視 1 次** | 設定路徑名稱、加密備份協議、失竊裝置保護、新機型範圍與 `pymobiledevice3` 相容性 |
| **工具重大更新**（`pymobiledevice3`／`iphone-control`） | 視需要更新 | 指令參數或巢狀資料夾行為是否有變動 |

### 自動版本更新提醒

本倉庫已內建 GitHub Actions 工作流 [.github/workflows/check-ios-version.yml](./.github/workflows/check-ios-version.yml)：
- 每週一自動查詢 Apple 官方公開 JSON（`https://gdmf.apple.com/v2/pmv`），並與 [VERSION-BASELINE.json](./VERSION-BASELINE.json) 比對最新 `iPhone` 適用版本與支援機型數。
- 若偵測到新 iOS 版本或新 iPhone 機型識別碼，會自動建立 GitHub Issue（避免重複開單），區分「大版本／新機型完整複查」與「小版本通知」。
- 在 GitHub 倉庫右上角開啟 **Watch → All Activity（或 Issues）**，即可直接收到通知；亦可隨時在 Actions 頁手動執行。

## 目錄導覽

| 檔案 | 內容 |
|---|---|
| [CHECKLIST.md](./CHECKLIST.md) | 完整可勾選清單：刪機前檢查 → 乾淨重灌 → 重灌後回復次序 |
| [guides/messaging-storage-matrix.md](./guides/messaging-storage-matrix.md) | 通訊、交友與 AI 對話 App「本機 vs. 雲端」保存機制速查表 |
| [guides/games-and-filesharing.md](./guides/games-and-filesharing.md) | 遊戲存檔風險分類，以及透過 USB `FileSharing` 單獨匯出與寫回資料的教學 |
| [guides/hong-kong-essentials.md](./guides/hong-kong-essentials.md) | 香港環境重點：八達通／Suica、銀行／eMPF／智方便、跨區下載順序與有鎖機注意事項 |
| [skills/iphone-clean-restore/SKILL.md](./skills/iphone-clean-restore/SKILL.md) | **通用分類版** AI Agent Skill 總控入口（含安全護欄與執行順序，不綁定特定 App） |
| [skills/iphone-backup-readiness/SKILL.md](./skills/iphone-backup-readiness/SKILL.md) | 分類 Skill：官方加密冷備份監控、`Status.plist` 唯讀確認、eSIM／周邊／有鎖裝置就緒 |
| [skills/iphone-app-classification/SKILL.md](./skills/iphone-app-classification/SKILL.md) | 分類 Skill：6 大通用 App 資料儲存與回復分類框架（無特定商業 App 名稱） |
| [skills/iphone-filesharing-transfer/SKILL.md](./skills/iphone-filesharing-transfer/SKILL.md) | 分類 Skill：`UIFileSharingEnabled` 安全匯出／寫回與巢狀資料夾防護 |
| [skills/iphone-credentials-and-wallet/SKILL.md](./skills/iphone-credentials-and-wallet/SKILL.md) | 分類 Skill：驗證憑證、數位錢包交通卡／儲值卡、硬體綁定服務與跨區商店 |
| [skills/iphone-guided-restore/SKILL.md](./skills/iphone-guided-restore/SKILL.md) | 分類 Skill：生成**回復清單（`RESTORE-MANIFEST.md`）**與選用 `iphone-control` 半自動輔助回復 |
| [docs/index.html](./docs/index.html) | 單頁互動式介紹網站（GitHub Pages 部署來源，搭配 [pages.yml](./.github/workflows/pages.yml)） |
| [NOTES.template.md](./NOTES.template.md) | 個人專用紀錄範本（請複製為 `NOTES.md` 並在本地填寫） |

## 核心原則（先記住這三條）

1. **官方工具優先**：備份與乾淨恢復建議優先使用 **Mac Finder** 或 **Windows Apple Devices**。避免在來歷不明或未經 Apple 公證的第三方工具上執行一鍵刷機、還原或改寫電訊商設定（IPCC）。
2. **先留一份冷保險**：即使你打算「不還原全機備份」，仍建議先用電腦做一份 **Finder / Apple Devices 加密本機備份** 留作保險；日後若突然想起某個 App 還有未匯出的本機資料，仍可離線從中抽取。
3. **先確認通訊與 SMS 正常，再裝金融／驗證 App**：乾淨重灌進入桌面後，先確認行動網路與 SMS 驗證碼可正常接收，再安裝與重新綁定 WhatsApp、銀行、證券及政府服務 App。

## 快速上手

1. 複製個人範本（此檔已被 `.gitignore` 忽略）：
   ```bash
   cp NOTES.template.md NOTES.md
   ```
2. 按照 [CHECKLIST.md](./CHECKLIST.md) 由上而下逐項確認與勾選。
3. 針對不確定是否會遺失資料的 App，對照 [guides/messaging-storage-matrix.md](./guides/messaging-storage-matrix.md) 與 [guides/games-and-filesharing.md](./guides/games-and-filesharing.md) 處理。

### 給 AI Agent 使用（通用分類版 Agent Skills）

本倉庫 `skills/` 目錄採用**通用、依分類設計**的模組化 Agent Skills（**不寫死特定商業 App 名稱**），並與人類閱讀用的 [CHECKLIST.md](./CHECKLIST.md) 及 `guides/`（香港環境與常見 App 案例對照）分層維護：

- **總控入口**：[skills/iphone-clean-restore/SKILL.md](./skills/iphone-clean-restore/SKILL.md)
- **依分類拆分**：`iphone-backup-readiness`、`iphone-app-classification`、`iphone-filesharing-transfer`、`iphone-credentials-and-wallet`、`iphone-guided-restore`（含 `RESTORE-MANIFEST.template.md` 與選用 `iphone-control` 半自動輔助回復）
- 建議直接保留整個倉庫結構（讓總控 Skill 可相互連結子分類 Skill，並在需要實例時對照 `CHECKLIST.md` 與 `guides/`）。
- 若需將 Skills 複製或連結至本機 Agent Skills 目錄，請一併保留所有 `skills/iphone-*` 目錄，並勿在已追蹤檔案內填入任何個人帳號、裝置序號、備份路徑或金鑰。

## 授權

本專案採用 [MIT License](./LICENSE)，歡迎自由 Fork、補充與分享。
