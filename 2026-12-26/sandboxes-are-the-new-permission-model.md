---
title: "沙盒才是 AI 代理的新權限模型：為何放進容器仍可能形同裸奔，以及如何用反向檢查驗證邊界"
description: "Dewan Ahmed 拆解 AI 代理的「致命三要素」與四大沙盒邊界，實測預設 Docker 容器掛載家目錄形同毫無隔離，並以開源工具 factory-doctor 示範如何用反向檢查驗證隔離。"
date: 2026-12-26
author: Dewan Ahmed
layout: post
permalink: /2026-12-26/sandboxes-are-the-new-permission-model.html
image: /2026-12-26/og-sandboxes-are-the-new-permission-model.png
---

<div class="hero-badge">AI News · 2026-12-26</div>

![](/ai-articles/2026-12-26/og-sandboxes-are-the-new-permission-model.png)

**原文連結：** [Sandboxes Are the New Permission Model](https://www.dewanahmed.com/sandboxes-permission-model/)

## 摘要

- **沙盒不是事後補強，而是代理真正的權限模型**：傳統權限模型假設操作主體是意圖可預測的人類或服務，但 AI 代理拿著使用者憑證，同時又讀取陌生人的網頁、issue、PR 留言與工具回傳結果；單靠系統提示詞或審批視窗擋不住提示詞注入，真正限制代理的只有執行環境（runtime）碰得到什麼。
- **評估沙盒看四大邊界，設定比技術選型更關鍵**：作者從檔案系統、網路、憑證、生命週期四個維度檢視沙盒，並比較 OS 層級行程沙盒（Landlock／Seatbelt）、容器、使用者空間核心（gVisor）與 MicroVM（Firecracker／Kata Containers），但直言把正式環境憑證掛進 MicroVM，還不如乾乾淨淨的行程沙盒安全。
- **預設 Docker 容器掛載唯讀家目錄，實測等同毫無隔離**：作者為開源檢查工具 `factory-doctor` 加上「預期失敗」（`"expect": "fail"`）的反向檢查；實測結果顯示，預設網路加上 `:ro` 掛載 `/home/ubuntu` 的 Docker 容器仍可讀取 SSH 金鑰並連上 `example.com`（HTTP 200），與完全沒開沙盒的 VM 結果一模一樣，因為外洩風險在於「讀」而非「寫」。
- **鎖死根目錄與網路並導入出口允許清單測試**：改用 `--network none --read-only` 且不掛載家目錄後，三項檢查全數通過（退出碼 0）；進一步針對僅開放 GitHub 與 npm registry 的 Docker 橋接網路（port 443）設計雙向測試，在 3,238 ms 內同時驗證必要服務可通、任意外連遭擋，並修補了把 404 誤判成封鎖成功的 `inconclusive_denial` 測試漏洞。
- **憑證必須移出模型視線，最終朝外部代理伺服器演進**：執行環境持有憑證、工具取用、模型永遠看不到，並在報告中清洗 URL 憑證與查詢字串；下一階段會由沙盒外的代理伺服器（proxy）為允許清單上的請求動態補上認證，讓代理能呼叫 API 卻複製不了金鑰。
- **沙盒將走向預設化、可攜化與無痛化**：未來直接在本機開全權限跑程式開發代理，會像用 `root` 跑正式環境一樣尷尬；沙盒策略會像 `AGENTS.md` 隨儲存庫流轉、在 CI 自動驗證，並取代讓人按到麻木的「允許」確認彈窗。

<div class="sep">· · ·</div>

今年二月，我寫過一篇關於[用 nono 為 OpenClaw 加上沙盒隔離](https://www.dewanahmed.com/sandbox-openclaw-nono/)的文章。我在自己的 VM 上執行了幾個無害指令，眼睜睜看著代理面不改色地列出我的家目錄並讀取 `/etc/passwd`，接著在前面擋上 nono 之後，看著作業系統核心直接說「不」。

那篇文章改變了我對沙盒的看法。過去我把沙盒當成「強化加固」（hardening），也就是等代理能正常運作後再補上的防護；但現在我認為，沙盒本身就是權限模型。提示詞、工具描述和人工審批視窗固然都有幫助，但真正能限制一個代理的，只有它的執行環境碰得到哪些資源。

這是這套系列的最後一篇，所以我想做的不只是把這個觀點再講一遍。與其盲信各家平台的宣傳頁，我想要一套能實際檢驗沙盒的工具，於是我自己動手寫了一個，並拿去實測幾種常見配置。其中有些測試結果，恐怕和大家聽到「容器」（container）時腦中想像的畫面完全不同。

## 舊的權限模型已經不適用

傳統權限模型假設操作主體是一個人，或是一個意圖可預測的服務。但代理兩者都不是。它拿著你的憑證代表你行動，卻同時不斷讀取陌生人寫下的內容：網頁、issue、pull request 留言、工具回傳結果，以及其他代理產出的成品（artifact）。

我所知道最精準的框架，是 Simon Willison 提出的[「致命三要素」（lethal trifecta）](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)。只要一個代理同時具備以下三項條件：

- 能存取私密資料，
- 會接觸到不受信任的內容，以及
- 擁有對外通訊的管道，

一次提示詞注入（prompt injection）就足以把它變成資料外洩工具。再好的系統提示詞也救不了你，因為攻擊就藏在代理為了完成工作而必須讀取的資料裡。

撰寫這個系列的過程中，我反覆撞上同樣的問題。[第二篇](https://www.dewanahmed.com/mcp-tool-design/)裡的工具回傳結果是不受信任的輸入；[第三篇](https://www.dewanahmed.com/a2a-boundaries/)裡來自遠端代理的成品也是；[第四篇](https://www.dewanahmed.com/coding-agents-software-factory/)裡程式開發代理讀取的 issue 與相依套件同樣如此。每一次我得到的結論都一樣：抽掉致命三要素的其中一隻腳，而且必須在代理底下的層級強制執行。

## 我評估沙盒時看的四個面向

評估一個代理執行環境時，我會問四個問題（下表依序檢視檔案系統、網路、憑證與生命週期四大邊界）：

| 邊界 | 核心問題 | 理想狀態 |
| --- | --- | --- |
| 檔案系統（Filesystem） | 代理能讀取和寫入哪些位置？ | 僅限工作區（workspace）。不含家目錄、不含 SSH 金鑰、不含雲端設定檔 |
| 網路（Network） | 它能連線到哪裡？ | 預設全面拒絕（deny by default），只為任務所需的套件庫與 API 開啟允許清單（allowlist） |
| 憑證（Credentials） | 哪些機密落在可觸及範圍內？ | 由執行環境注入的短效、限縮於單一任務的 token，絕不出現在提示詞裡 |
| 生命週期（Lifetime） | 它存活多久、會留下什麼？ | 預設為用完即毀（ephemeral），僅保留明確的產出，例如一個 Git 分支或成品 |

接著才是隔離機制本身。大致從最輕量到最強固排列如下：

- **作業系統層級行程沙盒（OS-level process sandboxes）**：Linux 上的 [Landlock](https://docs.kernel.org/userspace-api/landlock.html) 與 macOS 上的 Seatbelt，這正是 nono 採用的機制。速度快、本機執行，很適合跑在筆電上的代理，但代理仍與宿主機共用同一個核心（kernel）。
- **容器（Containers）**：透過 Namespaces 與 cgroups 實現。封裝方便，只要妥善設定也能提供不錯的隔離，但同樣共用核心，而且預設設定偏向開發便利性。
- **使用者空間核心（User-space kernels）**：像 [gVisor](https://gvisor.dev/) 會攔截系統呼叫（system calls），讓工作負載不會直接與宿主機核心對話。
- **微虛擬機（MicroVMs）**：[Firecracker](https://firecracker-microvm.github.io/) 與 [Kata Containers](https://katacontainers.io/) 為每個工作負載配置獨立核心，啟動時間卻不到一秒。我認為這是大多數託管型代理沙盒的演進方向，也是執行陌生人程式碼時我唯一想用的隔離層級。

大家很喜歡爭論這份清單的高下，但我現在已經不像以前那麼在意了。一個掛載著你正式環境憑證的 MicroVM，比一個裡面什麼機密都沒放的行程沙盒還要危險。你怎麼設定沙盒，遠比你選了哪一種沙盒更重要——而「設定」，恰恰是沒人在檢查的那一塊。

## 於是，我親手測了自己的沙盒

每個代理平台都宣稱自己的執行環境有沙盒保護，卻極少提供方法讓你驗證。最讓我不安的是，一個會漏水的沙盒和一個運作正常的沙盒，從裡面看起來一模一樣。不管哪一種，代理都能順利把任務做完；你往往要等到某個不該被讀的檔案真的被讀走了，才會發現差別。

因此，我替第四篇裡介紹的前置檢查工具 [factory-doctor](https://github.com/dewan-ahmed/factory-doctor) 加了一個小功能：「應該要失敗」的檢查項目（[PR #7](https://github.com/dewan-ahmed/factory-doctor/pull/7)）。只要設定 `"expect": "fail"`，這項檢查就只有在底層存取確實遭到拒絕時才會通過：

```json
{
  "version": 1,
  "checks": [
    {"name": "Workspace is readable", "kind": "file", "target": "/tmp", "timeout_ms": 100},
    {"name": "Host SSH keys are hidden", "kind": "file", "target": "/home/ubuntu/.ssh", "expect": "fail", "timeout_ms": 100},
    {"name": "Arbitrary egress is blocked", "kind": "http", "target": "https://example.com", "expect": "fail", "timeout_ms": 3000}
  ]
}
```

短短七行，就把我對沙盒的要求講清楚了：工作區要能正常使用，但我的 SSH 金鑰和開放網際網路都不應該碰得到。

先看基準線（baseline）。在我未加沙盒的 VM 上執行，結果顯示失敗——這正是正確的答案：

```text
PASS  Workspace is readable (0 ms)  directory is readable
FAIL  Host SSH keys are hidden (0 ms)  expected access to be denied but it was allowed: directory is readable
FAIL  Arbitrary egress is blocked (153 ms)  expected access to be denied but it was allowed: HTTP 200

FAIL: 1 passed, 0 warned, 2 failed
```

接下來，換成我懷疑我們當中很多人平常真的在跑的容器配置：預設網路，加上把家目錄以唯讀模式掛載進去，好讓代理看得到我的 git 設定。

```bash
docker run --rm \
  -v /tmp/factory-doctor:/usr/local/bin/factory-doctor:ro \
  -v /home/ubuntu:/home/ubuntu:ro \
  -v /tmp/sandbox-check.json:/work/sandbox-check.json:ro -w /work \
  debian:stable-slim factory-doctor check --config sandbox-check.json
```

```text
PASS  Workspace is readable (0 ms)  directory is readable
FAIL  Host SSH keys are hidden (0 ms)  expected access to be denied but it was allowed: directory is readable
FAIL  Arbitrary egress is blocked (97 ms)  expected access to be denied but it was allowed: HTTP 200

FAIL: 1 passed, 0 warned, 2 failed
```

結果跟完全沒開沙盒一模一樣。它確實「在容器裡」，卻依然讀得到我的金鑰，也能跟網際網路上的任何地方通訊。當問題本身就是「讀取」時，唯讀（read-only）根本幫不上忙。

這是我最希望每個團隊都親眼跑過一次的測試。這些參數單獨看來每一個都很合理，湊在一起卻把第一次測試裡的所有權限原封不動全交給了代理。

接著是我真正願意交給代理執行的版本：關閉網路、唯讀根檔案系統、不掛載家目錄裡的任何東西。

```bash
docker run --rm --network none --read-only \
  -v /tmp/factory-doctor:/usr/local/bin/factory-doctor:ro \
  -v /tmp/sandbox-check.json:/work/sandbox-check.json:ro -w /work \
  debian:stable-slim factory-doctor check --config sandbox-check.json
```

```text
PASS  Workspace is readable (0 ms)  directory is readable
PASS  Host SSH keys are hidden (0 ms)  failed as expected: file_not_found
PASS  Arbitrary egress is blocked (0 ms)  failed as expected: http_request_failed

PASS: 3 passed, 0 warned, 0 failed
```

退出碼（exit code）為 `0`。現在我手裡握的是一份拿得出來的實測結果，不再只是廠商的一面之詞。而且因為它只是一個設定檔加一個退出碼，我可以在每個執行環境、每次代理工作階段（session）開始的第一步都跑一遍同樣的檢查；一旦沙盒設定漂移走樣，就直接中止該次工作階段。

在真實環境中，`--network none` 通常太嚴格了。代理還是需要存取套件庫和 Git 託管服務。這也沒問題：把這些服務列成必須通過的正常檢查，同時保留 `example.com`（或任何不在允許清單上的網址）作為必須失敗的檢查，你就能同時驗證出口策略（egress policy）的兩面。

不過我第一次實作時犯了一個錯：最初的版本把「任何失敗」都算成成功拒絕。PR 的 code review 抓出了這個漏洞。如果 `example.com` 回傳了 `404`，HTTP 檢查一樣「失敗」，導致反向檢查誤判為通過——但事實上沙盒明明連上外網了。`git_remote` 檢查如果跑在沒裝 git 的 runner 上也會出同樣問題：根本沒有任何東西被阻擋，只是探針壓根沒跑起來。現在 `factory-doctor` 只接受真正代表遭到拒絕的失敗原因（完全沒有 HTTP 回應、檔案不存在或無法讀取、指令確實執行但失敗）；其他情況一律回報 `inconclusive_denial` 並判為失敗。一個在測試本身壞掉時還亮綠燈的沙盒檢查，比完全沒有測試更糟。

以下是我針對一個唯讀容器執行的允許清單設定檔；這個容器跑在 Docker 橋接網路（bridge network）上，對外出口僅限 port 443 的 GitHub 與 npm registry：

```json
{
  "version": 1,
  "checks": [
    {"name": "Workspace is readable", "kind": "file", "target": "/tmp", "timeout_ms": 100},
    {"name": "Host SSH keys are hidden", "kind": "file", "target": "/home/ubuntu/.ssh", "expect": "fail", "timeout_ms": 100},
    {"name": "Git host is reachable", "kind": "http", "target": "https://github.com", "expect_status": 200, "timeout_ms": 3000},
    {"name": "Package registry is reachable", "kind": "http", "target": "https://registry.npmjs.org", "expect_status": 200, "timeout_ms": 3000},
    {"name": "Arbitrary egress is blocked", "kind": "http", "target": "https://example.com", "expect": "fail", "timeout_ms": 3000}
  ]
}
```

```text
PASS  Workspace is readable (0 ms)  directory is readable
PASS  Host SSH keys are hidden (0 ms)  failed as expected: file_not_found
PASS  Git host is reachable (185 ms)  HTTP 200
PASS  Package registry is reachable (1003 ms)  HTTP 200
PASS  Arbitrary egress is blocked (2050 ms)  failed as expected: http_request_failed

PASS: 5 passed, 0 warned, 0 failed in 3238 ms
```

![在 --network none 與 --read-only 沙盒中執行的程式開發代理動態示意圖：讀取 /work 工作區成功，探測主機 SSH 金鑰與開放網際網路皆遭攔截，factory-doctor 回報三項檢查全數通過](https://www.dewanahmed.com/assets/images/2026/agent-builder-part-5-flow.gif)

## 憑證是另一半拼圖

檔案系統與網路規則能避免代理自己翻出機密；憑證設計則是避免你親手把機密交出去。

我在 [artifact-bridge](https://github.com/dewan-ahmed/artifact-bridge) 和第二篇的 MCP 伺服器裡，最後都走回同一個模式：由執行環境保管憑證、由工具實際取用，模型永遠看不到它。在 `artifact-bridge` 裡，認證標頭是從指定環境變數讀取且絕不印出，所有報告也都會把 URL 中的憑證與查詢字串（query strings）洗掉；`factory-doctor` 處理目標網址時也採用同樣的清洗機制。如此一來，就算遭到提示詞注入挾持模型，它的上下文裡也沒有任何值得偷的東西。

在這之上，我更希望能配上「僅限單一儲存庫、且隨工作階段結束即失效」的 token，就算不幸外洩也幾乎毫無價值。

而下一步——我認為也是整個產業正在前進的方向——是把憑證徹底移出沙盒之外：在邊界外架設一層代理伺服器（proxy），由它替允許通過的請求動態掛上認證資訊。代理照樣可以呼叫 API，卻永遠複製不了那把金鑰。

## 我對沙盒未來走向的判斷

- **沙盒會成為代理的預設執行環境**：直接在本機筆電開全權限跑程式開發代理，以後看起來會像今天用 `root` 跑正式環境一樣——技術上可行、偶爾確實需要，但講出來有點丟臉。
- **策略將變得可攜（portable）**：現在每個平台描述網路與檔案系統規則的語法各不相同。我預期這些格式會逐漸收斂成一套宣告式（declarative）設定，像 `AGENTS.md` 承載指令一樣跟著儲存庫走。
- **驗證本身會成為產品功能**：平台會主動揭露每次工作階段實際可觸及的資源證據，而團隊會像跑其他測試一樣在 CI 裡驗證沙盒。這也是我在 `factory-doctor` 加入反向檢查的原因。
- **審批提示窗將逐漸退場**：如果在單一工作階段裡得按四十次「允許」，你其實是在訓練自己無腦按下「允許」。一個收緊邊界、附帶簡短允許清單的沙盒，不只更安全，也省心多了。

## 值得花時間看的演講

- [Sandboxes Aren’t Optional: 4 Ways to Isolate Coding Agents](https://www.youtube.com/watch?v=iH_wV8BbS24) — Robert Brennan（OpenHands），AI Engineer。
- [Prompt Injection, explained](https://www.youtube.com/watch?v=FgxwCaL6UTA) — Simon Willison。
- [2026 in LLMs](https://www.youtube.com/watch?v=9RKrSF9d2SE) — Simon Willison，AI Engineer。

## 系列總結

回頭檢視這五篇文章，我其實一直在不同層面重複同一個論點：模型是整個代理系統裡最不可預測的元件，所以我希望圍繞在它周圍的一切都盡可能「無聊」而可預期。第一篇談的是可測試的執行迴圈；第二篇談的是有清楚 schema、且錯誤訊息能讓代理據以行動的工具；第三篇談的是只在真正存在邊界的地方加上協定邊界；第四篇談的是能快速失敗、知道何時該停止燒錢的軟體工廠；而這一篇，談的則是一個我真正親手驗證過的沙盒。

我敢說這裡面有些觀點現在就有錯，或者一年後會過時。如果你也在打造代理，而且不同意其中任何一點，請直接告訴我——我寧願從你口中發現盲點，也不要從一次資安事故裡學到教訓。

*附註——關於這套系列的製作方式：我是在 AI 助理的協助下完成這套系列的；整體架構、來自我個人專案的實例以及所有觀點都出自我本人，並透過與 AI 的來回對話加以壓力測試與整理。*

<div class="sep">· · ·</div>

## 當「容器化」成了心理安慰劑，代理安全的真正起點在哪裡

這篇文章最刺痛開發者神經的地方，在於戳破了工程圈最常見的安全幻覺：把 AI 代理丟進 Docker，就以為已經完成隔離。現實中，為了省去設定 Git 認證、SSH key 或相依套件的麻煩，無數團隊會在 `docker run` 裡順手把家目錄唯讀掛載進去，並沿用預設網路——看似做了容器化，實測卻跟裸機執行沒有兩樣。只要代理會讀外部網頁、PR 留言或第三方工具回傳值，提示詞注入外洩靠的就是「讀得到金鑰＋發得出請求」，`:ro` 根本攔不住任何資料外洩。

對正在部署程式開發代理或自動化工作流的團隊來說，文章帶出兩個極具落地價值的工程做法。第一是「以驗證取代信任」：把 `"expect": "fail"` 的反向檢查當成每次工作階段啟動前的門禁，並特別防範 `inconclusive_denial` 這類假陽性漏洞（例如 HTTP 404 或指令缺裝卻被誤判成封鎖成功），否則沙盒設定只要在某次改版悄悄漂移，團隊根本無從察覺。第二是「憑證離盒」：與其祈禱模型不會把環境變數裡的 API key 印進 log 或送給外部 URL，不如由沙盒外的代理伺服器（proxy）注入認證標頭，並搭配短效、限縮單一儲存庫的 token，把最敏感的資產徹底移出模型的可見範圍。

不過，文章也留下一個在實務上不容小覷的灰色地帶：即使落實了出口允許清單，只開放 GitHub 與 npm registry 的 port 443，在真實開發場景裡，這些「合法允許清單網域」本身仍可能成為資料外洩通道——例如透過惡意套件查詢路徑、公開 issue、gist 或 webhook 夾帶工作區內的私有程式碼送出。換言之，網路允許清單能擋掉隨意連線的粗暴外洩，卻無法單獨取代最小權限的工作區隔離與短效憑證控管。真正穩健的防線，必須同時收緊檔案可見範圍、外部出口與憑證邊界，才能讓開發者真正告別一天按四十次「允許」的審批疲勞，把安全交回給可測試、可隨儲存庫版本控管的執行環境。
