# AMWin-MusicPresence｜Windows 下載與更新

AMWin 會在 Discord 桌面版顯示你正在聽的歌曲，並在 Apple Music 與 YouTube Music 之間自動切換。

**系統需求**　Windows 11 24H2 或更新版本（x64）、Discord 桌面版。支援 Apple Music 的 Microsoft Store 版與 Chrome 網頁版，以及 YouTube Music 的 Chrome 分頁與 PWA。

**[下載最新版 EXE](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases/latest/download/AMWin-MusicPresence.exe)** · [下載簽章 .sig](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases/latest/download/AMWin-MusicPresence.exe.sig) · [下載校驗檔 .sha256](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases/latest/download/AMWin-MusicPresence.exe.sha256) · [最新版說明與全部附件](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases/latest)

已安裝 AMWin？可直接使用程式內的「立即檢查更新」，無須重新安裝。

## 第一次安裝

1. 下載上方三個檔案，放進只有自己能寫入的固定資料夾。保留原檔名 `AMWin-MusicPresence.exe`、`AMWin-MusicPresence.exe.sig` 和 `AMWin-MusicPresence.exe.sha256`。
2. **首次執行前先核對 SHA-256。** 在該資料夾開啟 PowerShell，執行下方指令。若結果不是 `True` 或指令出錯，請勿執行 EXE。請回到[同一版本的發布頁](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases/latest)重新下載三個檔案。

   ```powershell
   $file = '.\AMWin-MusicPresence.exe'
   $expected = ((Get-Content -LiteralPath "$file.sha256" -Raw).Trim() -split '\s+')[0]
   (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -eq $expected
   ```

3. 啟動 Discord 桌面版，確認已允許分享活動，再執行 `AMWin-MusicPresence.exe`。不需要系統管理員權限。雙擊系統匣的 AMWin 圖示即可開啟設定。
4. 使用 YouTube Music 時，請在「一般」開啟「Chrome 安裝精靈與修復」，按「開始設定」，依指示在播放音樂的 Chrome 設定檔載入擴充功能。詳見[設定與排錯指南](https://github.com/kkbox2a/AMWin-MusicPresence#readme)。

## 既有使用者與自動更新（OTA）

- **自動檢查**　啟用「啟動時檢查更新，之後每 12 小時檢查一次」。需要立刻更新時，按「立即檢查更新」。
- **自動安裝**　如要允許程式自行換檔及重啟，勾選「自動安裝已簽章的更新並重啟（含測試版）」。希望逐次確認的使用者可保留自動檢查，取消勾選自動安裝。
- **從舊版升級**　早於 v1.11.5 的版本會先從原倉庫取得 v1.11.5 過渡版。重啟後，過渡版會從本倉庫檢查後續更新。請讓程式完成兩段更新，無須手動更換金鑰或更新網址。

### 簽章與舊版檔案

SHA-256 可用來核對下載內容。自動更新時，AMWin 另以內嵌公鑰驗證版本標籤、執行檔雜湊與獨立的 RSA-PSS/SHA-256 簽章（`.sig`），並核對檔案版本。這套簽章用於 AMWin 更新驗證，EXE 未附 Windows Authenticode 簽章。

本倉庫僅保留最新版 EXE 供下載。歷史版本仍保留簽章、校驗檔與對應原始碼，讓已安裝的程式可補回遺失的簽章，也方便核對歷史版本。原倉庫另保留 v1.11.5 供舊版過渡。全新安裝請使用本頁上方的最新版。

## 原始碼與問題回報

本倉庫專供發行。需要特定版本的完整程式碼時，請在[該版本的 Assets](https://github.com/kkbox2a/AMWin-MusicPresence-Releases/releases) 選擇 `source-<提交編號>.zip`。GitHub 自動產生的 `Source code` 壓縮檔只包含這個發行倉庫的內容。

[原始碼倉庫](https://github.com/kkbox2a/AMWin-MusicPresence) · [版本紀錄](https://github.com/kkbox2a/AMWin-MusicPresence/blob/main/CHANGELOG.md) · [回報問題](https://github.com/kkbox2a/AMWin-MusicPresence/issues)

## 授權、原作者與贊助

AMWin-MusicPresence 由 kkbox2a 從 [PKBeam 的 AMWin-RP v1.6.3](https://github.com/PKBeam/AMWin-RP/tree/v1.6.3) 修改，採用 [GPL-3.0](LICENSE)。內附的 [Discord RPC](https://github.com/kkbox2a/AMWin-MusicPresence/blob/main/ThirdParty/DiscordRPC/README.md) 源自 Lachee 的 discord-rpc-csharp，保留其 [MIT 授權與著作權聲明](https://github.com/kkbox2a/AMWin-MusicPresence/blob/main/ThirdParty/DiscordRPC/LICENSE)。

原始碼倉庫的 [Ko-fi 贊助連結](https://ko-fi.com/PKBeam) 指向上游 AMWin-RP 原作者 **PKBeam**，款項由原作者收取。

[技術架構與回歸測試](https://github.com/kkbox2a/AMWin-MusicPresence/blob/main/TECHNICAL_DOCS.md) · [OTA 信任過渡與發布規範](https://github.com/kkbox2a/AMWin-MusicPresence/blob/main/OTA-TRANSITION.md)
