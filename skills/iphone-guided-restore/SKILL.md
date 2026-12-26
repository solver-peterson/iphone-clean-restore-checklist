---
name: iphone-guided-restore
description: Generic category-based restore manifest generator and optional iphone-control (Derrors MCP) assisted post-restore workflow. Turns pre-wipe audit results into an ordered, trackable recovery checklist (RESTORE-MANIFEST.md) and safely assists with non-sensitive iPhone recovery actions while enforcing strict human-in-the-loop pauses for logins, passwords, OTP/2FA, payments, wallet cards, and security/privacy settings.
---

# iPhone 回復清單生成與 `iphone-control` 輔助回復（通用分類版）

本 Skill 將刪機前的「保留判斷結果」轉換為可執行的 **回復清單（Restore Manifest）**，讓使用者在乾淨重灌後清楚掌握**「要回復哪些項目、從哪裡回復、先後順序與完成狀態」**；若執行環境接有 **`iphone-control`（Derrors MCP）**，亦可進一步在嚴格安全閘門下協助控制實機進行**半自動回復**。

> 須同時遵守 [iphone-clean-restore](../iphone-clean-restore/SKILL.md) 的安全護欄：
> - 本 Skill 維持 **100% 通用分類原則**，不寫死任何特定商業 App 名稱。
> - 若環境同時存在 Android 控制工具，**嚴禁對 iOS 呼叫非 iOS 控制工具**；iPhone 互動一律專用 `iphone-control`。
> - 任何個人產生的回復清單（例如 `RESTORE-MANIFEST.md`）僅存於本機且須列入 `.gitignore`，**切勿**填入密碼、備份啟用碼、端對端金鑰、OTP、救援碼、助記詞、轉移碼、私人訊息或完整裝置識別碼。

---

## 一、建立「回復清單（Restore Manifest）」

完成刪機前盤點（見 [iphone-app-classification](../iphone-app-classification/SKILL.md)、[iphone-credentials-and-wallet](../iphone-credentials-and-wallet/SKILL.md) 與 [iphone-filesharing-transfer](../iphone-filesharing-transfer/SKILL.md)）後，**務必於抹機前產出一份本機 `RESTORE-MANIFEST.md`**（可複製 [RESTORE-MANIFEST.template.md](./RESTORE-MANIFEST.template.md) 作為起點）。

### 1. 清單欄位規範
每個待回復項目皆應包含以下欄位：

| 欄位 | 說明 |
|---|---|
| `批次` | 建議回復順序（`1`～`7`，對應下方標準批次） |
| `項目代號／名稱` | 僅寫於本機已忽略檔案，方便使用者識別（公開範本不含真實 App 清單） |
| `分類` | 對應 6 大資料儲存分類，或憑證／錢包／硬體綁定服務／周邊類別 |
| `回復來源` | 商店重裝、系統雲端同步、手動雲端備份、電腦客戶端備份、USB `FileSharing` 本機副本、數位錢包先前卡片、獨立帳號／轉移碼等 |
| `商店區域` | 主區／次區／備用區（無須跨區則填「主區」） |
| `執行模式` | `自動輔助`（非敏感導覽／開啟／盤點）、`半自動`（Agent 開啟定位，人工接管登入／驗證）或 `純人工`（敏感／硬體綁定） |
| `前置條件` | 例如：SMS 正常、已安裝密碼庫、已保留本機冷副本、需穩定 Wi-Fi 與充電 |
| `狀態` | `待處理` / `安裝中` / `待人工接管` / `已完成` / `已略過` / `無法回復` |

### 2. 標準回復批次順序
1. **批次 1 — 系統與通訊基礎**：主力系統帳號登入、核心雲端同步、確認行動訊號與 SMS 接收穩定正常
2. **批次 2 — 驗證憑證與密碼庫**：動態驗證器、密碼管理器、通行密鑰與必要連線工具
3. **批次 3 — 通訊與對話紀錄**：各類即時通訊與辦公協作（建議穩定無線網路與充電狀態下還原）
4. **批次 4 — 本機檔案共享資料**：支援 `UIFileSharingEnabled=True` 之 App 重裝後，銜接 [iphone-filesharing-transfer](../iphone-filesharing-transfer/SKILL.md) 寫回 `Documents/`
5. **批次 5 — 數位錢包與付款工具**：交通卡／儲值卡（「先前使用的卡片」）與一般付款卡重加
6. **批次 6 — 跨區、創作與娛樂 App**：依主區 → 次區 → 備用區分批安裝，並處理獨立帳號／轉移碼項目
7. **批次 7 — 硬體綁定服務與系統微調**：金融、投資、保險、電子支付、政府／公共服務重新綁定，最後調整通知、專注模式、捷徑與藍牙周邊

---

## 二、`iphone-control` 半自動輔助回復（選用）

僅在執行環境已連接且可使用 **`iphone-control` MCP** 時啟用。若無此工具，Agent 仍應依本機 `RESTORE-MANIFEST.md` 逐步引導使用者人工完成並更新進度。

### 1. 操作權限分級（Strict Safety Tiers）

