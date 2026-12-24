---
title: "OpenAI 代理式開發實戰：Persistent Mode、Skydive 與 Dots 最佳實踐"
description: "OpenAI 開發者體驗負責人 Srivastav 解析 Persistent Mode、Skydive 與 Dots 三種代理模式，分享長時任務驗收與自動修補 PR CI 的實戰做法。"
date: 2026-12-24
author: Richard MacManus（Latent Space）
layout: post
permalink: /2026-12-24/openai-persistent-mode-skydive-dots.html
image: /2026-12-24/og-openai-persistent-mode-skydive-dots.png
---

<div class="hero-badge">Latent Space · 2026-12-24</div>

![](/ai-articles/2026-12-24/og-openai-persistent-mode-skydive-dots.png)

**原文連結：** [OpenAI Best Practices for Persistent Mode, Skydive and Dots](https://latent.space/p/openai-agentic-modes/)

## 摘要

- OpenAI 近期接連推出 `GPT-6.3 Astra` 的 `Persistent Mode`、語音優先的 `Computer Use` 工具 `Skydive`，以及持續普及的個人代理 `dots`，為開發者帶來三種截然不同的代理式互動模式。
- 過去模型執行任務約 30 到 45 分鐘就會提早停止，`Persistent Mode` 則將整項任務合併為單一超長回合，避免多回合 `goal mode` 造成的脈絡流失；OpenAI EMEA 開發者體驗與社群負責人 Vaibhav “VB” Srivastav 便藉此從官方開發者文件中重構並刪除了 20,000 至 30,000 行程式碼。
- 讓代理獨立跑上數小時甚至超過一天的前提，是事前把「好輸出與壞輸出」的具體量測標準定義清楚，並搭配專案 `AGENTS.md` 規範，以及 Slack、GitHub、Linear 等討論脈絡的存取權限。
- `Skydive` 採用 2026 年 10 月發布的 `GPT-6.1 Terra` 模型，改以即時影音串流取代截圖，速度比過往 `Computer Use` 快上 10 倍，適合跨版本 QA 等同步工作流，但目前仍有桌面隱私與高 token 成本兩大門檻。
- 在個人代理 `dots` 的日常用法上，Srivastav 每天早上與名為 Max 的代理語音通話 5 分鐘，盤點過去 12 至 24 小時的 PR、Slack 與郵件，只讓它起草回覆並自動預留 15 分鐘行事曆空檔，實際寄出仍由本人把關。
- 除了行程與溝通整理，他還讓 Max 長駐盯場自己所有 PR 的 CI 狀態，只要 CI 報錯就直接在同一筆 PR 內自動修正，展現開發者將重複性工程雜務委派給個人代理的具體做法。

<div class="sep">· · ·</div>

這個月對 OpenAI 來說相當忙碌：不只推出了 `GPT-6.3 Astra`（內含專為長時執行代理設計的 `persistent mode`），還發表了針對語音操控最佳化的 `Computer Use` 新產品 `Skydive`，同時也讓旗下個人代理 `dots` 走向全球。透過這一系列產品，OpenAI 為開發者提供了更多改變既有工作流程的工具。

為此，我們找來了最合適的受訪者——OpenAI 歐洲、中東與非洲區（EMEA）開發者體驗與社群負責人 [Vaibhav “VB” Srivastav](https://www.linkedin.com/in/vaibhavs10/)。我們深入聊了 `GPT-6.3` 長時代理工作負載的最佳實踐、`Skydive` 在 2027 年可能如何重塑開發者打造應用程式的方式，以及 VB 每天在工作中如何運用他的 `dot`。

## 如何善用 Persistent Mode

[GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) 最引人注目的新功能，是 Codex 裡推出的 `persistent mode`（Responses API 亦同步支援）。它讓開發者只要啟動一項任務，代理就能「獨立運作數小時，有時甚至超過一天」，並在執行過程中持續推理、評估任務進度。

Srivastav 認為，`persistent mode` 代表了代理式程式開發（agentic coding）至今的一次重大演進。

「一年前，模型有個通病——不管你交給它什麼任務，它最多只會在單一任務上花半小時或 45 分鐘，接著就放棄了……或者乾脆提早收工，」他說。

他接著指出，先前的「權宜之計」是代理式開發中的 `goal mode`，也就是讓代理透過[多回合循環](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)逐步逼近預先定義的結果。

但 Srivastav 解釋，這種做法「相當耗損資訊（quite lossy）」，因為每切換一次回合，脈絡就會有所流失。`Persistent mode` 的設計目標，正是省去反覆切分小回合的需求。

「`persistent mode` 本質上做的事，是把整項任務延展成單一巨大的回合（one singular gigantic turn），」他解釋道。

說到應用案例，大家都看慣了每次新模型發布時，AI 意見領袖在 X 上必秀的 3D 影片生成示範。

Srivastav 雖然也提到這類創意用途，但他強調：「我們同時看到一些相對枯燥的任務出現明顯轉折點——像是程式碼遷移、升級程式碼庫，或是替既有的老舊系統，甚至正在規劃中的新程式碼庫，紮實跑完一次安全稽核。」

談到自身使用 `persistent mode` 的實例，Srivastav 分享，他靠這項功能從 OpenAI 的開發者文件中清掉了 20,000 到 30,000 行程式碼。

「我們先前替元件建了一大堆抽象層，而 `6.3 Astra` 基本上能把這些元件逐一比對出來，確保只要能共用的程式碼都盡可能重複利用。」

## 長時執行任務該怎麼測試與驗證

既然 `persistent mode` 能在單一回合裡連續跑這麼久，我接著問他：這是否意味著開發者在任務開始前，必須花更多心思設計長達數小時執行期間所需的驗證檢查（verification checks）？

Srivastav 回覆，關鍵在於先定義清楚「什麼才是好輸出」。如果是視覺類型的任務，標準很直觀——長得像 X 或 Y 就行。但遇到程式碼重構這類工作，前期就得投入更多準備功夫。

「比方說，我們想幫某個網頁服務、API 引擎，或是模型推論引擎縮短幾秒的冷啟動時間。碰到這類需求，你真的得把細節講透：你量測的指標究竟是什麼？怎樣才算好輸出？怎樣算壞輸出？只要我在這件事上花夠時間，接下來就放手讓代理自己跑。」

除了定義驗收標準，這套流程還得搭配其他最佳實踐——例如在專案的 [AGENTS.md](https://agents.md/) 檔案裡寫明指引與護欄，並讓代理存取 Slack、GitHub、Linear 等工具中的相關討論脈絡。

## 適合同步工作流的 Skydive

同樣於本月登場的 [Skydive](https://openai.com/index/meet-skydive/)，是速度比過往快上 10 倍的 `Computer Use` 版本，目前已針對部分付費方案開放於 Mac 與 Windows 版 ChatGPT 桌面應用程式（英國與歐洲地區的可用範圍則較受限）。它以語音指令為主要設計情境，但也支援文字輸入，底層採用的是 2026 年 10 月發布、專為高速電腦操作打造的 `GPT-6.1 Terra` 模型。

Srivastav 舉了一個日常例子：他讓 `Skydive` 找出並刪除自己近期下載的一堆大型檔案，「要是換成我一個資料夾一個資料夾慢慢翻，肯定得花掉不少時間。」

*（原圖說明：`Skydive` 與過去 `Computer Use` 的運作差異在於改採即時影音串流，而非逐張截圖。圖片來源：OpenAI）*

不過，`Skydive` 目前仍有兩個相當棘手的潛在門檻。第一是隱私問題，因為使用時必須把桌面畫面以即時串流方式傳送出去；第二則是成本——它非常消耗 token。

假設到了 2027 年，尤其是成本這塊能明顯降下來，開發者會怎麼用 `Skydive`？Srivastav 表示，OpenAI 已經觀察到有工程師拿它來探索並編排工作流程，例如跨應用程式版本執行 QA 測試。

他認為，`Skydive` 真正大放異彩的地方是「同步工作流（synchronous workflows）」——也就是多件事同時發生的情境。他舉例，開發者可以先做完一個新設計，接著直接讓 `Skydive` 從不同使用者的視角去檢視與操作。

Srivastav 把 `Skydive` 比喻成一位可以和你隨時討論整個程式碼庫的隊友，而且你在聊天的同時，就能交代它各式各樣的指令，由它「以極快的同步方式」立刻動手執行。

這在人類隊友身上當然是不可能的任務。但對 Srivastav 而言，`Skydive` 感覺就像是「把隨時待命的代理真正帶到你眼前的下一步」。

## 把 Dots 當成貼身助理——也拿來處理枯燥的寫程式雜務

個人代理是整個 2026 年的一大趨勢，市面上陸續出現 `Claude Duet`、`SpaceXAI` 的 `Grok Bot`，當然還有 OpenAI 自家的 `dots`。我問 Srivastav，他平常身為開發者，是如何把 `dots` 融入每天的工作中？

他先提到，OpenAI 內部每個人使用 `dot` 的習慣都不太一樣。以他自己來說，每天一早會先「打電話」給他的 `dot`——他用自己那隻 12 歲的拉布拉多犬的名字，幫它取名叫 Max。

「我就打給它聊個五分鐘，跟它說：嘿，幫我順一下過去 12 小時發生了什麼事？或是過去 24 小時有哪些進展？哪些 PR 已經合併了？還有哪些漏掉沒處理？Slack 上有沒有我該優先看的訊息？有沒有哪封信現在就得回？」

接著，他會和 Max 一起逐項檢視需要回覆的清單。不過他也補充，自己只會讓 `dot` 先擬好草稿，真正按下送出還是會等進辦公室後再親自處理。而在白天工作期間，Max 也會持續幫他盯著 Slack 頻道。

他還維護了一個個人專屬的 ChatGPT 頁面，交由 `dot` 協助整理，裡頭列出待審核的 PR、需要回覆的對象，以及後續要追蹤的點子。更棒的是，他還會讓 `dot` 直接幫他把執行這些事項的時間先預留好。

「它會去掃我的行事曆，找出 15 分鐘的空檔直接鎖定起來，還會標註好：這段時間拿來審查這份內容、這段時間要跟某個人談事情。」

*（原圖說明：VB 示範如何用 Max 安排會議，詳見其 [LinkedIn 貼文](https://www.linkedin.com/feed/update/urn:li:activity:7534037250909728768/)。）*

Srivastav 指出，這些工作以前多半會交給行政業務夥伴（EBP，Executive Business Partner）或助理來打理；這正是他在職場上最主要使用 `dot` 的方式。

不過他也補充，自己同樣會把 `dot` 派去處理寫程式的枯燥雜務，像是照顧 CI（持續整合，continuous integration）。

「我就直接讓 Max 盯著我所有 PR 的 CI 狀態。我給了它一條常駐指令：只要 CI 出現任何錯誤，就直接在我的 PR 裡把它修好。」

## 3 種全新的互動模式

雖然 `dots` 不算全新的概念，但人們該如何善用它，目前仍在摸索演進中。觀察 Srivastav 怎麼把它融入開發者的日常節奏，確實相當有意思；尤其是如果你正被 PR 與程式碼審查（code review）淹沒，每天早上打一通電話向自己的 `dot` 對焦，很值得一試。

至於 `Persistent Mode`，無論你背後使用的是哪一套代理框架（harness），它都正在成為 2027 年 AI 工程領域的重要趨勢。Srivastav 在這裡點出的核心關鍵在於：放手讓代理展開長時運作之前，務必先把「好輸出的標準」定義清楚。

而 `Skydive` 則是這三種新型代理互動模式裡目前最不成熟的一項。不過只要未來一年成本能往下壓、隱私疑慮也能稍微緩解，語音模式結合高速電腦操作，預期將會讓同步工作流變得更加普及。

<div class="sep">· · ·</div>

## 從對話框走向分層委派：代理工作流的真正考驗

這篇訪談最有價值的訊號，不只是 OpenAI 近期三項產品的功能盤點，而是代理式開發正沿著「執行週期與互動方式」自然分化成三層：`Persistent Mode` 對應數小時到數天的深度非同步重活（重構、遷移、稽核），`Skydive` 對應即時影音串流的同步操作（跨版本 QA、互動探索），`Dots` 則負責全天候常駐的輕量監控與協調（晨間簡報、行事曆切塊、PR CI 巡檢）。對工程團隊來說，試圖靠單一對話框吃下所有開發任務的階段已經過去，接下來拼的是如何替不同類型的任務配對合適的執行模式。

把多回合任務整併成「單一巨大回合」雖然能減少脈絡耗損，卻也把風險往前推到規劃階段。當代理一口氣跑上十幾個小時，傳統靠人類在回合間順手拉回正軌的安全網隨之消失；開發者的核心工作因而從「親手寫實作」轉移為「定義可量測的驗收規格、測試基準與 `AGENTS.md` 護欄」。如果團隊平常就說不清楚怎樣才算「好輸出」，單純把執行時間拉長只會更快製造出龐大卻難以審查的技術債。

文中透露的權限分界也值得借鏡：對外溝通（Slack、郵件）只讓代理起草、由人類把關寄出，因為社交互動難以自動驗證且出錯代價高；對內則放手讓代理在 CI 失敗時直接修補 PR，因為測試管線本身就有明確標準的自動化閘門。反觀 `Skydive` 必須即時串流整個桌面畫面且極度耗費 token，在企業合規、機密程式碼保護與帳單可控性獲得解決之前，短期內恐怕仍只適合放進隔離沙盒或專機 QA 環境，距離進駐主力開發工作站還有一段路要走。
