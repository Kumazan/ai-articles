---
title: "Anthropic 認錯：長達兩年半將 Claude 對話標題誤傳給第三方防詐欺廠商 Sift，全方案皆受影響"
description: "Anthropic 證實兩年半來誤將 Claude 對話、專案與 Artifact 標題及部分手機定位傳給 Sift；本文整理受影響產品、獨立實測對照與自保步驟。"
date: 2027-01-01
author: JP Caparas（Sulat）
layout: post
permalink: /2027-01-01/anthropic-sift-chat-titles-leak.html
image: /2027-01-01/og-anthropic-sift-chat-titles-leak.png
---

<div class="hero-badge">AI News · 2027-01-01</div>

![](/ai-articles/2027-01-01/og-anthropic-sift-chat-titles-leak.png)

**原文連結：** [Anthropic says it sent Claude chat titles to Sift by mistake（Sulat / JP Caparas）](https://news.sulat.com/2027/01/01/anthropic-sift-data-sharing/)

## 摘要

- **誤傳期間長達兩年半且涵蓋所有方案**：Anthropic 在[官方說明頁面](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)坦承，自 2024 年 6 月至 2026 年 12 月期間，誤將網頁版與桌面版 Claude（所有方案，含個人與企業方案）的對話、專案與 Artifact 標題傳送給第三方防詐欺廠商 Sift。
- **標題與網址可能夾帶真實提示詞，部分手機定位亦受波及**：雖然完整對話內容未外傳，但對話標題有時會逐字引用使用者的提示詞，也可被使用者手動編輯；內含預填提示詞的網址與 Claude Console 的搜尋／篩選字串亦可能外洩。此外，於 2025 年 9 月至 2026 年 7 月間釋出的手機版應用程式，若使用者曾授予位置權限，Sift 也可能收集到裝置定位。
- **開發者 API 與雲端託管服務未受影響**：Claude API、終端機版 Claude Code（CLI）、Claude for Government、透過 Amazon Bedrock／Google Vertex AI／Microsoft Foundry 使用的 Claude，以及第三方（3P）模式的 Claude Desktop 皆不在受影響之列；但網頁版與桌面版 Claude Code 及 Claude Duet 仍有特定月份受影響。
- **外流範圍遠超先前 Umber Finch 事件**：先前遭關閉的隱藏裝置檢查測試 Umber Finch 僅波及不到 10% 的 Claude Desktop 個人帳號，且未涵蓋 Team 與 Enterprise 方案；此次 Sift 事件則遍及網頁版與桌面版全方案。
- **外部研究揭發隔日才發布公告，獨立實測截獲 65 字元標題**：Claude 使用者 David Bellamy 先行公開夾帶私人對話標題的網路請求，作者 JP Caparas 隨後於 12 月 31 日獨立實測 Sift 腳本，確認請求中含有被截斷至 65 字元的對話標題，但未包含對話訊息本體；與官方說法的主要差異在於 12 月底的設定已將網址中的提示詞清除，但官方並未說明這道過濾器是何時加入。
- **工程主管公開致歉但關鍵細節仍未交代**：Anthropic 工程主管 Rahul Patil 於 X 公開致歉並提出四項改善承諾，然而受影響人數、是否個別通知、實際發現時間、2026 年 7 月停止收集定位的原因，以及 Sift 完成刪除的確切時限，至今均未說明。
- **使用者與企業應立即採取的六項防護動作**：重新整理網頁分頁並重啟 Claude Desktop、確認手機版更新至 `1.260709` 或以上版本、檢視並關閉非必要的定位權限、替敏感對話改名、評估向 Anthropic 與 Sift 提出資料查詢／刪除申請，並通知企業隱私團隊評估風險。

<div class="sep">· · ·</div>

Anthropic 證實，已將使用者的 Claude 對話標題傳送給負責偵測詐欺的外部廠商 Sift。根據其[官方說明頁面](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)，這起事件屬於非預期誤傳，持續期間從 2024 年 6 月一路延續至 2026 年 12 月；部分手機應用程式使用者的位置資料也遭到共用。

Anthropic 表示，完整對話內容並未外傳，Sift 也正與該公司合作刪除相關資料。

這份公告發布的前一天，一位 Claude 使用者 David Bellamy 才剛公開一筆送往 Sift 的網路請求，其中赫然包含他私人對話的標題。筆者也已於 12 月 31 日[核對 Bellamy 提供的檔案，並親自實測 Sift 的腳本](https://news.sulat.com/2026/12/31/claude-chat-titles-sift/)。

## 現在應該立刻做的事

- **電腦端請重新整理並重啟軟體**：Anthropic 建議重新載入所有已開啟的 Claude 或 Claude Duet 瀏覽器分頁，並重新啟動 Claude Desktop。
- **手機端請確認 App 版本**：必須更新至 `1.260709` 或更新版本。iPhone 版目前已遠高於此版號，但若先前曾關閉自動更新，務必手動檢查確認。
- **檢查手機 App 的定位權限**：前往手機系統設定檢視 Claude 的位置存取權；若沒有必要讓 Claude 掌握所在位置，直接關閉。
- **重新命名敏感對話**：Anthropic 僅表示正在為所有使用者修復問題，並未確認修復是否已全部完成。把標題改成平淡無奇的名稱有助於減少後續外洩資訊，但無法撤回先前已經傳送出去的標題。
- **主動查詢或申請刪除個人資料**：[Anthropic 隱私權政策](https://www.anthropic.com/legal/privacy)說明了如何申請資料副本或要求刪除；Sift 也設有[專屬的資料請求表單](https://sift.com/data-request/)。
- **若在工作中使用 Claude，請通報企業隱私團隊**：官方公告明載涵蓋「所有方案（all plans）」，而對話標題往往會包含客戶名稱與機密專案代號。

## 究竟有哪些資料被傳送出去

Anthropic 坦言「我們不應該傳送這些資料」，並在說明中列出三類外流資料：

多數時候，對話標題是由 Claude 自動生成的簡短摘要，但 Anthropic 明確指出，標題「也可能逐字引用提示詞」，且使用者本身可以編輯標題。換句話說，即便官方強調完整對話內容未遭外傳，使用者的原始提問字句仍可能透過標題流向第三方。

頁面網址（page addresses）同樣被送往 Sift。部分連結會以「預先填入提示詞」的方式開啟 Claude，該段提示詞就嵌在網址當中；Anthropic 表示，這些網址「可能包含了該提示詞」。此外，開發者平台 Claude Console 也在波及範圍內，其頁面網址可能夾帶搜尋文字、用量篩選條件，或分享自 Playground 連結的提示詞開頭內容。

至於位置資訊的外洩，則僅限於在 2025 年 9 月至 2026 年 7 月間釋出的手機版應用程式，且前提是使用者曾經允許 Claude App 存取裝置位置；Anthropic 表示，Sift「可能已收集到」這些定位資料。

## 受影響的產品與時間範圍

以下整理官方公告中各項受影響產品的發生期間，以及明確排除在外的服務管道。

| 產品／服務 | 受影響範圍與資料類型 | 時間期間 |
| --- | --- | --- |
| Claude 網頁版與 Claude Desktop | 所有方案（含個人與企業方案），對話、專案與 Artifact 標題 | 2024 年 6 月至 2026 年 12 月 |
| Claude Code 網頁版 | 標題資料 | 2026 年 1 月至 5 月 |
| Claude Code（Claude Desktop 內） | 標題資料 | 2026 年 1 月至 12 月 |
| Claude Duet（網頁版與 Claude Desktop） | 標題資料 | 2026 年 9 月至 12 月 |
| Claude 手機版（iOS／Android） | 僅限曾授予位置權限的裝置定位資料 | 2025 年 9 月至 2026 年 7 月釋出版本 |

Anthropic 特別排除以下服務未曾傳送標題：Claude API、終端機版 Claude Code（CLI）、Claude for Government、透過 Amazon Bedrock／Google Vertex AI／Microsoft Foundry 存取的 Claude，以及處於第三方（3P）模式的 Claude Desktop。

相較於 Anthropic 在 12 月緊急關閉的隱藏裝置檢查模組 [Umber Finch](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)，此次事件影響面更為廣泛。當時那項[測試](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)僅涵蓋不到 10% 的 Claude Desktop 個人帳號，且從未在 Team 或 Enterprise 方案上執行；而這回的 Sift 誤傳則橫跨網頁版與桌面版的所有方案。

## 與獨立實測結果的對照

筆者使用 Claude 自身的設定，在一個模擬對話的測試頁面上執行 Sift 腳本，並在任何請求離開本機前將其全數攔截。整個測試過程並未登入真實的 Claude 帳號。

下表對照筆者 12 月底的獨立實測結果與 Anthropic 官方公告內容。

| 資料項目 | 筆者獨立實測 | Anthropic 官方公告 |
| --- | --- | --- |
| 對話標題 | 出現在請求中，並被截斷至 65 字元 | 不慎誤傳 |
| 對話訊息本體 | 未出現在請求中 | 未分享完整對話內容 |
| 網址中的提示詞 | 已遭清除（blanked out） | 可能已包含在內 |
| 手機定位資訊 | 未測試 | 少數情況下可能已收集 |

筆者的測試採用的是 Claude 在 12 月底的設定檔。雙方最關鍵的落差在於網址中的提示詞：實測時的設定確實有指示 Sift 腳本抹除這段內容，但 Anthropic 的公告涵蓋長達兩年半的時間，並未說明這道過濾機制是在何時才補上的。

這支相同的腳本同時也會收集電腦與瀏覽器的硬體細節，相關內容筆者已在[另一篇關於 Claude Desktop 裝置檢查的報導](https://news.sulat.com/2026/12/30/claude-desktop-sift/)中逐一拆解。

事實上，對話標題被夾帶送出並非第一次被人看見。隱私權機構 Kaamel 早在 10 月[測試 Mac 版應用程式時](https://www.kaamel.com/blog/en-claude-desktop-privacy-audit)，就曾寫明發現一筆請求「同時攜帶頁面網址與標題」，只是 Kaamel 當時誤以為這些資料是先送往 Anthropic 自家伺服器。

## 工程主管公開致歉

Anthropic 工程主管 Rahul Patil 於紐西蘭時間 1 月 1 日（美國時間仍為除夕夜）在 [X 平台發表致歉聲明](https://x.com/AnthropicAI/status/2138823724597948788)。

Patil 寫道：「我們在過去一週內揭露了兩起隱私事件，你很可能是在其他地方先讀到消息，才直接聽到我們的說法；我們在與各位溝通這件事上確實太慢了。」

他在聲明中提出四項承諾，表示 Anthropic 接下來將會：

- 發布一套可供外界檢視與問責的隱私原則
- 全面稽核與每一家合作廠商的資料往來安排，並公開查核結果
- 重新盤點公司收集的所有資料，移除所有非必要項目
- 在這個領域投入更多人力與基礎設施資源

## Anthropic 尚未交代的四個關鍵問題

除了已確認的事項外，公告中仍有以下核心疑問付之闕如：

- 究竟有多少使用者受到影響，以及公司是否會主動個別通知受害者
- 公司確切是在哪一天發現這個問題（公告僅含糊寫著「近期」）
- 為何手機定位資料收集會在 7 月釋出的版本後停止，卻拖到數個月後才對外揭露
- Sift 預計何時完成資料刪除作業（公告僅寫「儘速」）

此外，Anthropic 宣稱已獲得 Sift 保證，不會使用這些對話標題來訓練模型。然而筆者並未查到 Sift 針對此事發表任何公開聲明；相反地，Sift 的[一般服務隱私聲明](https://sift.com/site-privacy)明載，該公司會使用客戶資料訓練其詐欺偵測模型，並保留「於收到刪除請求後，依法可能仍需保留並繼續處理個人資訊」的條款。

## 醫療巨頭也曾發生過類似事件

第三方廠商的追蹤腳本往往預設會擷取頁面資訊，因此網站擁有者必須自行把關、過濾掉所有不該外流的機密欄位。2024 年，美國醫療機構 Kaiser Permanente 就曾[通知病患](https://oag.ca.gov/system/files/Affected%20Individuals%20Notification%20Letter%20FINAL.pdf)，其網站與應用程式內建的第三方工具，可能會將病患姓名與健康百科搜尋紀錄傳送給 Google、Microsoft Bing 與 X。

當時 Kaiser Permanente 移除相關工具，並宣布將主動[通知 1,340 萬名受影響民眾](https://techcrunch.com/2024/04/25/kaiser-permanente-health-plan-millions-data-breach)。反觀 Anthropic 目前僅發布了一篇說明中心網頁，完全隻字未提是否會通知個別使用者。

與此同時，Anthropic 在美國已因 Umber Finch 事件遭到集體訴訟——[該起訴訟](https://news.sulat.com/2026/12/31/anthropic-claude-class-action/)甚至是在此次 Sift 公告釋出前就已正式遞狀。Anthropic 表示，目前仍在持續調查究竟還有哪些資料流入 Sift，若有新發現會再更新說明頁面。

### 資料來源

- [Chat titles and location data erroneously shared with our fraud prevention provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)，Anthropic（2027 年 1 月 1 日更新）
- [Statement from Rahul Patil](https://x.com/AnthropicAI/status/2138823724597948788)，Anthropic on X（2027 年 1 月 1 日）
- [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)，Anthropic（2026 年 12 月）
- [Evidence files](https://github.com/DavidBellamy/claude-sift-beacon-evidence)，David Bellamy（2026 年 12 月）
- [Claude Desktop privacy audit](https://www.kaamel.com/blog/en-claude-desktop-privacy-audit)，Kaamel（2026 年 10 月）
- [Privacy Policy](https://www.anthropic.com/legal/privacy)，Anthropic
- [Service Privacy Notice](https://sift.com/site-privacy)，Sift
- [Claude by Anthropic](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684)，App Store
- [Notice of data breach](https://oag.ca.gov/system/files/Affected%20Individuals%20Notification%20Letter%20FINAL.pdf)，Kaiser Permanente（2024 年）
- [Health insurance giant Kaiser will notify millions of a data breach](https://techcrunch.com/2024/04/25/kaiser-permanente-health-plan-millions-data-breach)，TechCrunch（2024 年 4 月）

<div class="sep">· · ·</div>

## 「沒傳完整對話」不能當作免責盾牌：AI 產品供應鏈預設資料外洩的結構性警訊

這起事件最令人不安的，並不是單一工程團隊忘記過濾某個欄位，而是它徹底暴露了當代 AI 產品架構與傳統 Web 追蹤生態之間的嚴重錯配。對一般電商或內容網站來說，第三方防詐欺腳本預設抓取 `document.title` 與 `window.location` 或許只是行之有年的標準動作；但在生成式 AI 對話介面裡，這兩個欄位從來不是無害的中繼資料——系統會自動把使用者的提問濃縮成標題，甚至直接逐字照抄，開發者與團隊更會在網址中塞入預填提示詞與搜尋字串。把傳統 SaaS 腳本原封不動貼進 AI 應用，等於在主對話管線之外開了一扇未經審查的側門。

更值得企業客戶與技術主管警覺的是「產品面」與「API 面」的信任斷層。過去許多組織評估 AI 工具合規性時，常聚焦在「會不會拿對話去訓練模型」或「API 有沒有零資料保留（ZDR）」，卻忽略了同一間供應商的網頁版、桌面版、Claude Code Desktop 與行動端 App，往往掛載了完全不同一套遙測、風控與第三方子處理商（subprocessor）腳本。這次 API、CLI、Bedrock 與 Vertex AI 皆全身而退，但涵蓋 Team 與 Enterprise 在內的全方案網頁與桌面使用者卻持續外洩長達兩年半，這正是「控制平面（control plane）與推論平面治理脫鉤」的教科書級案例——模型推論管線簽了再嚴格的 DPA，也攔不住前端瀏覽器與 Electron 外殼發出去的一支追蹤信標。

最後，從外部研究員先抓包、Kaamel 早在兩個月前就記錄到異常卻誤認去向，到官方「在別處先爆出來才認錯」，也凸顯了目前 AI 產業缺乏主動出站資料稽核（egress auditing）的事實。真正讓團隊安心的做法，從來不是等待廠商公布一套新的「隱私原則」或依賴口頭承諾「對方不會拿標題去訓練」；而是把桌面端與網頁端 AI 工具視為一般高風險第三方軟體，在敏感工作流優先採用隔離更清晰的 API／CLI 通道，並對前端外連網域、請求酬載與行動端系統權限進行常態化驗證。否則，「沒傳完整對話」這種說法，終究遮不住早已在標題欄與網址列裸奔長達兩年半的機密資訊。