| 等級 | 操作範例 | Agent 行為 |
|---|---|---|
| **允許自動輔助** | 查詢連線狀態與已安裝 App 清單、解鎖後讀取元素樹與截圖、開啟應用程式商店並協助導覽／搜尋、開啟設定內檢視頁面、開啟剛重裝的 App 確認進入初始畫面、依清單對帳並更新 `RESTORE-MANIFEST.md` | 可自動執行，並於每一步或每批完成後確認畫面結果 |
| **必須人工接管（暫停確認）** | 觸發購買／免費下載確認（如需帳號密碼或生物辨識）、任何帳號登入與密碼輸入、SMS／Email／OTP／2FA 驗證碼輸入、還原加密備份密碼或備份啟用碼、臉部／證件實名認證、加入信用卡或交通卡、更改帳號／隱私／通知／安全設定、同意法律條款、跨區切換商店帳號 | **立即暫停**，說明目前畫面位置與需使用者完成的單一步驟，等待使用者回覆完成後再接續 |
| **絕對禁止** | 自動抹機、回復全機備份、安裝描述檔／MDM、修改 `.ipcc`、刪除資料或訊息、執行付款／轉帳、發送對外訊息、將密碼／金鑰／驗證碼要求貼入對話或代為輸入 | **嚴禁執行** |

### 2. 標準 `iphone-control` 工具使用準則
- **裝置鎖定與選取**：
  - 多裝置連線時先呼叫 `iphone_list_devices`，再以 `iphone_select_device` 指定唯一目標裝置。
  - 可用 `iphone_status`、`iphone_list_apps` 在不喚醒／不解鎖裝置的前提下進行唯讀盤點（`iphone_screenshot`、`iphone_list_elements` 與操作類工具在裝置設有密碼時會先觸發解鎖，須確保使用者知悉）。
- **觀察優先於點擊**：
  - 動作前先透過 `iphone_list_elements`（有文字時優先使用 `iphone_tap_element`）或 `iphone_screenshot` 確認畫面；遊戲、地圖或無元素樹畫面才以截圖與座標（pt）輔助定位。
  - 善用動作工具的 `then=elements` 或 `then=screenshot` 參數減少多餘往返；連續可預測的導覽步驟可使用 `iphone_batch`；等待頁面載入使用 `iphone_wait_for`。
- **失敗止損**：
  - 同一個互動動作連續失敗 **2–3 次** 且畫面無預期變化時，**立即停止**，保留當前截圖或元素資訊並向使用者回報，切勿盲目重複點擊。

### 3. 半自動回復執行循環（Batch Restore Loop）

1. **前置核對（批次 1 閘門）**：
   - 呼叫 `iphone_status` 與 `iphone_list_apps` 確認實機連線正常且屬於乾淨重灌後環境。
   - 以截圖／詢問方式確認使用者已通過設定精靈（「不轉移 App 與資料」）、連上無線網路，且**行動訊號與 SMS 簡訊接收正常**。
2. **讀取回復清單並宣告本批範圍**：
   - 讀取本機 `RESTORE-MANIFEST.md`，篩選出當前批次中狀態為 `待處理` 的項目，先向使用者簡述本批將協助的項目與需要人工接管的節點。
3. **逐項輔助執行**：
   - 若 `iphone_list_apps` 顯示項目尚未安裝：協助開啟商店並搜尋，定位至目標項目頁面後停下或由使用者確認觸發安裝。
   - 若項目屬第 6 類（USB `FileSharing`）：確認 App 已至少開啟過一次後，依 [iphone-filesharing-transfer](../iphone-filesharing-transfer/SKILL.md) 完成結構核對並於使用者確認後執行寫回，再協助開啟 App 請使用者確認資料讀取正常。
   - 若遇到任何登入、驗證、加密備份密碼、實名認證、付款／交通卡或安全設定畫面：將該項狀態標記為 `待人工接管`，暫停並清楚提示：
     - **目前畫面**：簡述當前停在哪個步驟
     - **需要您親自完成**：具體描述單一動作（**勿在對話中貼出密碼／驗證碼**）
     - **完成後**：回覆「繼續」即可核對狀態並前進下一項
4. **批次盤點對帳**：
   - 每批結束後再次呼叫 `iphone_list_apps` 與必要畫面確認，即時把已到位項目更新為 `已完成`，並回報本批進度（已完成／待人工接管／已略過）。
5. **最終對帳與收尾**：
   - 所有批次走完後，整理一份清晰的回復結果摘要：
     - 已完成項目數與批次總覽
     - 仍待人工處理／延後處理項目
     - 確認已略過或無法回復項目（如有需要可提醒是否保留舊電腦加密冷備份供日後離線查閱）

---

## 三、無 `iphone-control` 環境之退回模式

若使用者環境未連接實機或未啟用 `iphone-control`，本 Skill 仍可完整運作：
- Agent 依據 `RESTORE-MANIFEST.md` **一次顯示一個批次**（建議每批 3–5 項）。
- 使用者每完成一批並回報結果，Agent 即刻更新清單狀態並提示下一批與應注意事項。
