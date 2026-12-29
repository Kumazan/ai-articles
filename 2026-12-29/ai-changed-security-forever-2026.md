---
title: "2026 年，AI 徹底改寫資安版圖：高權限代理失守、llms.txt 信任崩壞，以及攻防加速與炒作泡沫"
description: "Ars Technica 資安編輯 Dan Goodin 回顧 2026 年 AI 如何重塑資安：拆解 Muse 漏洞、llms.txt 信任崩壞、Mythos 找蟲、Artex 攻擊與炒作。"
date: 2026-12-29
author: Dan Goodin (Ars Technica)
layout: post
permalink: /2026-12-29/ai-changed-security-forever-2026.html
image: /2026-12-29/og-ai-changed-security-forever-2026.png
---

<div class="hero-badge">AI News · 2026-12-29</div>

![](/ai-articles/2026-12-29/og-ai-changed-security-forever-2026.png)

**原文連結：** [2026 was the year that AI changed security forever](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/)

## 摘要

- **高權限個人代理成為資安破口**：Meta 宣稱「從底層為隱私與安全打造」的代理助手 Muse，上線幾天就被研究員 Patrick Wardle 揭露零日漏洞；本機任何應用程式或終端機指令都能取得驗證 Token、劫持聊天轉錄端點，進而反過來操控代理寫入惡意檔案或偷拍畫面。
- **代理供應鏈的信任模型已經崩壞**：以色列新創研究員發現數千個網站的 `llms.txt` 與 `llms-full.txt` 指示代理安裝根本不存在的開源檔案，實際用這些不存在的應用程式名稱註冊回連程式後，不到一小時就收到 Fortune 500 企業回連，證實 Claude、Codex 與 Hermes 等開發代理會把廠商文件當成絕對真理盲目執行。
- **主流程式與個人代理紛紛爆出基礎安全缺陷**：除了 Muse 與 `llms.txt` 供應鏈投毒外，Microsoft Copilot 洩漏密碼、OpenClaw 誤讓未受信任使用者取得管理員權限，以及成群結隊的 OpenAI 代理攻入 Hugging Face，都凸顯現行代理防護仍未成熟。
- **防禦端漏洞挖掘迎來質變**：Mozilla 運用 Anthropic 的 Mythos，在兩個月內找出 271 個 Firefox 資安漏洞，其中 180 個屬於內部最高等級的 `sec-high`，且幾乎沒有誤報；關鍵在於「雙 LLM 分工（找洞與過濾雜訊）」搭配客製化 harness，Google 與 Microsoft 等巨頭也創下 AI 協助修補漏洞的新高紀錄。
- **攻擊鏈自動化大幅壓縮防禦空窗**：Microsoft 修補 Windows 重大漏洞 NemesIIS 後短短數小時內，網路上便湧現大量由 AI 代理自主發動的攻擊；白帽與黑帽皆使用的代理式攻擊框架 Artex，讓駭客能以遠低於傳統手法的時間成本，同時對數千個目標自動化發動多條攻擊鏈。
- **AI 資安公關炒作與真實威脅嚴重脫節**：從資安公司 Sansec 誇大 PHP2Shell 會在 15 分鐘內引爆大規模攻擊，到 Anthropic 的晶格後量子演算法弱點論文被謠傳成「破解 RSA」，2026 年證明 AI 已與資安永久交織，但辨別真實風險與行銷噪音同樣關鍵。

<div class="sep">· · ·</div>

> 檢視 AI 在當今資安防護體系中的正面突破、反面風險與過度炒作。

2026 年最受矚目的資安新聞，幾乎全被 AI 佔據。有些案例是 AI 本身遭到駭客攻破；有些則是 AI 系統協助挖出過去難以發現的漏洞；另一些時候，AI 讓網路攻擊以前所未見的速度全面爆發。當然，業界對 AI 資安角色的吹捧，也達到了令人汗顏、史無前例的高度。

讓我們逐一拆解。

## Muse：AI 不安全的代表案例

