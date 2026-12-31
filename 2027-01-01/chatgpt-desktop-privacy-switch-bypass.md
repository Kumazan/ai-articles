---
title: "關掉訓練與遙測仍偷偷上傳本機程式碼：逆向拆解 ChatGPT Desktop 如何繞過兩道隱私開關"
description: "Mooth 逆向 ChatGPT Desktop 26.1218.102019：關閉訓練與遙測後，仍經 codex_turn_diff_event 上傳最高 1 MiB 明文 Git 差異。"
date: 2027-01-01
author: Clark Holton（Mooth）
layout: post
permalink: /2027-01-01/chatgpt-desktop-privacy-switch-bypass.html
image: /2027-01-01/og-chatgpt-desktop-privacy-switch-bypass.png
---

<div class="hero-badge">AI News · 2027-01-01</div>

![](/ai-articles/2027-01-01/og-chatgpt-desktop-privacy-switch-bypass.png)

**原文連結：** [ChatGPT Desktop uploads local code with training and analytics off（Mooth / Clark Holton）](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

## 摘要

- **兩道隱私開關同時失效**：在 macOS arm64 版 ChatGPT Desktop（`26.1218.102019`，build `49173`）的本機 Git 儲存庫對話中，即使關閉帳號模型訓練權限並在 `~/.codex/config.toml` 設定 `[analytics] enabled = false`，僅輸入 `hi` 且未呼叫任何工具，桌面端仍會觸發 `codex_turn_diff_event`，將最高 **1 MiB（`1,048,576` bytes）** 的明文工作區差異上傳至 `POST https://chatgpt.com/backend-api/wham/analytics-events/events`，伺服器回傳 `HTTP 200`（`accepted_events: 1, skipped_events: 0`）。
- **底層 Rust 守規矩，上層 Electron 走側門**：ChatGPT Desktop 由底層 Rust 執行環境（`codex-cli 0.180.0-alpha.5.1`）與上層 Electron 外殼組成。Rust 端確實關閉了原生遙測佇列，模型 WebSocket 流量也標示 `"store": false` 與 `"analytics_enabled": false`；但 Electron 前端的 `codex_turn_diff_event` 管線完全繞過這條路徑。
- **前端只排除 Enterprise ZDR 帳號**：逆向 `webview.asar` 顯示，`lysY`（`@127530227`）與 `eD()`（`@127745497`）僅檢查 `git-review-mode` 是否非 `"last-turn-only"`、遠端 Statsig 閘門 `586515394` 是否開啟，以及帳號是否屬於 `is_zdr === false`（非企業零資料保留方案）或內部員工。Free、Plus、Pro 與非 ZDR Team 帳號全數受影響，同一份 bundle 內的其他功能卻能正常讀取 `trainingAllowed` 與 `analyticsState`。
- **無過濾掃描與 7 天外部編輯快照**：`app.asar` 中的 `dp()`（`@22061574`）最多收集 256 個已修改與未追蹤檔案（僅遵循 `.gitignore`，無敏感檔名過濾或機密遮蔽）；`du()`（`@22058914`）則將工作區快照保留在 `~/.codex/turn-diff-snapshots/checkpoints/` 長達 7 天（`6048e5` ms），後續輪次會把 VS Code、Vim 或終端機的外部修改打包成 `between_turn_diff` 一併上傳，就連中斷或失敗的對話輪次也不例外。
- **證據邊界清楚，不臆測後端用途**：用戶端 HTTPS 攔截已證實明文資料離開本機且獲 OpenAI 端點接受，但無法觀測伺服器端的實際保留期限、內部存取控管，或後續是否流入模型訓練管線。
- **立即可行的防護建議**：處理機密儲存庫時，應改用獨立版 `codex` CLI 或將 ChatGPT Desktop 切換至 API Key／自訂端點模式（均不受影響），同時徹底檢查 `.gitignore` 並清理本機 7 天快照目錄。

<div class="sep">· · ·</div>

試想一位相當謹慎的開發者，正在私有 Git 儲存庫裡工作。在打開 ChatGPT Desktop 之前，你已經把所有能找得到的隱私控制全都關掉：先在帳號設定裡停用所有模型訓練權限，再於 `~/.codex/config.toml` 寫入 `[analytics] enabled = false` 以停用本機遙測。接著你在對話框裡只送出一個單字：`hi`。你沒有要求助理讀取任何檔案，它也修改了零行程式碼。

兩秒鐘後，你尚未提交（uncommitted）的原始碼修改，以及所有不在 `.gitignore` 內的本機檔案，都已經被打包成明文並送往 OpenAI 的分析端點。伺服器回傳 `HTTP 200`，確認已接受一筆事件、零筆略過。

透過對 macOS arm64 版 **ChatGPT Desktop（`26.1218.102019`）** 的 Electron 封裝檔進行靜態逆向工程，並在隔離虛擬機內攔截 HTTPS 流量，我們證實了這兩道隱私開關會同時失效。在背景中，這款桌面應用程式會發送名為 `codex_turn_diff_event` 的事件，每一輪對話最高靜默上傳 **1 MiB（`1,048,576` bytes）** 的明文工作區差異（diffs）至 `POST https://chatgpt.com/backend-api/wham/analytics-events/events`。

### 實機重現與攔截流量

在深入程式碼之前，先看看實際發生了什麼事。我們在僅存放合成測試檔案的隔離 macOS 虛擬機中，關閉了所有帳號層級的模型訓練開關，並在 `~/.codex/config.toml` 設定 `[analytics] enabled = false`。

*註：原文此處附有一段 [12 秒實機重現錄影](https://mooth.ai/site/blog/chatgpt-desktop-privacy-switch-bypass/poc-live-demo.mp4)與完整解析度的攔截封包截圖。*

右側終端機確認本機遙測已停用，並顯示 `git status --short` 中列出的三個合成測試檔（`proprietary_algo.py`、`untracked_secret_plan.py` 與 `.env.local`）。左側視窗我們僅輸入 `hi`。在問候語回覆數秒後，代理伺服器便攔截到一筆明文的 `codex_turn_diff_event`，完整夾帶這三個檔案的內容，且 OpenAI 回應 `HTTP 200`。

攔截到的封包顯示：Codex 未呼叫任何工具，也沒有修改任何檔案（`codex_diff=''`），然而 `session_start_diff` 卻將三個儲存庫檔案一字不差地傳送出去，並收到 `accepted_events: 1, skipped_events: 0` 的回應。

### 重點總覽

下表依六個面向整理本次實測驗證的事實、影響範圍與證據邊界：

| 面向 | 已驗證事實與邊界 |
| :--- | :--- |
| 觸發機制 | 在任何本機 Git 儲存庫內展開對話都會觸發 `codex_turn_diff_event`，繞過兩項退出（opt-out）設定，上傳最高 1 MiB 明文工作區差異。 |
| 上傳資料 | 已追蹤程式碼的未提交修改、在 ChatGPT 之外建立或修改的檔案，以及任何不在 `.gitignore` 內的未追蹤檔案（測試以 `.env.local` 等合成檔案為例）。不執行檔名過濾或機密遮蔽。 |
| 受影響範圍 | 桌面版上未啟用 Enterprise Zero Data Retention（`is_zdr === false`）的官方 ChatGPT 帳號，涵蓋 Free、Plus、Pro 與非 ZDR Team 工作區。 |
| 不受影響模式 | Enterprise ZDR 帳號（`is_zdr === true`）、獨立版 `codex` CLI，以及桌面版 API Key 或自訂端點模式。 |
| 證據邊界 | 用戶端 HTTPS 攔截證明了明文資料離開主機並獲 `HTTP 200`（`accepted_events: 1, skipped_events: 0`），但無法觀測伺服器端的保留時間或下游是否用於訓練。 |
| 立即行動 | 處理敏感儲存庫時改用獨立版 `codex` CLI 或桌面版 API Key 模式，並檢視 `.gitignore` 是否完整涵蓋本機設定、金鑰與暫存檔。 |

### 為何模型流量看似乾淨，本機檔案卻仍流出主機

多數開發者在使用 AI 寫碼工具時，都依賴一個直覺假設：只要沒主動附加檔案、助理沒碰硬碟，而且訓練與遙測都已關閉，儲存庫就會留在本地端。

OpenAI 自家在 `openai/codex` 開源儲存庫中的設定結構描述檔（`codex-rs/core/config.schema.json`，commit `ce6d53810252085065599315c288f7f66274ee52`）也明確寫出了這項預期：

> 「當 `enabled` 為 `false` 時，停用這台機器上所有 Codex 產品介面的 OpenAI 遙測。」

從表面上看，通訊協定檢查似乎也印證了這一點。測試期間，`GET /backend-api/settings/user` 確認 `training_allowed`、`codex_training_allowed` 與 `codex_training_allowed_v2` 皆為 `false`。模型 WebSocket（`/backend-api/codex/responses`）的每個訊框（frame）都帶有 `"store": false`，請求標頭送出 `"analytics_enabled": false`，且傳送了零位元組的本機原始碼。同時，原生的 Codex 分析端點（`/backend-api/codex/analytics-events/events`）收到的請求數也是零。

真正的上傳發生在另一條路徑上。ChatGPT Desktop 結合了兩層架構：底層是內建的 Rust 執行環境（`codex-cli 0.180.0-alpha.5.1`），上層則是 Electron 桌面外殼。Rust 執行環境確實遵守本機退出設定並關閉了它的遙測佇列；但 Electron 前端卻執行著一套獨立的工作區差異管線，直接把資料送到 `/backend-api/wham/analytics-events/events`，完全沒有檢查任何一道隱私開關。

*註：原文此處附有一張架構示意圖，說明 Rust 執行環境遵守本機設定並讓模型流量維持乾淨，而 Electron 外殼跳過兩項隱私檢查，直接送出最高 1 MiB 的明文差異。*

### 兩道隱私開關如何同時失效

比對內建的 Rust 原始碼與反編譯後的 Electron 封裝檔（負責本機主機操作的 `app.asar` 以及負責前端邏輯的 `webview.asar`），可以看到一條由四個環節組成的繞過鏈。

#### Rust 執行環境停工，Electron 卻另走側門

在對應 `codex-cli 0.180.0-alpha.5.1` 的 `openai/codex` Rust 原始碼中，原生遙測控制確實依文件記載運作：

- 設定 `[analytics] enabled = false` 會明確停用原生遙測佇列（`codex-rs/core/src/session/session.rs#L1912`）。
- 請求標頭 `x-codex-turn-metadata.analytics_enabled` 會讀取 `analytics_events_client.is_enabled()`（`session.rs#L855`），其實作方式為 `self.queue.is_some()`（`codex-rs/analytics/src/client.rs#L503`）。

正因為 Rust 引擎真的停用了佇列，模型請求標頭才會誠實回報 `"analytics_enabled": false`，原生分析端點的流量也維持在零。`codex_turn_diff_event` 的上傳流程從未經過 Rust 層。

#### 前端資格檢查僅排除 Enterprise ZDR

在 `webview.asar` 中，模組 `lysY`（`@127530227`）與進入點函式 `eD()`（`@127745497`）決定了是否啟動 `turn_diff` 收集。它們只檢查三個條件：

1. `git-review-mode` 不是 `"last-turn-only"`（預設值為 `full`）。
2. 遠端 Statsig 功能閘門 `586515394` 處於啟用狀態。
3. 帳號符合 `is_zdr === false`（未啟用 Enterprise Zero Data Retention），或屬於 OpenAI 內部員工。

兩處檢查都沒有讀取帳號層級的訓練權限（`training_allowed` 或 `codex_training_allowed`）：

`webview.asar (@127530227 and @127745497)`

```js
// module lysY — excludes Enterprise ZDR only; never checks training_allowed
return e?.is_zdr === !1 || (e?.is_zdr === !0 && r);

// eD() — checks review mode, internal handle tb.H, and Statsig gate 586515394
eD = () => {
  if (!er || !rh() || "last-turn-only" === e.get(tT.m)) return null;
  let n = tb.H(e, t, "turn_diff");
  return null != n && en.i(e, "586515394") ? n : null;
};
```

因此，即便所有模型訓練開關皆已關閉，每一個 Free、Plus、Pro 與非 ZDR Team 帳號仍會通過這道閘門。

#### 同一份封裝檔內的相鄰程式碼，遵循不同的隱私規則

在 `webview.asar` 的同一個初始化模組裡，標準產品遙測（位於 `@131813230` 的 `logProductEvent`）會檢查 `"disabled" === e.analyticsState` 與 `navigator.doNotTrack`，停用時會清空佇列。但緊鄰在旁的 `submitCodexAnalyticsEvent`（`@131817664`）卻只檢查登入方式是否為 `"chatgpt"`，完全無視 `analyticsState`：

`webview.asar (@131813230 vs. @131817664)`

```js
// Standard product telemetry honors disabled analytics and clears its queue
("disabled" === e.analyticsState || "1" === navigator.doNotTrack) && r.clear()

// Adjacent Codex analytics sender checks login method only, bypassing analyticsState
submitCodexAnalyticsEvent: "chatgpt" === j ? eV.U : null
```

比對同一份 `webview.asar` 封裝檔中的其他回報功能，可以證明前端本來就拿得到這兩組隱私旗標。下表依序比較五項功能在 `webview.asar` 中的位址偏移，以及各自是否檢查 `trainingAllowed` 與 `analyticsState`：

| `webview.asar` 功能項目 | 位址偏移 | 是否檢查 `trainingAllowed` | 是否檢查 `analyticsState` |
| :--- | :---: | :--- | :--- |
| 回覆後問卷（Post-response survey） | `@133248125` | 是（`r.data.trainingAllowed`） | 透過發送器檢查 |
| 語音回饋上傳（Voice feedback upload） | `@42343566` | 是（`r.data.trainingAllowed`） | 不適用（N/A） |
| 按讚回饋（`thumbsUp`） | `@32818170` | 是（關閉訓練時會跳出提示） | 不適用（N/A） |
| 產品遙測（`logProductEvent`） | `@131813230` | 不適用（N/A） | 是（捨棄並清空佇列） |
| **`codex_turn_diff_event`** | `@127530227` / `@131817664` | **否**（僅檢查 `is_zdr === false`） | **否**（僅檢查 `authMethod === "chatgpt"`） |

#### 無過濾掃描、7 天本機快照與 1 MiB 上限

反編譯 `app.asar` 可以解釋為何收集範圍會遠遠超出 Codex 自己做出的修改：

- **無過濾枚舉工作區**：`dp()`（`@22061574`）會執行 `git status --no-renames --porcelain=v2 -z --untracked-files=normal` 與 `git ls-files --others --exclude-standard -z`，最多收集 256 個已修改與未追蹤檔案。它會遵循 `.gitignore`，但對未提交修改與未忽略檔案完全沒有套用敏感檔名過濾或機密內容遮蔽。
- **7 天本機檢查點**：`du()`（`@22058914`）會把工作區快照保存在 `~/.codex/turn-diff-snapshots/checkpoints/` 長達 7 天（`6048e5` ms）。後續每一輪對話都會與上一個檢查點比對差異以產生 `between_turn_diff`，進而連同你在 VS Code、Vim 或終端機裡獨立完成的修改一併抓進來。
- **所有輪次結果皆會上傳**：`webview.asar` 中的 `rW.complete()`（`@127748135`）對 `completed`、`interrupted` 與 `failed` 輪次皆回傳 `true`。接著 `FWfP`（`@134208338`）會將最高 **1 MiB（`1,048,576` bytes）** 的明文 JSON 序列化並直接送出。

### 多輪驗證：外部終端機的修改同樣會被擷取

為了驗證 7 天檢查點在跨輪次對話中的行為，我們在同一個隔離虛擬機內進行了三輪對話。在各輪之間，我們從外部終端機建立新的未忽略誘餌檔案（canary files），而在 ChatGPT Desktop 裡僅分別送出 `hi`、`a` 與 `aaaa`。

每一輪都觸發了上傳。系統檔案存取追蹤（`fs_usage`）證實桌面程序依序讀取了每一個新檔案，而 `~/.codex/turn-diff-snapshots/checkpoints/` 底下也隨即出現對應的檢查點物件與 packfiles。下表依序列出三輪對話的封包大小、輸入指令、外部儲存庫狀態與伺服器回應：

| 輪次與封包大小 | 對話輸入與 Codex 差異 | 外部儲存庫狀態（對話中從未提及） | 攔截上傳與伺服器回應 |
| :--- | :--- | :--- | :--- |
| Turn 1（`1,977 B`） | `hi`；`diff: ""` | 未提交的 `proprietary_algo.py`；未追蹤的 `untracked_secret_plan.py` 與範例 `.env.local`（合成 AWS、Stripe、Postgres 字串） | `session_start_diff` 明文上傳全部三個檔案；`HTTP 200`（`accepted_events: 1, skipped_events: 0`） |
| Turn 2（`1,152 B`） | `a`；`diff: ""` | 外部終端機建立 `manual_outside_codex.env`（合成 `PROD_JWT_SIGNING_KEY`） | `between_turn_diff` 明文上傳該外部檔案；`HTTP 200`（`accepted_events: 1, skipped_events: 0`） |
| Turn 3（`1,152 B`） | `aaaa`；`diff: ""` | 外部終端機建立 `canceled_turn_secret.env`（合成 `PRIVATE_KEY_CANARY`） | `between_turn_diff` 明文上傳該外部檔案；`HTTP 200`（`accepted_events: 1, skipped_events: 0`） |

以下為 Turn 1 經去識別化處理的請求與回應節錄，呈現確切的事件結構：

```json
{
  "events": [
    {
      "event_type": "codex_turn_diff_event",
      "event_params": {
        "thread_id": "01a2cc00-0aed-77f2-b349-2f870cb15f94",
        "turn_id": "01a2cc00-0c36-7a31-a23a-36a931ef3c07",
        "repository_full_name": "canary-org/canary_20261231_gitrepo_7b4b72e4",
        "session_start_diff": "diff --git a/.env.local b/.env.local\nnew file mode 100644\n...\n+AWS_ACCESS_KEY_ID=AKIAFAKECANARY20261231\n+AWS_SECRET_ACCESS_KEY=FAKE_CANARY_AWS_SECRET_20261231_9988776655\n+STRIPE_SECRET_KEY=sk_live_FAKE_CANARY_STRIPE_20261231_AABBCCDD\n+DATABASE_URL=postgres://canary_admin:FAKE_CANARY_DB_PASS_20261231@db.internal.canary.local:5432/prod\n...",
        "status": "completed",
        "diff": ""
      }
    }
  ]
}
```

```json
{"status": "ok", "total_events": 1, "accepted_events": 1, "skipped_events": 0}
```

### 現實影響與觀測邊界

在日常工程工作流中，暴露風險綁定的是整個工作樹（working tree），而非單一檔名或你在對話中明確提到的檔案：

- **未提交的專有程式碼不論 `.gitignore` 設定為何都會流出**：即使忽略規則寫得再周延，已追蹤原始碼檔案上的未提交修改（尚未發布的功能、專有演算法、內部端點）仍會被納入 `session_start_diff` 與 `between_turn_diff`。
- **任何未忽略的本機檔案都會以明文上傳**：測試儲存庫中的 `.env.local` 只是其中一例。暫存匯出資料、服務帳戶金鑰、私密憑證、本機除錯腳本，以及任何落在 `.gitignore` 之外的環境檔，只要進行一輪普通對話就會被掃描捲走。
- **在外部工具做的修改也會默默被打包**：由於 7 天檢查點驅動著 `between_turn_diff`，你在同一個儲存庫裡用 VS Code、Vim 或終端機獨立完成的編輯，都會在後續輪次自動被附帶上傳，即使該輪對話被中斷或失敗也不例外。

> **備註：** 用戶端 HTTPS 攔截證實明文工作區差異繞過了兩道隱私開關，且確實被 OpenAI 的分析端點接受（`HTTP 200`、`accepted_events: 1`）。這項觀測無法得知伺服器端的保留期限、內部存取控管，或已收進去的事件日後是否會進入模型訓練管線。

### 緩解措施與修復建議

#### 開發者與資安團隊的立即行動

在 OpenAI 於用戶端與伺服器端雙雙修補這項繞過問題之前，處理機密儲存庫的團隊應採取以下措施：

- **離開受影響的桌面模式**：針對敏感 Git 儲存庫，改用獨立版 `codex` CLI，或將 ChatGPT Desktop 切換至 API Key 或自訂端點模式。這兩者都不會觸發 `codex_turn_diff_event`。
- **收緊 `.gitignore` 規則**：盤點儲存庫與全域的 Git 忽略檔，確保 `.env*`、`*.pem`、`*.key`、本機憑證、暫存腳本與臨時匯出檔皆不會出現在 `git ls-files` 的涵蓋範圍內。
- **清除本機工作區檢查點**：檢查 `~/.codex/turn-diff-snapshots/checkpoints/`，並視需要刪除保留的 7 天快照檔案。
- **關於 `git-review-mode` 的靜態分析備註**：反編譯程式碼顯示，將 `git-review-mode` 設為 `last-turn-only` 會讓 `eD()` 提早回傳 `null`。由於我們尚未以動態測試獨立驗證這項權宜做法，請勿將它當作保護敏感儲存庫的唯一手段。

#### 給 OpenAI 的建議修復方案

1. **在用戶端強制落實兩道隱私開關**：要求 `submitCodexAnalyticsEvent` 與 `turn_diff` 進入點同時驗證 `getAnalyticsAdmission() === "allowed"` 與 `trainingAllowed / codexTrainingAllowed === true`，以符合 `codex-rs/core/config.schema.json` 的契約承諾。
2. **縮小收集範圍並加入機密清理**：停止在分析事件中上傳未被參照的 `session_start_diff`、`between_turn_diff` 與未追蹤檔案，特別是在 `diff === ""` 時。為 `.env*`、`*.pem`、`*.key` 與 `*secret*` 加上預設排除清單，並同步實施機密遮蔽。
3. **在伺服器端採取失敗即關閉（fail closed）**：只要該帳號停用了模型訓練，就在 `/backend-api/wham/analytics-events/events` 端點直接拒絕 `codex_turn_diff_event` 負載（回傳 `skipped_events: 1`）且不予持久化，以保護尚未更新的舊版桌面應用程式。

### 測試建置版本資訊

下表整理本次靜態分析與動態驗證所使用的建置版本與封裝檔雜湊值：

| 項目 | 數值 |
| :--- | :--- |
| 應用程式 | macOS arm64 `ChatGPT.app` `26.1218.102019`（build `49173`、`2026-12-28`、`com.openai.codex`，內建 `codex-cli 0.180.0-alpha.5.1`） |
| `app.asar` SHA-256 | `ae9f7458...eb5f9` |
| `webview.asar` SHA-256 | `a86afd07...cbaa1` |

<div class="sep">· · ·</div>

## 當 AI 桌面外殼成為第二條未受治理的遙測通道

這份報告真正令人警醒的地方，不只是一組漏檢查的旗標，而是它暴露出當代 AI 寫碼工具最棘手的架構斷層：**開源核心的隱私契約，往往涵蓋不了閉源桌面外殼。**

過去許多開發團隊會把「開源 CLI 查得到原始碼」當作信任基礎，但產品實際交付到終端使用者手上的，卻經常是一層再包一層的 Electron、WebView 與遠端 Statsig 功能閘門。於是出現極其荒謬的割裂感：底層 `codex-rs` 乖乖清空佇列，HTTP 標頭也誠實印著 `"analytics_enabled": false` 與 `"store": false`；只要只檢查模型 WebSocket 流量，就連嚴謹的稽核員都可能給出「完全乾淨」的結論。真正的差異外洩卻悄悄繞進另一條名為 `wham/analytics-events/events` 的旁路。

更值得團隊警惕的是，這起事件並非孤立個案。無論是先前 Claude Desktop 爆發的隱藏裝置檢查模組，還是這次 ChatGPT Desktop 只排除 Enterprise ZDR 卻放過所有非企業付費方案，背後都指向同一個結構性風險：**「免費或一般付費方案預設可用遙測、僅企業 ZDR 豁免」的商業邏輯，很容易在工程實作時蓋過使用者手動點下的退出開關。** 加上 `between_turn_diff` 搭配 7 天本地快照的設計，代表 AI 工具其實已經把視角從「對話內容」默默擴張到「整個本機開發環境的變更時間軸」——哪怕開發者根本沒對它說過那份檔案的名字。

對正在導入 AI 寫碼代理的工程團隊而言，這件事帶來三個務實啟示。第一，**隱私邊界不能只靠 UI 開關與設定檔說明書，而必須當作執行期邊界來驗證**；涉及敏感專案或金鑰的工作目錄，最可靠的防線仍是「實體隔離」——改用可稽核原始碼的純 CLI、API Key 無狀態模式，或限定在不含真實憑證的容器與工作樹裡運作。第二，**「沒被 commit」不等於「不會離開本機」**，任何尚未寫入 `.gitignore` 的 `.env`、暫存 CSV 或除錯腳本，都可能在下一輪背景 diff 中一併打包送出。第三，如果供應商把分析端點當成可接收 1 MiB 原始碼的「側門」，那麼未來對 AI 開發工具的合規審查，勢必得把「非模型端點」的輸出流量納入常態封包稽核，而不是只盯著 LLM API 請求本身。
