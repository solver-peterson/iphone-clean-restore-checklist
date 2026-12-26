# 遊戲存檔與 USB `FileSharing` 備份／匯入指南

在未越獄的現代 iOS 上，第三方工具無法隨意把任意 App 的內部資料單獨寫回乾淨系統。是否能「單獨備份並寫回原 App」，關鍵取決於該 App **是否支援 iOS `FileSharing`（檔案共享）**。

---

## 一、遊戲存檔風險分級

### 🔴 高風險：本機存檔或無雲端服務
- **模擬器**（如 `Delta`、`PPSSPP`、`RetroArch` 等）
  - ROM 遊戲檔與存檔（`.sav` / `.dsv` / Save States）通常存放在 `Documents/`，且多數模擬器**支援 `FileSharing`**，可直接透過 USB 完整拉出，重灌後再寫回。
  - 若使用 Delta，亦可額外開啟內建 Google Drive / Dropbox 同步。
- **僅靠本機存檔的單機／解謎／獨立遊戲**（例如部分 `Rusty Lake / Cube Escape`、`Papers, Please`、`Five Nights at Freddy's` 等）
  - 多數透過 `Documents/` 本機存檔，且不支援 `FileSharing`；**乾淨重灌（不還原全機備份）後通常會從頭開始**。
  - 可前往 `設定 → [你的名字] → iCloud → 管理帳號儲存空間` 檢查哪些遊戲有獨立雲端檔。
- **已停運或改為純離線模式的周邊 App**（例如早期數碼暴龍手環 `VB Lab` 已於 2023 年停運、`Vital Bracelet Arena` 已於 2024 年轉為離線模式）
  - 無法透過雲端或新帳號恢復；若 App 內有尚未傳回實體硬體的角色／資料，抹機前務必先透過 NFC／藍牙等官方機制傳回實體裝置。

### 🟡 中風險：獨立帳號或引繼碼（不走 Game Center）
- 例如 **`Pokémon Sleep`**（需綁定 Apple ID / Google，並提前記錄 **支援編號 Support ID 與引繼碼**）
- **`Clash of Clans` 部落衝突**（確認綁定 **Supercell ID**）
- 各類日系／萬代／卡牌／線上撲克與策略遊戲（確認不是遊客 Guest 帳號，並截圖保存帳號 ID 或轉移碼；**留意切勿誤開新遊戲覆蓋舊帳號**）

### 🟢 低風險：自動雲端同步
- **Apple Arcade (`+`) 遊戲**：一般透過 Game Center / iCloud 自動同步
- **Netflix 遊戲**：綁定 Netflix 帳號
- **支援 Game Center / iCloud 雲端進度的遊戲**：重裝登入同一 Apple ID 後會自動抓取（購買的去廣告或擴充包可點「恢復購買 / Restore Purchases」）

---

## 二、哪些創作／工具類 App 容易藏本機檔案？

刪機前特別值得打開檢查的類型：
- **運動相機／攝影／錄音**：`Insta360`（`DCIM` 內 `.insv` / `.insp` / `.dng` 原檔）、`Final Cut Camera`、`Blackmagic Cam`、`Plaud` 錄音
- **剪輯草稿**：`CapCut`、`VLLO`、`開拍`、`Edits`（未輸出的草稿只存在本機，請先匯出成品影片）
- **3D 掃描**：`KIRI Engine`、`Scaniverse`、`Polycam`、`Twindo`、`Room Plan`
- **本機文件與筆記**：`PDF Expert`、`Documents`、`Obsidian`（確認 Vault 位於 iCloud Drive / Git）、`Notability`、`MindNode`
- **離線影片與加密課程播放器**：`VLC`、`Infuse`、`EVPlayer` 等（留意加密課程可能限制綁定裝置數）

---

## 三、如何單獨備份與寫回支援 `FileSharing` 的 App

### 方法 A：圖形介面（最簡單）
1. iPhone 透過 USB 連接 Mac **Finder**（或 Windows **Apple Devices**）。
2. 選擇 iPhone → 切換到 **「檔案」** 頁籤。
3. 展開目標 App（例如 `Insta360`、`Delta`、`PPSSPP`、`PDF Expert`），將裡面的資料夾直接拖到電腦保存。
4. 乾淨重灌並重裝對應 App 後，再把資料夾拖回同一個位置即可。

### 方法 B：使用 `pymobiledevice3`（速度較快、適合批量處理）

先查詢哪些已安裝 App 支援 `FileSharing`（`UIFileSharingEnabled = true`）：

```bash
pymobiledevice3 apps list --type User | python3 -c "
import sys, json
for bid, info in sorted(json.load(sys.stdin).items()):
    if info.get('UIFileSharingEnabled'):
        print(bid, '|', info.get('CFBundleDisplayName', ''))
"
```

匯出指定 App 的 `Documents/` 目錄內容至電腦：

```bash
pymobiledevice3 apps pull --documents <BUNDLE_ID> /Documents/<FOLDER> ./backup/<APP_NAME>/<FOLDER>
```

> 範例：匯出 `Delta` 的 ROM 與存檔：
> ```bash
> pymobiledevice3 apps pull --documents com.rileytestut.Delta /Documents/Cores ./backup/Delta/Cores
> pymobiledevice3 apps pull --documents com.rileytestut.Delta /Documents/Database ./backup/Delta/Database
> ```

乾淨重灌並重裝該 App 後，可將資料夾寫回：

```bash
pymobiledevice3 apps push --documents <BUNDLE_ID> ./backup/<APP_NAME>/<FOLDER> /Documents/<FOLDER>
```

*(註：使用 `pymobiledevice3` 拉取與推回多層子資料夾時，請留意不同版本可能發生 **巢狀資料夾扁平化** 或 **雙層同名嵌套**（例如 `/Documents/Folder/Folder`）。建議：1) 拉取後先比對本機與裝置端的目錄層級與檔案數；2) 推回前先用 `pymobiledevice3 apps afc --documents <BUNDLE_ID>` 檢查目標路徑，必要時先做小資料夾測試；3) 確認完全還原成功前，保留本機冷備份副本切勿刪除。)*