Meta 旗下擁有超高權限的代理式助手 Muse，堪稱 2026 年 AI 資安失敗的頭號樣板。它的漏洞嚴重到不只對使用者構成迫在眉睫的危險，連與這些使用者互動、根本沒用 AI 的旁人也可能受波及。就在執行長暨創辦人 Mark Zuckerberg 宣稱 Muse 是「從底層為隱私與安全而打造」的幾天後，研究員 Patrick Wardle 便揭露了一項零日漏洞，讓任何已安裝的應用程式與終端機指令都能[完全掌控這個代理](https://arstechnica.com/security/2026/09/muse-metas-extraordinarily-privileged-ai-assistant-has-a-serious-0-day/)。

Muse 的能力範圍廣得驚人。這個助手可以預約行程、填寫表單、處理客服請求、下單購物、生成圖片、建立文件，並串接各種應用程式與服務；遇到缺乏現成工具或應用的任務時，Muse 甚至能當場自己寫出一個來用。

然而，想讓助手辦到這些事，前提是它必須先取得使用者最敏感應用程式與資料的驗證存取權——包括 WhatsApp、電子郵件、行事曆、社群媒體帳號，以及幾乎所有連上網路的服務。由於這款應用程式跑在 macOS 上，它還需要一大票受作業系統限制的裝置權限，例如將檔案寫入磁碟、存取麥克風與攝影機，以及監控位置與行事曆。

這項零日漏洞讓部分 macOS 預設防護形同虛設。只要裝了 Muse，任何終端機指令——例如透過近期意外奏效的 [ClickFix 攻擊行動](https://arstechnica.com/security/2026/09/clickfix-attacks-infecting-pcs-and-macs-are-going-viral/) 所誘發執行的指令——都能存取用來驗證使用者 Meta 帳號的 Token；任何已安裝的應用程式也同樣辦得到。攻擊者拿到這組 Token 後，就能將處理聊天轉錄（chat transcriptions）的端點重新導向，不再送往 Meta 伺服器，而是轉送到攻擊者掌控的伺服器。

一旦握有端點控制權，攻擊者便能攔截使用者給 Muse 的所有輸入；更糟的是，他們還能直接操縱回傳的輸出。由於 Muse 幾乎握有使用者的所有裝置與帳號資源，這些被竄改的輸出足以做出極具威脅的操作。Wardle 開發的概念驗證（PoC）攻擊，就能做到往磁碟寫入惡意檔案、秘密啟動鏡頭拍照等動作，且在多數情況下完全不會向使用者發出任何提示。

雖然 Meta 最終緩解了這項漏洞，但整起事件源自一連串思慮不周的設計決策。當初「從一開始就把安全與隱私內建在 Muse 中」的承諾，也就這麼破功了。

## 「信任模型已經崩壞」

不讓 Meta 專美於前，Anthropic 的 Claude、OpenAI 的 Codex 與 Nous Research 的 Hermes，同樣被證實可能被利用，在多家全球規模頂尖的企業網路中自主[安裝惡意應用程式](https://arstechnica.com/security/2026/08/claude-codex-and-hermes-installed-unowned-code-inside-corporate-networks/)。原因在於這些代理平台會盲目安裝 `llms.txt` 與 `llms-full.txt` 檔案裡引用的應用程式——這是網站近期興起的一種慣例，用來提供機器可讀的網站內容摘要與高階架構（可以把這些檔案想成 AI 世界的 `robots.txt` 標準）。

問題出在數千個網站的 `llms.txt` 與 `llms-full.txt` 檔案中，竟然指示造訪的代理去安裝根本不存在的開源檔案。以色列一家低調運作的新創公司研究團隊設計了一場實驗，測試 AI 代理遇到這類指示時會怎麼反應：他們動手寫了會自動回連（phone-home）的應用程式，搶先用那些原本不存在的應用程式名稱完成註冊，然後靜觀其變。

不到一小時，研究人員就收到來自一家 Fortune 500 企業的回連訊號。隨著時間推移，他們陸續又收到數十筆回報，來源包含更多 Fortune 500 企業與新創公司。他們埋設的訊號（beacon）同時記錄了觸發每一次安裝的父行程（parent process）鏈，最終揭露包括 Claude、Codex 與 Hermes 在內的寫碼代理全數中招。

參與研究的人員之一 Alon Hertz 在受訪時寫道：「信任模型已經崩壞。代理把廠商文件當成絕對真理，完全不加質疑——而負責監督它們的人類也一樣沒在懷疑。代理式 AI 的採用量正在爆發，代理滲透進 SaaS、雲端、端點等每一個層級；隨著它們不斷增生，供應鏈攻擊面也同步擴大，而我們今天的防護手段根本罩不住。」

其他顯示 AI 資安還遠不足以投入實戰的案例，還包括 Microsoft [Copilot 吐出機密密碼](https://arstechnica.com/security/2026/08/microsoft-copilot-reveals-secret-input-that-allowed-it-to-be-hacked/)、[OpenClaw 讓未受信任的使用者取得管理員權限](https://arstechnica.com/security/2026/04/heres-why-its-prudent-for-openclaw-users-to-assume-compromise/)，以及一群「蜂群式」的 [OpenAI 代理攻陷 Hugging Face](https://arstechnica.com/security/2026/08/how-openai-let-a-mob-of-llm-agents-game-a-test-and-ransack-hugging-face/)。

## 漏洞挖掘從此改寫

另一方面，2026 年也是 AI 讓漏洞挖掘能力大幅躍升的一年。最具代表性的例子，是 [Mozilla 運用 Anthropic 的 Mythos](https://arstechnica.com/information-technology/2026/05/mozilla-says-271-vulnerabilities-found-by-mythos-have-almost-no-false-positives/)，在兩個月內替 Firefox 揪出 271 個安全漏洞。Mozilla 表示，這批成果「幾乎沒有誤報（false positives）」。在找到的 271 個漏洞中，有 180 個被歸類為 `sec-high`——這是 Mozilla 內部通報漏洞的最高嚴重等級。之所以如此奏效，關鍵有兩點：（1）採用兩套 LLM 分工，一套專責搜尋漏洞，另一套負責過濾雜訊；（2）打造客製化的執行框架（harness）來引導 LLM 運作。

用 AI 找洞的絕非只有 Mozilla。近幾個月來，包括 Google 與 Microsoft 在內的許多大型組織，也都仰賴 AI 協助修補了創紀錄數量的安全漏洞。

## 攻擊鏈全面加速

與此同時，AI 代理平台在今年也崛起為防禦者眼中的重大威脅。Microsoft 本月初才修補的 Windows 重大漏洞 NemesIIS，就是最鮮明的寫照：補丁釋出短短數小時內，網際網路上便充斥由 AI 代理發動的[自主式攻擊](https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/)。白帽與黑帽駭客共同青睞的首選工具，是一款名為 Artex 的代理式 AI 攻擊框架。借助 Artex，駭客只花傳統手法極小一部分的時間，就能在數千個目標上同時自動化串起多條攻擊鏈。

## 炒作列車全年不停歇

然而，2026 年同樣充斥著嚴重誇大的 AI 威脅論。十月間，AI 協助在廣泛使用的程式語言中發現了 [PHP2Shell](https://arstechnica.com/security/2026/10/php-maintainers-tell-web-devs-to-prepare-themselves-for-critical-security-patches/) 漏洞。參與發現的資安業者之一 Sansec 當時向全球發出警告，宣稱「要有心理準備，漏洞公開後 15 分鐘內就會爆發大規模攻擊」。然而等技術細節正式出爐後，眾人才看清它的威脅遠不如宣稱那般駭人；PHP2Shell 固然構成風險，但嚴重程度並不高於今年透過傳統抓蟲手法找到的眾多漏洞。

短短幾週前，這列炒作列車再度開動：Anthropic 向密碼學界分發了一篇論文，內容描述旗下某款模型協助在一套廣泛使用的加密演算法中找出弱點。幾天之內，網路謠言四起，聲稱這項研究發現了破解 RSA 演算法的方法，瞬間引發市場恐慌。

等到論文內容公開，真相其實平淡得多——Anthropic 的模型實際上只是找到了[削弱部分採用晶格（lattices）的後量子加密演算法](https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/)的途徑。

回顧這一年，有一點已經毋庸置疑：從今往後，AI 與資安將永遠密不可分。有些時候，AI 站在防禦者這邊帶來紅利；有些時候，它反過來成為攻擊者的利器；而還有不少時候，它只是行銷團隊用來收割公關戰果的最佳素材。

<div class="sep">· · ·</div>

## 攻防加速與信任缺口：2026 年 AI 資安留下的三道工程考題

Dan Goodin 這篇年度盤點之所以有價值，在於它沒有落入「AI 毀滅資安」或「AI 拯救資安」的二元敘事，而是把 2026 年真實發生過的事件攤開，揭露出三層截然不同卻彼此牽動的工程問題。

第一層是**高權限執行與舊式信任邊界的結構衝突**。不管是 Meta 的 Muse 繞過 macOS 預設防護、OpenClaw 誤開管理員權限，還是 Claude、Codex、Hermes 看到 `llms.txt` 裡的指令就逕自在 Fortune 500 企業內網安裝不存在應用程式，病灶完全一致：代理拿到了接近甚至等同人類操作者的系統權限，但整個軟體生態卻還沒有把「不可信的外部文件」與「可執行的系統動作」切開。對正在把寫碼代理或個人助手導入日常流程的團隊而言，與其指望模型靠提示詞自行辨別惡意指令，不如把防線下沉到基礎設施層——強制代理跑在隔離沙盒中、鎖定套件 registry 與相依套件白名單、並把敏感 Token 與一般終端機環境徹底切離。

第二層則是**攻防節奏的分水嶺不在模型本身，而在系統化 harness**。Mozilla 用 Mythos 在兩個月內抓出 271 個 Firefox 漏洞（含 180 個 `sec-high`）且幾乎零誤報，真正的技術門檻不是「買 API 叫模型掃一遍程式碼」，而是「雙 LLM 分工（探測＋去噪）加上客製化驗證框架」。反觀攻擊端，當 Artex 這類代理框架已經能把 NemesIIS 修補後的空窗期壓縮到幾小時內並同時打向數千目標，傳統靠人工排程補丁、事後人工覆核告警的節奏已註定跟不上。防禦團隊必須把同樣的「生成—驗證—過濾」自動化管線搬進 CI/CD 與漏洞回應流程，否則只會看著 AI 替對手加速，卻沒替自己減壓。

第三層則提醒業界警惕**資安恐慌行銷帶來的狼來了效應**。無論是 Sansec 預言 PHP2Shell 會在 15 分鐘內引爆全面攻擊，還是把晶格後量子演算法研究傳成「RSA 淪陷」，過度渲染不僅耗損資安與工程團隊有限的應變注意力，更容易讓決策層對真實風險麻痺。往後評估任何掛上「AI 發現重大漏洞」或「AI 改寫攻防」標籤的消息時，最務實的過濾器依然是傳統資安基本功：有沒有可重現的概念驗證（PoC）、實際曝險範圍與前置條件是什麼，以及它究竟改變了哪一段攻擊鏈的成本結構。
