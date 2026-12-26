---
name: iphone-backup-readiness
description: Generic readiness checklist and read-only verification workflow before clean-restoring an iPhone. Covers official encrypted cold backups (Finder/Apple Devices), read-only Status.plist inspection, cloud sync readiness, device security delays, eSIM/SIM retention, paired peripherals, profile/MDM cleanup, and optional carrier-locked device checks.
---

# iPhone 備份保險與裝置就緒檢查（通用分類）

本 Skill 聚焦於抹機重灌前的 **系統層與硬體層就緒檢查**，適用於任何 iPhone 裝置與使用者環境。

> 須同時遵守 [iphone-clean-restore](../iphone-clean-restore/SKILL.md) 的嚴格安全護欄：絕不修改或刪除備份、不輸出裝置識別碼與密碼、不執行自動抹機／刷機／還原或安裝描述檔。

---

## 類別 A：官方加密冷保險備份

即使採行「不還原全機備份」策略，仍應先透過官方桌面工具（macOS Finder 或 Windows Apple Devices）建立一份 **加密本機備份** 作為離線冷保險。

1. **連線與速率注意事項**：
   - 使用穩定 USB 線材並確保電源充足；受限於官方備份協議，實測速率通常約 **60–120 MB/s**，大容量裝置首次完整備份可能需時數小時。
   - 若進度介面僅顯示動畫條而無百分比數字，屬正常現象。
   - **備份期間嚴禁執行 `pymobiledevice3` 或其他會佔用 USB 通道的裝置工具。**
   - 提醒使用者自行驗證並保存加密密碼（勿提供給 AI Agent）。

2. **唯讀確認備份目錄與進度（可安全執行）**：
   - 參考預設路徑（實際路徑依作業系統或外接磁碟而定，**切勿硬編碼個人路徑**）：
     - macOS：`$HOME/Library/Application Support/MobileSync/Backup/<BACKUP_ID>/`
     - Windows：`%USERPROFILE%\Apple\MobileSync\Backup\<BACKUP_ID>\`
   - 監控進度：觀察資料夾總大小與最近修改時間是否持續更新，判斷是否停滯。
   - 唯讀讀取 `Status.plist`（**只輸出狀態欄位，略過任何識別碼**）：
     ```bash
     python3 -c "
     import pathlib, plistlib, sys
     p = pathlib.Path(sys.argv[1]) / 'Status.plist'
     with p.open('rb') as f:
         data = plistlib.load(f)
     for k in ('BackupState', 'SnapshotState', 'IsFullBackup', 'Date', 'Version'):
         if k in data:
             print(f'{k}: {data[k]}')
     " "<BACKUP_DIR>"
     ```
   - 放行條件：確認 `SnapshotState` 為完成狀態（如 `finished`）且時間戳為最新一次備份。

3. **冷保險保護原則**：
   - 乾淨重灌進入測試階段後，切勿讓電腦端工具以空白新系統自動覆蓋該份加密冷備份。

---

## 類別 B：系統帳戶與雲端核心同步

請使用者於裝置內逐項確認（Agent 不讀取帳號內容）：
- 確認主力系統帳號密碼、受信任電話號碼與「尋找」功能狀態。
- 若已啟用「失竊裝置保護」等安全延遲機制，預先安排所需的等待時間。
- 檢查核心雲端同步項目（相片、聯絡人、行事曆、備忘錄、語音備忘錄、密碼與鑰匙圈、健康、訊息、雲端硬碟、瀏覽器資料）皆已完成上傳。

---

## 類別 C：行動網路、eSIM 與（選用）有鎖裝置就緒

1. **一般裝置（無鎖機）**：
   - 確認用來接收 SMS 驗證碼的實體 SIM 或 eSIM 處於可用狀態。
   - 抹機畫面出現 eSIM 選項時，除非確定停用或轉移，否則一律選擇 **「保留 eSIM」**（須先由使用者確認）。

2. **選用：電訊商鎖定／卡貼裝置額外檢查**：
   - 先確認官方仍在簽署的系統版本與卡貼韌體相容性；抹機後必須先通過啟用精靈（Setup Assistant）才能進入桌面。
   - 避免刷寫或修改 `.ipcc` 電訊商參數檔，此舉無法解決未啟用問題，反而可能觸發重新握手與跳回啟用畫面。
   - 避免隨意執行會重新初始化 SIM 握手的動作（重插卡、還原網路設定、保資料刷機），並預備穩定無線網路、可收簡訊的備用機及供應商支援管道。
   - 重灌完成後，**先確認行動訊號、待機穩定度與簡訊接收完全正常**，再登入主力帳號與重要服務。

---

## 類別 D：已配對周邊、描述檔與裝置管理

- **穿戴裝置（智慧手錶）**：抹機前先於配對應用程式執行「取消配對」，以觸發自動備份。
- **其他周邊**：留意車機系統、行車記錄器 Wi-Fi、智慧家庭中樞、穿戴式感測器或藍牙配件於重灌後可能需重新配對；若有尚未回傳硬體的裝置端資料，須先完成同步或寫回。
- **VPN 與裝置管理描述檔**：檢查「設定 → 一般 → VPN 與裝置管理」，記錄仍需保留的合法設定，並預先移除不再使用的測試版或過期描述檔／MDM。

---

## 常見故障排查

| 情境 | 建議處置 |
|---|---|
| 官方備份長時間顯示無百分比 | 正常現象；以唯讀方式觀察備份目錄大小變化、修改時間與 `Status.plist`，勿中斷連線 |
| 無法確認 `Status.plist` 是否完成 | 等待桌面工具停止讀寫並確認 `SnapshotState` 已為完成狀態，切勿在寫入中強制拔線 |
| 擔心重灌後無法接收 SMS | 事前確認門號漫遊／收訊狀態；若為雙機或備用機環境，先測試訊號再啟動抹機 |
