---
name: iphone-filesharing-transfer
description: Safe generic workflow for auditing, pulling, and pushing iPhone app Documents/ folders that declare UIFileSharingEnabled=True via official Finder/Apple Devices File Sharing or pymobiledevice3. Includes nested-folder flattening and double-nesting safeguards, human-in-the-loop write gates, and cold-copy preservation.
---

# iPhone USB 檔案共享（`UIFileSharingEnabled`）安全轉移（通用分類）

本 Skill 處理所有屬於 **「支援 USB 檔案共享型（`UIFileSharingEnabled=True`）」** 的應用程式資料匯出與寫回作業，**不綁定特定 App 名稱**，任何宣告此權限的 App 皆適用。

> 須同時遵守 [iphone-clean-restore](../iphone-clean-restore/SKILL.md) 的安全護欄：
> - **官方冷備份進行中切勿執行 `pymobiledevice3`**，避免搶佔 USB 通道。
> - 寫回（`push`）屬於會修改裝置端 `Documents/` 的操作，執行前**必須取得使用者明確確認**。
> - 切勿將個人完整已安裝 App 清單、私人資料內容或裝置序號寫入公開倉庫。

---

## 一、方法選擇

1. **圖形介面（適合少量資料夾、一般用戶）**：
   - 使用 macOS Finder 或 Windows Apple Devices，連接 USB 後進入裝置「檔案」頁籤。
   - 將目標 App 的檔案／資料夾拖曳至電腦保存；乾淨重灌並重裝該 App 後再拖回原位置。

2. **命令列批量工具 `pymobiledevice3`（適合多層目錄或批量盤點）**：
   - 僅存取 App 的 `Documents/` 共享區域，不觸及系統區或未開放沙盒。

---

## 二、安全操作步驟

### 步驟 1：唯讀盤點支援 `UIFileSharingEnabled=True` 的 App 清單
```bash
pymobiledevice3 apps list --type User | python3 -c "
import json, sys
for bid, info in sorted(json.load(sys.stdin).items()):
    if info.get('UIFileSharingEnabled'):
        print(bid, '|', info.get('CFBundleDisplayName', ''))
"
```

### 步驟 2：唯讀檢視目標 App 的 `Documents/` 結構
```bash
pymobiledevice3 apps afc --documents <BUNDLE_ID>
```
記錄頂層資料夾名稱、主要子目錄層級與大約檔案數量，供拉取後與寫回後比對。

### 步驟 3：匯出（Pull）至本機備份目錄
```bash
pymobiledevice3 apps pull --documents <BUNDLE_ID> /Documents/<FOLDER> ./backup/<LABEL>/<FOLDER>
```
- **禁止硬編碼個人使用者路徑**；建議由使用者指定暫存或外接磁碟目錄。
- 拉取完成後立即比對本機與裝置端的子資料夾層級與檔案總數，確認無缺漏或扁平化異常。

### 步驟 4：乾淨重灌並重裝 App 後的安全寫回（Push）

> [!IMPORTANT]
> **人工確認閘門**：執行 `push` 前，先向使用者確認目標 `<BUNDLE_ID>`、本機來源路徑與裝置目標路徑，並確保目標 App 至少已開啟過一次以建立初始目錄結構。

1. 先唯讀確認重裝後的裝置端結構：
   ```bash
   pymobiledevice3 apps afc --documents <BUNDLE_ID>
   ```
2. **先以單一小資料夾或測試目錄驗證層級正確**，再執行完整寫回：
   ```bash
   pymobiledevice3 apps push --documents <BUNDLE_ID> ./backup/<LABEL>/<FOLDER> /Documents/<FOLDER>
   ```
3. 寫回完成後再次執行 `afc --documents` 比對結構，並請使用者在 App 內實際開啟確認資料讀取正常。
4. **確認完全正常前，務必保留本機冷備份副本，切勿提前刪除。**

---

## 三、巢狀資料夾常見風險與排查

不同版本的 `pymobiledevice3` 在處理多層子目錄時，可能出現以下兩種結構異常：

| 異常現象 | 徵狀 | 安全修正原則 |
|---|---|---|
| **巢狀資料夾扁平化（Flattening）** | 原本多層的子資料夾被展開至同一層，導致 App 找不到相對路徑 | 匯出後立即檢視樹狀結構；必要時改採官方桌面工具拖曳或分層單獨處理 |
| **雙層同名嵌套（Double Nesting）** | 寫回後變成 `/Documents/<FOLDER>/<FOLDER>/...`，App 畫面顯示空白 | 先透過 `afc --documents` 檢查實際路徑；確認層級後重新對齊來源／目標路徑，或改由官方「檔案」頁籤覆核 |

*(如遇需要檢查本機資料庫檔案是否存在或欄位結構，僅允許唯讀開啟確認結構，絕不輸出私人訊息或內容。)*
