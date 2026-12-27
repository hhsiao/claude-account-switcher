<div align="center">

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文

> [!IMPORTANT]
> **請使用原作者的版本：[SnlperStripes/claude-account-switcher](https://github.com/SnlperStripes/claude-account-switcher)。** 這個 repo 只是我自己的一份複本：我等不及 [#104](https://github.com/SnlperStripes/claude-account-switcher/issues/104) 的修正，就自己改了一份給自己用。它不為其他人維護，建議大家還是使用原作者的版本。這個修正會以 pull request 的方式提給原專案。

> [!NOTE]
> **這是 hhsiao 對 [SnlperStripes/claude-account-switcher](https://github.com/SnlperStripes/claude-account-switcher) 的個人 fork。** 0.7.3.1 已同步上游 0.7.3，原先的 Remote Control 標題修正（#104）已納入上游，並新增選單開關。
>
> 本 fork 從[自己的 releases](https://github.com/hhsiao/claude-account-switcher/releases)檢查更新，第四段版本號代表 fork 的修訂。舊版 0.7.103 的更新程式不支援四段版本號，請結束切換器，從 fork 的 release 下載對應的新版本並手動取代執行檔。帳號及設定仍保留在資料夾。其餘 README 說明上游專案及其套件管理員項目。

> 以下內容由原作者的簡體中文 README 轉成繁體中文，用語可能仍有中國大陸慣用說法。

<img src="assets/banner.svg" width="880" alt="Claude 帳號切換器：一鍵切換 Claude 桌面端帳號，無需信箱驗證碼，聊天也會一起帶過去。">

[![最新版本](https://img.shields.io/github/v/release/SnlperStripes/claude-account-switcher)](https://github.com/SnlperStripes/claude-account-switcher/releases/latest)
[![下載次數](https://img.shields.io/github/downloads/SnlperStripes/claude-account-switcher/total)](https://github.com/SnlperStripes/claude-account-switcher/releases)
[![測試](https://github.com/SnlperStripes/claude-account-switcher/actions/workflows/test.yml/badge.svg)](https://github.com/SnlperStripes/claude-account-switcher/actions/workflows/test.yml)
[![授權條款：Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
![Windows | macOS | Linux](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

**在系統匣裡隨時看到 Claude 用量。額度用完，就切到下一個帳號繼續工作。一鍵切換，無需信箱驗證碼。**

這是一個 Claude 桌面應用的系統匣工具，一個帳號或多個帳號都適用。

**多個帳號：** 約十秒內切換登入帳號，讓切換後的帳號繼續看到 Claude Code 聊天，並同時顯示所有帳號的即時用量。

**一個帳號：** 它就是一個用量監視器。系統匣圖示是一個圓環，隨 5 小時用量逐漸填滿（帳號沒有 5 小時額度時隨每週用量）；選單顯示 5 小時用量和每週用量，以及各自的重置時間。

**登入憑證儲存在本機。** Token 保留 Claude 原有的加密形式，只會傳送到 `api.anthropic.com`。

[![下載 Windows 版](https://img.shields.io/badge/下載_Windows_版-.exe-2ea44f?style=for-the-badge)](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-windows-amd64.exe)
[![下載 macOS 版](https://img.shields.io/badge/下載_macOS_版-universal-555555?style=for-the-badge)](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-macos)
[![下載 Linux 版](https://img.shields.io/badge/下載_Linux_版-x64_測試版-555555?style=for-the-badge)](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-linux-amd64)

[安裝](#安裝) · [首次使用](#首次使用) · [自動切換](#自動切換) · [工作原理](#工作原理) · [常見問題](#常見問題) · [故障排除](#故障排除)

<img src="assets/demo.gif" width="720" alt="示範：5 小時額度用完，從系統匣選擇另一個帳號，Claude 以該帳號重啟，同一個聊天繼續進行">

本專案為非官方工具，與 Anthropic 無隸屬關係，也未獲得其認可。

</div>

---

## 它解決什麼問題

Claude 只在你主動去看時才顯示用量。想知道 5 小時或每週額度還剩多少，需要開啟 Claude 設定中的用量頁面，而頁面一關，看到的數字就過時了。

如果你有兩個帳號，情況更麻煩。當其中一個額度用完時，在桌面應用中手動切換通常需要：

1. **退出登入。** 原有登入狀態會因此失效，下次還要從頭登入。
2. **輸入另一個信箱並等待驗證碼。** 如果使用隱私轉發信箱，還可能需要開啟其他應用查詢郵件。
3. **重新找到正在進行的工作。** Claude 按帳號儲存 Claude Code 聊天列表；聊天內容仍在本機磁碟上，但切換後側邊欄不再顯示。
4. **猜測哪個帳號還有剩餘額度。** 應用只顯示當前登入帳號的用量。

這個工具把這些步驟整合到系統匣選單中。

## 主要功能

🔑 **保留各帳號的登入狀態。** 切換離開當前帳號時儲存登入狀態，切回來時恢復。每個帳號首次新增時需要驗證碼，之後只要登入憑證仍有效，就無需再次驗證。

⚡ **一鍵切換。** 右鍵點選系統匣圖示，選擇目標帳號。Claude 退出、登入狀態被替換，Claude 再重新啟動。其他應用設定保持原樣。

💬 **聊天和專案隨帳號切換。** Claude 啟動前，切換器把其他帳號的聊天列表條目匯入目標帳號。開啟之前的聊天即可繼續。專案分組也會同步，已刪除的聊天不會被重新匯入。定時任務同樣共享，每個任務只在當前登入的帳號中執行一次，不會因每次切換而再次執行。

📊 **一眼看到用量，一個帳號或多個帳號都可以。** 系統匣圓環隨當前帳號的 5 小時用量填充，帳號沒有 5 小時額度時隨每週用量填充：通常為綠色，達到 75% 時變橙色，達到切換閾值時變紅色。滑鼠懸停在圖示上可檢視帳號和用量。選單即時顯示每個已儲存帳號的 5 小時用量和每週用量，以及各自的重置時間，例如 `5小時 20%，21:20 重置`。達到切換閾值後顯示為 `5小時 98%，21:20 才重置`。如果伺服器沒有為某個帳號報告 5 小時額度，選單隻顯示它的每週額度。時間使用 24 小時制和本地時區。

▶️ **從 Claude 停下的地方繼續。** 切換會重啟 Claude，正在進行的聊天會停住。切換器會識別哪些聊天正在回覆中，並在一個小視窗中詢問哪些需要繼續。Claude 隨後會在新帳號中自動繼續勾選的聊天。

🔄 **可選的自動切換。** 預設關閉。開啟後，當前帳號的用量超過 96% 時，自動切換到剩餘額度最多的帳號。閾值也可選 90%、94%、98%，或在“自定義…”中輸入任意整數百分比。另一個開關會切換到周額度即將重置、但大部分尚未使用的帳號，避免這部分額度浪費。

🔔 **在關鍵時刻通知你。** 當前帳號額度快用完且不會自動切換時、額度重置後又有餘量時、自動切換之後，以及某個帳號登入失效時，會彈出桌面通知。詳見[通知](#通知)。

🌏 **中文介面。** Windows、macOS 或 Linux 的首選顯示語言為簡體中文時，選單和視窗自動顯示中文。詳見[介面語言](#介面語言)。

## 實測結果

以下資料來自首次在 Windows 11、Microsoft Store 版 Claude 上執行時的日誌：

| 操作 | 耗時或結果 |
| --- | --- |
| 新增第二個帳號，包含輸入信箱驗證碼 | 44 秒 |
| 識別新登入、匯入缺少的聊天、重啟 Claude | 9 秒 |
| 點選切換帳號，到 Claude 再次啟動 | 9 秒 |
| 真實 `config.json` 經過讀取再寫回 | 位元組完全一致 |

## 安裝

下載適合你係統的檔案並執行即可，無需安裝執行時。

| 平臺 | 下載 | 狀態 |
| --- | --- | --- |
| 🪟 Windows 10/11 | [`claude-account-switcher-windows-amd64.exe`](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-windows-amd64.exe)，或使用下方的 winget / Scoop | 穩定版 |
| 🍎 macOS（通用版） | [`claude-account-switcher-macos`](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-macos) | 支援 Apple 晶片，Intel 尚未測試 |
| 🐧 Linux x64 | [`claude-account-switcher-linux-amd64`](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-linux-amd64) | 測試版 |
| 🐧 Linux arm64 | [`claude-account-switcher-linux-arm64`](https://github.com/SnlperStripes/claude-account-switcher/releases/latest/download/claude-account-switcher-linux-arm64) | 測試版 |

啟動後可在選單中開啟 **開機時啟動**。程式沒有主視窗；Windows 使用者請在工作列右下角的系統匣區域查詢圓環圖示，必要時展開隱藏的圖示。

每個釋出檔案旁都有對應的 `.sha256` 檔案，可用於校驗下載內容。釋出檔案沒有程式碼簽名，首次啟動可能遇到系統提示，處理方法見下方對應平臺。

### Windows

支援 Microsoft Store 版和直接下載安裝的 Claude。也可以使用 winget 安裝，之後透過 `claude-account-switcher` 啟動：

```powershell
winget install SnlperStripes.ClaudeAccountSwitcher
```

也可以用 [Scoop](https://scoop.sh) 安裝：

```powershell
scoop install https://raw.githubusercontent.com/SnlperStripes/claude-account-switcher/main/packaging/scoop/claude-account-switcher.json
```

首次啟動時 SmartScreen 可能顯示“Windows 已保護你的電腦”，點選“更多資訊”，再選擇“仍要執行”。

### macOS

同時支援 Apple Silicon 和 Intel。下載的檔案還沒有執行許可權，並受 Gatekeeper 限制。在檔案所在目錄執行一次：

```bash
chmod +x claude-account-switcher-macos && xattr -d com.apple.quarantine claude-account-switcher-macos
```

首次執行會詢問一次是否允許讀取鑰匙串中的“Claude Safe Storage”，這是 Claude 加密登入憑證所用的金鑰。已有使用者在 Apple 晶片的 Mac 上使用，參見 [macOS 14.5](https://github.com/SnlperStripes/claude-account-switcher/issues/97) 和 [macOS 27.2](https://github.com/SnlperStripes/claude-account-switcher/issues/110) 的測試報告。目前沒有 Intel Mac 的回報，歡迎提交 [macOS 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=macos_report.yml)。

### Linux（測試版）

需要先安裝官方的 Claude 桌面版 Linux 測試版（Ubuntu 22.04+ 或 Debian 12+，從 Anthropic 的 apt 軟體源安裝，軟體包名為 `claude-desktop`，參見 [Claude 的 Linux 指南](https://code.claude.com/docs/en/desktop-linux)）。然後在儲存檔案的目錄新增執行許可權，再啟動程式：

```bash
chmod +x claude-account-switcher-linux-amd64
```

- 系統匣使用 AppIndicator（StatusNotifierItem）協議。Ubuntu 自帶桌面和 KDE Plasma 支援該協議；原版 GNOME 需要安裝 “AppIndicator and KStatusNotifierItem Support” 擴充套件。
- 自定義閾值和詢問繼續哪些聊天的視窗使用 `zenity` 或 `kdialog`，安裝其中之一即可。
- 登入金鑰儲存在桌面金鑰環中（GNOME Keyring 或 KDE Wallet）。查詢用量需要金鑰環處於解鎖狀態，通常登入後即已解鎖。
- 測試版：移植作者已在 Ubuntu 24.04 上配合官方 Claude 桌面測試版執行過。Debian、其他 Ubuntu 版本和其他桌面環境尚未測試，歡迎提交 [Linux 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=linux_report.yml)。

## 首次使用

1. 先在 Claude 桌面端登入，再啟動切換器。它會在一分鐘內識別當前帳號。
2. 點選 **新增帳號…**。切換器儲存當前帳號的登入狀態，重啟 Claude 並顯示登入頁面。
3. 登入第二個帳號。切換器識別成功後會再次重啟 Claude，以匯入其他帳號的聊天列表。

之後，點選系統匣選單中的帳號即可切換。如果只有一個帳號，完成第 1 步就夠了：圓環和選單會從此顯示它的用量，之後隨時可以再新增第二個帳號。

> [!IMPORTANT]
> **切換帳號時，請使用切換器，不要在 Claude 中點選“退出登入”。** 退出登入會讓 Anthropic 撤銷該憑證，切換器儲存的副本也會隨之失效。此時帳號會顯示“登入已失效，請重新新增”，需要透過“新增帳號…”重新登入。
>
> 一段時間未使用的帳號可能會顯示“一段時間未使用，切換到該帳號即可更新”。它仍處於登入狀態：下次切換到它時，Claude 會自動續期登入，用量也會重新顯示。

## 介面語言

選單和視窗跟隨系統的首選顯示語言：簡體中文（zh-CN、zh-SG、zh-Hans）顯示中文，其他語言顯示英文。在 Linux 上依次讀取環境變數 `LANGUAGE` 和 `LANG`，例如 `LANG=zh_CN.UTF-8` 即顯示中文。日誌始終為英文。

如果想固定使用某種語言，請退出切換器，在資料資料夾的 `state.json` 中加入 `"language": "zh-CN"` 或 `"language": "en"`，再啟動程式。這個設定在更新和開機啟動後依然有效。

## 自動切換

選單中有三個開關，預設均關閉：

- **額度快用完時自動切換：** 當前帳號快滿時，切換到剩餘額度最多的帳號。
- **自動用掉即將重置的周額度：** 切換到周額度即將重置、但大部分尚未使用的帳號，避免這部分額度浪費。
- **單個模型的周額度快用完時也自動切換：** 把單個模型（如 Fable）的周額度當作一項獨立的額度。只要套餐有這項額度，選單就會在 5 小時和本週用量旁顯示它。開啟後，這項額度快滿時也會自動切換，並且兩種切換都只會切到該額度仍有餘量的帳號。一個帳號有多項這類額度時，以最滿的一項為準。

切換會重啟 Claude。正在生成的回覆會停住，Claude 會在另一個帳號中繼續，詳見[切換時正在進行的聊天](#切換時正在進行的聊天)。

Anthropic 的條款並不禁止擁有多個帳號，但禁止“繞過我們的任何系統或保護措施”。自動切換是否適合你使用帳號的方式，需要你自己判斷，因此這些開關都預設關閉。

<details>
<summary><b>額度快用完時，何時自動切換</b></summary>

必須同時滿足以下條件：

| 條件 | 原因 |
| --- | --- |
| 當前帳號的 5 小時或每週用量達到閾值 | 預設 96%，在達到 100% 前切換 |
| 候選帳號的兩項用量都低於“閾值減 10 個百分點” | 避免切到同樣快滿的帳號；預設要求低於 86% |
| 伺服器為候選帳號報告了 5 小時或每週額度；開啟“單個模型的周額度快用完時也自動切換”時，單個模型的周額度也算 | 沒有報告任何額度的帳號顯示為 0%，但實際上什麼都沒測到 |
| 當前帳號的資料在最近 5 分鐘內查詢過，候選帳號在最近 15 分鐘內查詢過 | 避免根據過時資料決策 |
| 距離上次切換至少 10 分鐘 | 避免來回切換 |
| Claude 正在執行 | 自動切換不會開啟已經關閉的 Claude |

候選帳號按 `max(5 小時用量, 每週用量)` 比較，選擇該值最低的帳號。

</details>

<details>
<summary><b>自動用掉即將重置的周額度，何時切換</b></summary>

周額度重置後，上一週期未使用的額度不會保留。開啟此功能後，還需滿足：

| 條件 | 原因 |
| --- | --- |
| 其他帳號的周額度將在 24 小時內重置 | 這是即將失效的額度 |
| 該帳號的周用量不超過 50% | 剩餘額度較多，值得切換 |
| 該帳號的 5 小時和每週用量均低於“閾值減 10 個百分點” | 確保它當前確實可用 |
| 當前帳號本身不屬於同樣即將重置且用量較低的情況 | 當前帳號的剩餘額度同樣有價值 |
| 最近 5 小時內沒有手動切換 | 尊重你自己的選擇 |
| 最近 15 分鐘內沒有 Claude Code 聊天寫入 | 這種切換不緊急，等空閒時再進行 |

上述資料新鮮度、冷卻時間和 Claude 正在執行的要求同樣適用。多個帳號符合條件時，選擇最早重置的帳號。兩個開關同時開啟時，“額度快用完”的切換優先。

切換到某個帳號以用掉其周額度後，程式會一直回到這個帳號，直到它的周額度重置；即使用量隨後超過 50% 也是如此。若其 5 小時額度用完，普通自動切換可以暫時離開，等 5 小時視窗重置後再返回。手動切換會結束這種狀態。

每次自動切換後，選單頂部會在 12 小時內顯示原因，例如“已於 03:12 自動切換，在 18:00 重置前用掉此帳號的周額度”。

自動切換失敗時，例如 Claude 沒有退出，兩個開關都會等 10 分鐘再試，所有平臺都是如此，因為每次嘗試都會重啟 Claude。重啟切換器會結束這段等待。

</details>

## 通知

以下情況切換器會發出桌面通知：

- 當前帳號額度快用完，而自動切換未開啟或沒有可切換的帳號時，同時告訴你哪個帳號剩餘額度最多；
- 當前帳號，或在當前帳號已滿時的其他帳號，重置後又有額度了；
- 自動切換把 Claude 切到了另一個帳號，並說明原因；
- 某個帳號登入已失效，需要重新“新增帳號…”。

每種通知在狀態變化時只發一次，不會每次檢查都發。在 Windows 上，通知來自切換器的系統匣圖示，並遵循“請勿打擾”。在選單中取消勾選“通知”即可關閉。

## 切換時正在進行的聊天

Claude 必須退出才能切換，因此所有正在寫回復或執行工具的 Claude Code 聊天都會停住。Claude 再次啟動前，會彈出一個視窗列出這些聊天：

<img src="assets/resume-dialog.png" width="462" alt="詢問哪些停住的聊天要繼續的視窗（英文介面截圖）：三個聊天，顯示標題和專案資料夾，全部勾選，帶倒計時條，以及“不繼續”和“繼續 3 個聊天”按鈕">

- 每個聊天顯示標題和專案資料夾，預設全部勾選。
- **繼續** 讓 Claude 繼續勾選的聊天。**不繼續**、按 Esc 或關閉視窗則讓它們全部停在原處。
- 如果 30 秒內無人回應，所有聊天都會繼續，這樣夜間的自動切換不會讓工作停下。點選任意核取方塊會停止倒計時。

Claude 重新啟動後，會向每個勾選的聊天傳送“The app was quit while you were working. Please continue from where you left off.”，聊天隨即在切換後的帳號中繼續。這是 Claude 自己在重啟後繼續工作的方式，切換器只負責告訴它要繼續哪些聊天。

<details>
<summary><b>切換器如何知道哪些聊天正在進行</b></summary>

&nbsp;

就在 Claude 退出前，切換器讀取最近 30 分鐘內有寫入的每個 Claude Code 對話的末尾。如果最後一條訊息是 Claude 尚未回答的提問或工具結果，或者是一次工具呼叫，這個聊天就算正在進行。回覆已完成但仍有後臺代理在工作的聊天也算，因為重啟會停掉該代理，之後沒有任何東西會開啟這個聊天的下一輪：該代理在 `subagents/agent-*.meta.json` 中的記錄為 `"requestShape": "background"`，且還沒有 `"finished": true`，且其對話在最近 30 分鐘內有寫入。其他已完成的回覆或你自己停止的回覆不算。只在等待自己用 `CronCreate` 設定的定時任務的聊天也不算：這種任務不會在磁碟上留下記錄，並且會隨 Claude 退出而結束，所以切換後需要手動讓這個聊天繼續。退出可能要花一些時間，所以 Claude 退出後，切換器會再讀一遍這期間正在進行的聊天新寫入的內容。如果新寫入的最後一條訊息是模型結束本輪的回覆（停止原因為 `end_turn`、`stop_sequence`、`max_tokens` 或 `refusal`，與上面判斷回覆已完成時相同），這個聊天就沒有被打斷，不會被繼續。其他情況都仍算被打斷，包括 Claude 退出時停止聊天所寫的說明。

對每個保持勾選的聊天，切換器會在目標帳號的聊天條目中寫入 Claude 自己在回覆中途退出時留下的標記（`interruptedByQuitAt`），並從其他帳號的副本中移除該標記，避免同一個聊天被繼續兩次。Claude 會在重啟後 24 小時內繼續帶有標記的聊天；在此期間無法繼續的聊天會停在原處。

在 Windows 上，這個視窗使用 WebView2 繪製，Windows 11 和較新的 Windows 10 已自帶。沒有 WebView2 時，會改用普通的 Windows 對話方塊詢問同樣的問題。在 macOS 上使用 WebKit。在 Linux 上則是 `zenity` 或 `kdialog` 對話方塊。

</details>

## Remote Control 標題

Remote Control 工作階段屬於啟動它的帳號，因此切換後，Claude 會為每個開啟 Remote Control 的聊天啟動新的工作階段。新工作階段原本可能顯示為 `Chat on <電腦名稱>` 或第一則訊息。

切換器在啟動時、每三分鐘以及每次切換後，檢查目前帳號最近 14 天內有變動的聊天，透過 `api.anthropic.com` 使用該帳號自己的登入憑證，將工作階段標題與聊天同步。沒有 Remote Control 的聊天不會產生請求；執行期間已正確命名的工作階段不再查詢。

在 claude.ai 或手機上修改的標題，可能會於下次啟動時改回桌面聊天標題。取消勾選選單中的 **Name Remote Control sessions like their chats** 即可關閉此功能。

## 終端中的 Claude Code

預設關閉。勾選“終端中的 Claude Code 也一起切換”後，每次切換（無論手動還是自動）都會把 `claude` 命令也切換到同一個帳號，讓桌面應用和終端始終使用同一個帳號。目前僅支援 Windows 和 Linux：在 macOS 上，Claude Code 把登入資訊儲存在鑰匙串中，切換器不會改動。

每個帳號需要在 Claude Code 中登入一次：先把桌面應用切換到該帳號，然後在 Claude Code 中執行 `/login`（或 `claude auth login`），用同一個帳號登入。切換器會儲存這份登入資訊的副本，以後每次切換到該帳號時自動放回。帳號還沒有副本時，選單頂部會給出提示。

- 在 Claude Code 中更換帳號時請直接使用 `/login`，不要先執行 `/logout`。`/logout` 會弔銷登入，切換器儲存的副本也會隨之失效。
- 正在執行的 `claude` 會自行讀取更換後的登入資訊，無需重啟。
- 如果 Claude Code 登入的是切換器中沒有的帳號，切換器不會改動它。
- `ANTHROPIC_API_KEY`、`CLAUDE_CODE_OAUTH_TOKEN` 以及 Claude Code 中優先順序高於 `/login` 的其他憑證，會覆蓋切換後的登入。
- 桌面應用內的 Code 標籤頁始終使用應用自己的帳號，不需要這個選項。

## 工作原理

切換器儲存和恢復各帳號的登入狀態，在帳號之間複製聊天列表、專案分組與定時任務，並從 `api.anthropic.com` 讀取用量。每次切換前會備份 Claude 的相關檔案，其他 Claude 設定保持原樣。

<details>
<summary><b>會訪問哪些檔案，如何處理</b></summary>

Claude 的資料目錄因系統和安裝方式而異：

| 平臺 | 資料目錄 |
| --- | --- |
| Windows，Microsoft Store 版 | 從 2.42304 起為 `%LOCALAPPDATA%\Claude-Data\claude_<id>`；舊版為 `%LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Roaming\Claude` |
| Windows，直接下載安裝 | `%APPDATA%\Claude` |
| macOS | `~/Library/Application Support/Claude` |
| Linux，官方 Claude 桌面版 | `~/.config/Claude` |

| 資料 | 位置 | 切換器的處理方式 |
| --- | --- | --- |
| 登入 Token | `config.json` 中的 `oauth:tokenCacheV2`、`oauth:tokenCache`、`lastKnownAccountUuid` | 儲存和恢復這三個欄位，其他欄位不動。如果 `config.json` 或 Claude 留在 `config.json.journal` 中的最後一次儲存裡還有別的 Token 快取（`oauth:tokenCache…`，Claude 更新後可能會新增），切換會取消。Claude 其他的 `oauth:` 狀態保持原樣 |
| 網頁登入會話 | `Network/Cookies`，部分版本位於資料目錄根部 | Claude 關閉後儲存和恢復該檔案及其 journal 檔案 |
| 聊天列表 | `claude-code-sessions/<account>/<organization>/local_<id>.json` | 補充缺失條目，更新較舊的條目。保留各帳號自己的 Remote Control 工作階段、星號及連接器；新匯入的條目不帶這些內容 |
| 已封存聊天 | `isArchived`、`archiveSetAtMs`、`archivedInTerminalAtMs`、`archived-sessions.idx` | 帳號之間同步封存或取消封存，依最新封存或活動時間判斷 |
| 已刪除聊天 | 條目旁的 `deleted_<id>` | 同步刪除，除非在另一帳號於刪除後繼續使用。被移除的條目備份於 `removed-chats/<account>/<organization>`；不修改 `~/.claude/projects` 中的對話本身 |
| 定時任務 | `claude-code-sessions/<account>/<organization>/scheduled-tasks.json` | 讓所有帳號使用同一份任務列表。切換離開的帳號儲存著你最新的修改；各副本的執行時間會合並，在一個帳號中已執行的時段不會在下一個帳號中再次執行。在某個帳號中刪除的任務會從所有帳號中移除。在兩個帳號中分別建立的同一任務（名稱和時間相同）只保留一份，即最近編輯過提示詞的那份 |
| 專案分組 | `local-agent-mode-sessions/<account>/<organization>/spaces.json` | 新增缺失專案、更新較舊的專案，從不刪除。不復制另一個組織的 claude.ai 專案連結，在某個帳號中刪除的專案也不會被複制回來 |
| 因切換而停住的聊天 | 其 `local_<id>.json` 中的 `interruptedByQuitAt` | 為你選擇繼續的聊天寫入 Claude 自己的退出標記，並從其他帳號的副本和你取消勾選的聊天中移除 |
| Claude 最後一次儲存的設定 | `config.json.journal` | 切換前，若 Claude 下次啟動時會採用它且它是有效的 JSON，就先把它寫入 `config.json`；其他日誌都會被刪除。它不是切換器認識的格式時，或者這期間 Claude 又被啟動或儲存了設定時，切換會取消，兩個檔案都保持原樣 |
| 聊天正文 | `~/.claude/projects` | 讀取最近 30 分鐘內有寫入的對話末尾，判斷哪些聊天正在回覆中。從不寫入。這些內容本來就由所有帳號共享 |
| Claude Code 登入資訊（僅在開啟終端選項時） | `~/.claude/.credentials.json` 中的 `claudeAiOauth` 及該 claude.ai 帳號的其他欄位；`~/.claude.json` 中的 `oauthAccount`。設定了 `CLAUDE_CONFIG_DIR` 時，兩個檔案都位於該目錄中 | 把當前欄位複製到切換器的資料夾，放入新帳號已儲存的欄位，並像 `/login` 一樣清除該檔案中與帳號相關的快取。操作期間持有 Claude Code 自己重新整理 Token 時使用的鎖。MCP 伺服器的 Token 和其他欄位保持不動。兩次切換之間只讀取這些檔案，用來保持當前登入帳號的副本為最新 |

**退出 Claude。** 在 Windows 上，切換器像安裝程式那樣通知 Claude 的視窗“Windows 正在關閉此應用”，Claude 會在一兩秒內退出。普通的關閉請求只會把 Claude 隱藏到系統匣。如果 20 秒後 Claude 仍在執行，會被強制結束。
在 macOS 上，切換器像 Claude 選單中的“退出”一樣請求它退出。如果有聊天或後臺命令正在執行，Claude 會先詢問是否停止它們。切換器最多等待一分鐘讓你回答，從不強制結束 Claude：如果那時 Claude 仍在執行，這次切換就會取消，選單中會說明原因。如果之後你在 Claude 的詢問中選擇退出，Claude 會保持關閉，請自己啟動它。

每次切換前會備份 `config.json`、`config.json.journal` 和 Cookie 儲存，保留最近 10 份。任何一步失敗時都會恢復備份，並在選單頂部顯示錯誤。如果恢復也失敗，Claude 會保持關閉，不會在只恢復了一半的檔案上啟動，選單會給出備份資料夾的位置。開啟終端選項後，Claude Code 的兩個檔案在改動前會備份到 `cli-backups`，保留最近 10 份；替換失敗時會把改動過的內容放回原樣。

**用量。** 程式使用 Claude 自己的金鑰在記憶體中解密已儲存的 Token 快取：Windows 使用 DPAPI，macOS 使用鑰匙串，Linux 使用桌面金鑰環。隨後請求帳號資訊和用量介面。當前帳號每兩分鐘查詢一次，達到 85% 後每分鐘一次；其他帳號每十分鐘一次。介面按帳號限流，而 Claude 本身也會輪詢，因此收到 `429` 後會按伺服器要求等待，或逐步退避，最長 30 分鐘。等待期間保留最近的結果。Claude 的 Token 大約可用一個月，因此已儲存但未登入的帳號也能持續顯示即時用量。

**更新。** 程式每天向 GitHub 查詢一次最新版本號，不附帶任何帳號資訊。有新版本時，選單頂部會提示；點選後會下載檔案、核對釋出的 SHA-256 校驗值、替換當前程式並重新啟動。切換器自己下載的檔案不會觸發 SmartScreen 或 Gatekeeper 警告。失敗時會開啟下載頁面。直接啟動新下載的版本也可以：它會等舊版本完成正在進行的切換後接管。winget 使用者可執行 `winget upgrade SnlperStripes.ClaudeAccountSwitcher`。若要關閉查詢，請退出切換器，在 `state.json` 中加入 `"noUpdateCheck": true`，再啟動程式。

**從 Claude 內啟動。** 從 Claude 內啟動的程式，例如 Claude Code 終端，會在 Claude 退出時被一起關閉；較舊的 Store 版還會讓它們看到重定向後的 AppData 目錄。切換器會檢測這種情況，並透過 Explorer 重新啟動自身，以訪問真實檔案，並且不會隨 Claude 一起退出。

</details>

## 你的資料

| 專案 | 說明 |
| --- | --- |
| 已儲存的登入、狀態、備份和日誌 | 位於 `~/.claude-account-switcher`（Windows 為 `%USERPROFILE%\.claude-account-switcher`），可透過選單中的“開啟資料資料夾”進入。在 Windows 上，其中的 `webview` 是詢問繼續哪些聊天的視窗所用的 WebView2 配置 |
| Token | 桌面應用的 Token 按 Claude 原有加密形式儲存，從不寫成明文，只傳送到 `api.anthropic.com` |
| Claude Code 的 Token（僅在開啟終端選項時） | 按 Claude Code 在 Windows 和 Linux 上自己的方式儲存：只有你的使用者可讀的明文 JSON，位於 `accounts/<id>/cli.json` 和 `cli-backups`。切換器從不傳送、也從不重新整理它們。關閉該選項即停止這一切；刪除這些檔案即可移除副本 |
| 網路訪問 | `api.anthropic.com` 用於帳號資訊、用量及 [Remote Control 標題](#remote-control-標題)。`api.github.com` 每天一次用於查詢最新版本號，可在 `state.json` 中用 `"noUpdateCheck": true` 關閉。只有點選更新時才會訪問 `github.com` |
| 移除帳號 | 退出切換器，刪除 `accounts/` 下對應的資料夾，以及 `state.json` 中的對應條目 |
| 解除安裝 | 關閉“開機時啟動”，退出程式，刪除可執行檔案和資料資料夾 |

## 命令列

| 命令 | 作用 |
| --- | --- |
| `claude-account-switcher -status` | 列印所有已儲存帳號及其用量，然後退出 |
| `claude-account-switcher -status -json` | 以一個 JSON 物件列印同樣的內容，方便指令碼和狀態列使用。單獨使用 `-json` 效果相同 |
| `claude-account-switcher -version` | 列印版本號，然後退出 |

JSON 中的重置時間採用 RFC 3339 格式。還沒有重置時間的限額（例如尚未使用的 5 小時視窗）不包含重置欄位。伺服器沒有報告 5 小時額度的帳號帶有 `"noSession": true`，沒有每週額度的帳號帶有 `"noWeekly": true`。

## 構建

需要 Go 1.26 或更新版本。

```bash
go vet ./...
go test ./...
go build -ldflags "-H=windowsgui -s -w" -o claude-account-switcher.exe .   # Windows
CGO_ENABLED=1 go build -o claude-account-switcher .                        # macOS
CGO_ENABLED=0 go build -ldflags "-s -w" -o claude-account-switcher .       # Linux
```

標準庫之外的依賴：[`fyne.io/systray`](https://github.com/fyne-io/systray) 提供系統匣圖示；詢問繼續哪些聊天的視窗在 Windows 上使用 [`jchv/go-webview2`](https://github.com/jchv/go-webview2)，在 macOS 上使用 [`webview/webview_go`](https://github.com/webview/webview_go)。Windows 還使用 `golang.org/x/sys`。Linux 上使用 [`godbus/dbus`](https://github.com/godbus/dbus) 從桌面金鑰環讀取登入金鑰。

## 常見問題

點選問題即可展開答案。

### 🔀 切換帳號

<details>
<summary><b>Claude 桌面端能同時登入兩個帳號嗎？</b></summary>

桌面端一次只能使用一個帳號。這個工具儲存每個帳號的登入狀態，並在約十秒內切換，無需驗證碼。

</details>

<details>
<summary><b>如何不退出登入就切換帳號？</b></summary>

安裝切換器，透過“新增帳號…”分別新增每個帳號一次，之後從系統匣選單選擇帳號即可。

</details>

<details>
<summary><b>切換後，Claude Code 聊天會怎樣？</b></summary>

它們會一起過來。切換器把其他帳號的聊天列表和專案分組匯入目標帳號，你之前的聊天會出現在側邊欄中，可以繼續進行。每個帳號保留自己的 Remote Control 工作階段、星號和連接器。

</details>

<details>
<summary><b>切換時 Claude 正在寫的回覆會怎樣？</b></summary>

回覆會停住，因為 Claude 必須重啟。Claude 再次啟動前，切換器會詢問哪些停住的聊天需要繼續，Claude 會在新帳號中自動繼續它們。詳見[切換時正在進行的聊天](#切換時正在進行的聊天)。

</details>

<details>
<summary><b>達到 Claude 用量限制後怎麼辦？</b></summary>

切換到還有額度的帳號，或開啟“額度快用完時自動切換”。詳見[自動切換](#自動切換)。

</details>

<details>
<summary><b>會切換終端中的 Claude Code CLI 帳號嗎？</b></summary>

開啟後會，支援 Windows 和 Linux。勾選“終端中的 Claude Code 也一起切換”後，每次切換都會把 `claude` 命令也切換到同一個帳號，讓桌面應用和終端始終使用同一個帳號。該選項預設關閉，每個帳號需要先在終端中執行一次 `/login`，詳見[終端中的 Claude Code](#終端中的-claude-code)。macOS 暫不支援。

</details>

### 📊 用量

<details>
<summary><b>如何同時檢視所有帳號的用量？</b></summary>

系統匣選單即時顯示每個已儲存帳號的 5 小時和每週用量，以及各自的重置時間。`claude-account-switcher -status` 會在終端列印同樣的內容。

</details>

<details>
<summary><b>只有一個 Claude 帳號也有用嗎？</b></summary>

有用，它就是一個用量監視器。登入 Claude 桌面端後啟動切換器，它會自動識別當前帳號，無需任何設定。系統匣圓環和選單隨後顯示該帳號的 5 小時和每週用量。兩個自動切換開關要等新增第二個帳號後才會起作用。

</details>

<details>
<summary><b>如何在 Windows 系統匣中檢視 Claude 用量？</b></summary>

啟動切換器即可。系統匣圖示是一個圓環，隨 5 小時用量填充（帳號沒有 5 小時額度時隨每週用量），達到 75% 時變橙色，達到“自動切換閾值”中設定的百分比（預設 96%）時變紅色。滑鼠懸停可檢視數字，開啟選單可檢視 5 小時和每週額度及重置時間。Windows 可能會把新的系統匣圖示收進溢位區域，可以在工作列設定中把它固定到工作列上，讓它一直可見。

</details>

<details>
<summary><b>能在 macOS 選單欄中檢視 Claude 用量嗎？</b></summary>

可以。macOS 版本會把同樣的圓環放在選單欄中，顯示 5 小時及每週額度與重置時間。

</details>

<details>
<summary><b>如何跟蹤 Claude 的 5 小時額度和每週額度？</b></summary>

選單中每個帳號的那一行同時顯示兩者，例如 `5小時 42%，19:00 重置 · 本週 18%，週一 09:00 重置`。當前登入的帳號每兩分鐘查詢一次，達到 85% 後每分鐘一次。這些數字與 Claude 和 Claude Code 自己從 `api.anthropic.com` 讀取的套餐用量相同。

</details>

### 💻 支援的平臺

<details>
<summary><b>需要安裝 Claude 桌面應用嗎？</b></summary>

需要。切換器讀取的是 Claude 桌面應用（Windows、macOS 或 Linux）的登入狀態。如果你只在終端中使用 `claude` 命令，它就沒有可讀取的內容。

</details>

<details>
<summary><b>支援 Microsoft Store 版 Claude 嗎？</b></summary>

支援。程式會找到 Store 版的實際資料目錄，也支援直接下載安裝的版本，適用於 Windows 10 和 11。

</details>

<details>
<summary><b>支援 macOS 嗎？</b></summary>

支援。已有使用者在 Apple 晶片的 Mac 上使用，Intel 機型尚無測試回報。歡迎提交 [macOS 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=macos_report.yml)。

</details>

<details>
<summary><b>支援 Linux 嗎？</b></summary>

支援，自 v0.4.0 起為測試版。移植作者已在 Ubuntu 24.04（x64）上執行過，其他發行版和桌面環境尚未測試。每個版本都提供 x64 和 arm64 構建。需要先安裝官方的 Claude 桌面版 Linux 測試版，參見[安裝](#安裝)。歡迎提交 [Linux 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=linux_report.yml)。

</details>

### 🔒 隱私與帳號

<details>
<summary><b>登入憑證會上傳到其他地方嗎？</b></summary>

不會。Token 保持 Claude 和 Claude Code 原有的儲存方式，只傳送到 `api.anthropic.com`。另有每天一次、不附帶帳號資訊的 GitHub 版本查詢，可以關閉，詳見[工作原理](#工作原理)。

</details>

<details>
<summary><b>我的 Claude 帳號會被封禁嗎？</b></summary>

這由 Anthropic 根據其條款決定。切換器只在你的電腦上替換登入資訊，除 `api.anthropic.com` 外不與任何伺服器通訊。使用多個帳號時，有兩個好習慣：每個帳號使用一個真實、獨立的信箱，而不是轉發別名；同一張支付卡最多繫結兩個帳號。如果帳號被封，可以透過 Claude 支援提交申訴。

</details>

<details>
<summary><b>如何更新？</b></summary>

有新版本時，點選選單頂部的提示即可下載、校驗並以新版本重啟。也可以直接執行新下載的版本，由它接管正在執行的舊版本。winget 使用者可執行 `winget upgrade SnlperStripes.ClaudeAccountSwitcher`。帳號和設定儲存在獨立的資料資料夾中，不受影響。

</details>

## 故障排除

<details>
<summary><b>日誌在哪裡？</b></summary>

切換器在資料資料夾 `~/.claude-account-switcher`（Windows 上為 `%USERPROFILE%\.claude-account-switcher`）中寫入 `switcher.log`。系統匣選單中的“開啟資料資料夾”會開啟該資料夾。日誌超過 1 MB 時，系統匣程式啟動時會重新開始記錄；系統匣程式沒有執行時，執行 `-status` 或 `-json` 也會這樣做。系統匣程式執行時，`-status`、`-json` 以及再次啟動只會在日誌末尾追加，系統匣程式寫下的內容會保留。

</details>

<details>
<summary><b>如何一眼看到所有帳號？</b></summary>

執行 `claude-account-switcher -status`。它為每個已儲存帳號列印一行，包含 5 小時和每週用量，用 `*` 標出當前登入的帳號，然後退出。它只報告，到期的切換仍由系統匣程式執行。系統匣程式執行時，`state.json` 由系統匣程式負責，`-status` 不會寫入它。系統匣程式沒有執行時，`-status` 只把取到的用量寫入其中，下次執行就不必馬上重新查詢。

</details>

<details>
<summary><b>Claude 更新後切換失敗。</b></summary>

每次切換前，切換器會把 `config.json`、`config.json.journal` 和 Cookie 儲存複製到資料資料夾的 `backups/` 中。如果修改 Claude 的檔案失敗，它會恢復該備份，並在系統匣選單頂部顯示錯誤。如果恢復也失敗，就不會重新啟動 Claude，選單會給出備份資料夾的位置。同樣的錯誤也記錄在 `switcher.log` 中。最多保留最近 10 份備份。

</details>

<details>
<summary><b>切換後帳號沒有變化。</b></summary>

切換會關閉 Claude，在關閉期間替換登入資訊，然後重新啟動 Claude。一直保持開啟的視窗不會更換帳號。如果選單中該帳號已經被勾選，點選它不會有任何反應。`-status` 標出的是切換器從 Claude 配置中讀取到的帳號。

</details>

<details>
<summary><b>切換後模型沒有變化。</b></summary>

切換器不會更改模型。它只儲存和恢復 `config.json` 中的三個登入條目以及 Cookie 檔案，`config.json` 中的其他條目都保持 Claude 原樣。

</details>

<details>
<summary><b>怎樣的問題報告最有用？</b></summary>

- Claude 桌面版的版本（幫助 → 關於）
- 切換器的版本：`claude-account-switcher -version` 會列印，`switcher.log` 的第一行也有
- 問題前後 `switcher.log` 的最後 30 行
- 你做了什麼、預期是什麼、實際發生了什麼

請不要貼上 Token、Cookie 或 `config.json`。

</details>

## 使用限制

> [!NOTE]
> 本專案依賴 Claude 當前的本地檔案儲存方式，而不是公開的介面。Claude 更新可能改變資料路徑、配置結構或加密格式。遇到無法處理的格式時，程式會報告錯誤並恢復備份。

## 參與貢獻

- 🐛 歡迎提交問題反饋、建議和 Pull Request，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 🍎 如果你有 Mac，歡迎提交 [macOS 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=macos_report.yml)，執行正常的反饋也很有幫助。
- 🐧 如果你使用 Linux，歡迎提交 [Linux 測試報告](https://github.com/SnlperStripes/claude-account-switcher/issues/new?template=linux_report.yml)，同樣有幫助。
- 🔒 發現安全問題時，請按 [SECURITY.md](SECURITY.md) 的說明私下報告。
- ⭐ 如果這個工具幫你節省了時間，點一個 Star 能幫助更多 Claude 使用者找到它。

中文介面和文件由 [@50kg](https://github.com/50kg) 首先翻譯。

## 授權條款

[Apache 2.0](LICENSE)。可以隨意使用、修改、釋出和出售。

**請保留作者署名。** 分發原版或修改版時，請包含 [`NOTICE`](NOTICE) 檔案，保留作者及專案連結，並說明所做修改。
