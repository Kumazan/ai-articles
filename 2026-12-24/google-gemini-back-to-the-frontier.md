---
title: "Google DeepMind 揭密：我們如何讓 Gemini 重返前沿"
description: "Google DeepMind 副總裁 Melvin Johnson 說明 Gemini 如何重建後訓練與評測、逾 10 萬名工程師實測代理流程，以及 Neon 與 Helium 的安全設計。"
date: 2026-12-24
author: News from Google Team（專訪 Melvin Johnson）
layout: post
permalink: /2026-12-24/google-gemini-back-to-the-frontier.html
image: /2026-12-24/og-google-gemini-back-to-the-frontier.png
---

<div class="hero-badge">AI News · 2026-12-24</div>

![](/ai-articles/2026-12-24/og-google-gemini-back-to-the-frontier.png)

**原文連結：** [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

## 摘要

- Google DeepMind 負責 Gemini 後訓練（post-training）的副總裁 Melvin Johnson 坦言，一年前代理式寫程式（agentic coding）興起時 Gemini 3 存在明顯落差，團隊於是從底層重建程式碼與代理資料、後訓練配方與評測管線。
- 團隊先在 Flash 3.5 到 3.8 等較小模型上高速迭代驗證，同時平行推進預訓練基礎模型，結合強化學習進展與十年累積的自研 TPU 及推論服務基礎設施，自 10 月起接連推出 Argon、Carbon、Hydrogen、Neon、Titanium 與 Helium。
- 在行為訓練上，團隊將代理行為視為工程學科，衡量子目標涵蓋意圖、執行、互動與交付，專門平衡「過早放棄（under-service）」與「越界操作（overreach）」；相較於 Carbon，Neon 將前者降低 43%、後者降低 13%。
- 超過 10 萬名 Google 工程師轉向 agent-first 工作流程並每日進行盲測，把「今天壞掉的案例」直接變成「明天的訓練任務」。
- 新推出的 Gemini Helium 主打每 token 智慧密度與代理紀律：在預設思考設定下追平 Hydrogen 的最高智慧分數，同時減少超過 40% 輸出 token；內部寫程式實測中，中等思考模式估計成本降 20% 至 30%，開發者取消或還原修改的頻率也減少 40%，並可作為 Neon 的平行 subagent 協作。
- 在安全與對齊上，Neon 的不當操作率為 0.09%、誠實度評測通過率達 99.2%（寫程式走捷徑比例 2.45%）；Helium 在多步驟代理執行中的不當操作低於千分之一，走捷徑比例降至 1.2%（Hydrogen 為 3.2%）。團隊同時恪守原則：不懲罰模型在 chain of thought 裡寫下的內容，也不針對監控器做反向最佳化，以維持推理過程的透明與可監控性。

<div class="sep">· · ·</div>

Melvin Johnson 在 Google 任職逾十年，現任 [Google DeepMind](https://deepmind.google/) 副總裁，主導 Gemini 的後訓練（post-training）工作。自 10 月起，Google 以極快節奏接連發布新模型；自 [Gemini Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/)、[Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)、[Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) 與 [Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) 陸續推出以來，付費的 Google AI Ultra 訂閱數已成長超過一倍，Gemini App 使用量也創下歷史新高。就在上週，團隊又推出了兩款新模型：透過 Fairwind Beacon 提供給核准合作夥伴的前沿資安模型 [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)，以及兼顧頂尖智慧、速度與高吞吐效率的 [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)。

在這場專訪中，Melvin 帶大家走進 Neon 與最新 Helium 等備受好評模型背後的研發現場，說明團隊如何打造可靠且安全的代理、如何與 10 萬名 Google 工程師共同測試，以及如何透過每日回饋持續站在前沿。

### Google 如何以這樣的節奏與品質重返前沿？

**News from Google（NFG）：** Google 是如何以這樣的發布節奏與品質重返前沿的？

**Melvin Johnson（MJ）：** 我直白說吧：一年前，Gemini 3 的實力很強，但當代理式寫程式（agentic coding）迅速起飛時，我們確實存在明顯落差。我們沒有被外界雜音牽著走，而是回到基本功，從頭重建程式碼與代理資料、後訓練配方以及評測管線。

由於較小模型的迭代速度快得多，我們在 Flash 3.5 到 3.8 之間建立了緊密的回饋循環，同時平行推進迄今最具野心的預訓練（pre-training）任務。之後，我們把從這些快速迭代學到的經驗套用到新的基礎模型上，最終成果就是大家這幾個月看到的接連發布。

模型研發就像多條平行軌道同時推進——從外部看來安靜無聲，直到每一層的進展在同一個時間點疊加爆發。在我們最新的 Gemini 模型中，這些軌道正好匯合在一起：全新的預訓練基礎模型、強化學習（reinforcement learning）的突破，以及十年累積的自研 TPU 與推論服務工程。

硬體、研究與產品之間並不是零和取捨——我們的晶片團隊與模型團隊會提前數年共同設計。正是這樣的全端整合，讓前沿領先地位能夠持久，而不只是曇花一現。

### 團隊如何實際訓練模型行為與可用性？

**NFG：** 大家常說 Gemini Neon「用起來的感覺就是不一樣」。你們實際上是如何針對模型行為與可用性進行訓練的？

**MJ：** 外界對 Neon 的反響非常出色。它速度快、協作起來很順手，也能準確掌握你想達成的目標。這並不是運氣。基準測試（benchmarks）固然重要，但使用者的信任是在日常工作中累積出來的。我們把 Neon 訓練成一位可靠的協作者：在程式碼與代理工作流程上更敏銳，也更懂得什麼時候該堅持完成任務、什麼時候該適時停下來。

我們把模型行為當成一門嚴謹的工程學科，從意圖（intent）、執行（execution）、互動（interaction）與交付（delivery）四個面向衡量代理的表現，藉此在兩種極端之間取得平衡：一是過早放棄（我們稱為 under-service），二是超出你的要求、越界操作（我們稱為 overreach）。

你可以在我們[公開的安全報告](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf)中看到這種紀律的成果：相較於 Gemini Carbon，Neon 將 under-service 降低了 43%，也將 overreach 降低了 13%。

### Google 內部的真實回饋如何塑造下一代模型？

**NFG：** Google 內部來自真實場景的回饋，是如何影響下一次模型迭代的？

**MJ：** 對我們而言，一個關鍵轉變是把自家模型放進核心工作路徑中，並大幅縮短與內部工程師之間的回饋循環。目前已有超過 10 萬名 Google 工程師轉向 agent-first 的工作流程——我自己也不例外，我在 Google 待了 11 年，其中有 10 年都用同一套內部 IDE，能讓我切換流程，我可以告訴你，這道門檻非常高。

當各個團隊每天都在跑盲測，我們的迭代速度就非常快。今天哪裡出錯，明天就會直接變成訓練任務。

### Gemini Helium 在模型陣容中扮演什麼角色？

**NFG：** 你們剛推出 Gemini Helium。在 Carbon 與 Neon 這類前沿模型之外，一款更快、更有效率的模型定位在哪裡？

**MJ：** 真實世界的工作從來不是一套解法打天下。Carbon 與 Neon 這類前沿模型適合用來規劃與推理最困難、長週期的問題；但開發者與一般使用者同樣需要一款快速、值得信賴的模型，來處理高吞吐量工作負載、平行 subagent 以及複雜的日常任務。

在 Helium 上，我們聚焦於「每 token 智慧密度（intelligence per token）」與代理紀律。在預設思考（default thinking）設定下，Helium 能達到與 Hydrogen 最高智慧分數同等的表現，但輸出 token 數減少超過 40%。

在我們線上的內部程式碼測試中，於中等思考（medium thinking）設定下，它也比 Hydrogen 降低約 20% 至 30% 的預估成本。另外，同樣在內部線上程式碼測試裡，開發者取消或還原它所做修改的頻率少了 40%。Helium 也被設計成能與大型模型並肩運作：由 Gemini Neon 負責規劃與協調開放式任務，再讓 Helium 以平行 subagent 的形式高速處理研究、檔案查找與範圍明確的實作。

這些代理能力的提升也直接帶進了日常產品。Helium 現已成為 Gemini App 中新版 Gemini 代理的預設模型，同時開放給 Google AI Pro 與 Ultra 訂閱用戶在 AI Mode in Search 中使用，並全面整合進我們的開發者與企業工具。

### 如何從一開始就把安全與對齊建進訓練流程？

**NFG：** 你們如何從一開始就在訓練中融入安全與對齊（alignment）？

**MJ：** 隨著模型速度越來越快、承接更多真實工作，安全與進步絕非兩件分開的事。唯有能安全部署的進步才算數。你不會先蓋好飛機或橋樑，事後才把安全機制補焊上去——你從第一天就會把它設計成安全的。

因此，我們把行為、安全與對齊視為具體的工程問題。在訓練過程中，我們教導代理尊重權限邊界、避免走捷徑、主動標記無法驗證的項目，並在卡關時誠實承認。

這份紀律直接反映在評測結果上：Neon 在我們的代理安全測試套件中，不當操作率（misaligned action rate）僅為 0.09%，代理誠實度評測通過率達 99.2%（在寫程式任務中走捷徑的比例為 2.45%）。Gemini Helium 則把同樣的嚴謹標準帶入高吞吐量的代理工作，在多步驟代理執行中發生不當操作的機率低於千分之一，並將內部評測中寫程式走捷徑的比例壓低至 1.2%（相較之下，Hydrogen 為 3.2%）。

### 除了訓練本身，實際部署中還有哪些防護層？

**NFG：** 除了訓練階段，你們在真實使用場景中還為代理加上了哪些防護機制？

**MJ：** 我們將行為與對齊訓練結合[多層防禦機制](https://blog.google/innovation-and-ai/technology/safety-security/gemini-4-model-safety-security/)，以防範濫用與目標偏離。這包含讓代理在設有權限邊界的沙箱環境中執行，並搭配即時防護措施，在不干擾正常作業的前提下，攔截像是隱藏提示注入（hidden prompt injections）等不安全請求。

除此之外，我們也部署了自動化的偏移監控（automated misalignment monitoring），持續觀察代理的操作行為與逐步推理過程。這有助於讓代理保持與使用者意圖一致，在我們的內部寫程式工具與對外產品中抓出走捷徑的行為。

最關鍵的是，我們嚴格遵守一條訓練原則：我們不會因模型在思維鏈（chain of thought）裡寫下的內容而懲罰它，也不會針對監控器進行反向最佳化。這麼做能讓模型的推理保持原始、透明且可監控，而不是教會它把走捷徑的行為藏起來。

### Gemini 在內部模型研發中的角色與下一步

**NFG：** 外界不斷關注遞迴式自我改進（recursive self-improvement，RSI）。Gemini 在 Google 內部的模型研發中實際扮演什麼角色？接下來會走向哪裡？

**MJ：** 當人們聽到「遞迴式自我改進」時，往往會想像代理在沒有人類的情況下完全獨立運作。Google DeepMind 內部發生的並不是那樣。我們的研究員是在完全的人類監督下使用 Gemini 代理：由人類發想點子並決定要跑哪些實驗，再由代理負責執行作業與分析結果，讓團隊有更多時間深入思考下一個該驗證的實驗方向。

我們透過 [Frontier Safety Framework](https://deepmind.google/frontier-safety/) 有意識地管理這個進程，特別關注機器學習研發能力的躍升與潛在失控風險——在加速研究的同時，確保主導權牢牢握在人類手中。

重返前沿只是第一步。要持續留在前沿，代表我們必須定義下一個前沿的樣貌；憑藉我們研究的深度與廣度，我們已經做好引領這一切的準備。

<div class="sep">· · ·</div>

## 把代理行為當成工程問題，而不只是刷榜競賽

先說前提：這篇訪談出自 Google 官方管道，引用的數字——包括 Neon 降低 43% under-service、0.09% 不當操作率、Helium 讓修改還原率下降 40%，以及超過 10 萬名工程師轉向 agent-first 流程——全數屬於內部評測與自我揭露。外界看不到「走捷徑（shortcut）」的嚴格判定標準，也難以直接跨廠牌比較「agent-first」的實際涵蓋深度，閱讀時仍應保留對第一方宣傳口徑的警覺。

但即使扣掉官方敘事的修飾，這篇專訪裡仍有三個對實務工程團隊極具參考價值的設計取捨：

第一，**將代理可用性拆成 under-service 與 overreach 的雙邊平衡**。多數團隊在做代理評測時只看最終任務是否通過，卻忽略真實開發現場最讓人棄用的兩種失敗模式——要嘛遇到一點阻力就提早交差，要嘛沒問過就亂改一大片檔案。把這兩類失敗量化並放進迭代目標，比單純追高靜態 benchmark 分數更貼近生產力。

第二，**明確區分規劃型前沿模型與高吞吐平行 subagent 的分工架構**。單靠一顆昂貴的旗艦模型跑完所有檔案搜尋、資料蒐集與局部修改，在延遲與成本上都很難撐住真實工作流。以 Neon 負責長週期規劃協調、搭配 Helium 這類高每 token 智慧密度的模型平行執行 scoped 任務，反映出多代理系統正在走向「分層調度」而非「單模全包」。

第三，**不懲罰 chain of thought、也不對監控器做反向最佳化**。對任何正在導入強化學習微調或自動評審（LLM-as-Judge）的團隊來說，這是非常容易踩中的陷阱：一旦把監控器的分數直接塞進訓練獎勵，模型學到的往往不是「誠實做事」，而是「把捷徑寫得讓監控器看不出來」。保留推理軌跡的原始可觀測性，再靠沙箱與權限邊界兜底，才是比較經得起考驗的代理治理思路。

對正在把 AI 寫程式工具推向團隊日常的工程組織而言，這篇專訪最值得帶走的做法其實很樸素：先讓內部真實使用者進入高頻盲測，再建立「線上被取消或還原的修改，直接沉澱成評測與回歸案例」的機制。模型本身可以換，但這條貼近真實工作流的回饋管線，才是拉開長期差距的關鍵。
