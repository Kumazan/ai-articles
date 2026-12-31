---
title: "2026 年 LLM 現況年度總結：架構演進、開源差距、決策模型復興，以及 2027 年五大預測"
description: "Sebastian Raschka 盤點 2026 年 98 次開源 LLM 發布與 110 款架構，拆解開源差距、迴圈式 Transformer、決策模型復興與 2027 預測。"
date: 2026-12-31
author: Sebastian Raschka（Ahead of AI）
layout: post
permalink: /2026-12-31/state-of-llms-2026.html
image: /2026-12-31/og-state-of-llms-2026.png
---

<div class="hero-badge">AI News · 2026-12-31</div>

![](/ai-articles/2026-12-31/og-state-of-llms-2026.png)

**原文連結：** [The State of LLMs 2026: What Changed, What Worked, and What’s Next（Sebastian Raschka / Ahead of AI）](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026)

## 摘要

- **開源模型百花齊放、與閉源公開版差距維持約 3–6 個月**：2026 年共收錄 98 次重大開源權重 LLM 發布（拆開不同尺寸計為 110 款架構），12 月最密集；Kimi K3.1 Pro 僅落後 Claude Fable 5.1 約 64 天（截至 12 月 23 日拉開至 113 天），筆電端 400 億參數級模型則平均落後前沿約 11 個月。
- **架構全面轉向「壓榨 KV cache 與算力效率」**：GQA 仍佔 65.5%（72/110），但迴圈式混合注意力（recurrent hybrids）下半年翻倍至 40.0%，且高於 72 KiB/token 的 46 款模型中沒有任何一款是混合架構；MoE 佔 74.5%（82/110），其中 Latent MoE 佔 15.9%，1M tokens 上下文則成為下半年逾半數模型的新標準。
- **迴圈式 Transformer 與 n-gram 詞嵌入崛起**：下半年出現 5 款 looped transformer，重複中間層比重複末層在 28 項評測中有 27 項更準，也能壓縮思考 token；n-gram 詞嵌入（含 Engram）全年共 8 款（7 款在下半年），Qwen4 35B-A3B 甚至另加 20B 參數存查表，可用 SSD 卸載換回 10.9 GiB 記憶體且僅損失 3.5% 解碼速度。
- **預訓練遠未撞牆，但後訓練與 harness 同樣關鍵**：開源預訓練資料量中位數從 2025 年的 14.8 兆升至 18.8 兆 tokens，OpenAI 內部程式碼庫的 pretraining loss 一年內從 0.89 降至 0.76，幅度勝過前三年總和；同一底模下 GLM-5.3 靠後訓練與 RL 在 DeepSWE 贏過 GLM-5.2 Max 達 25.2 個百分點，而同一模型跨 15 套 harness 的表現落差最高達 18.4 分。
- **文字分類器以「決策模型（decision models）」強勢回歸**：從 TypeSafe AI 的 Jev、開源的 GLiDE 到 Google、OpenAI、Microsoft 與 NVIDIA 全面跟進，以低延遲與校準機率處理日常分類任務；作者每週篩選記帳收據跑 561 次呼叫，成本甚至不到 3 美分。
- **年度關鍵字「harness」與 2027 年五大趨勢**：作者預測 2027 下半年將有 30–50% 的開源模型採用迴圈式 Transformer（若維持 63 次發布則為 19–31 款）、開源差距續留 3–6 個月，並預言具品味的「評測評論者」崛起、通用 computer-use 代理直接操控機器人，以及「AI 內容疲乏」帶來的人類原創回歸。

<div class="sep">· · ·</div>

### 2026 年 AI 重點的技術回顧與我的 2027 年預測

前幾年我就一直這麼說，但今年在 LLM 進展上確實又是極為特別的一年。依照往年的年底慣例，我會在這篇文章分析今年的主要發展，並討論接下來值得期待的動向。

2026 年發生的事多到大概能寫成一本書。因此，作為去年 [《The State of LLMs 2025》](https://magazine.sebastianraschka.com/p/state-of-llms-2025) 的年度續篇，我決定把重點放在以下五個主題：

1. 2026 年的開源權重 LLM
2. LLM 架構有哪些變化？
3. 訓練下一個 LLM
4. 文字分類器以「決策模型（decision models）」之姿回歸
5. 回顧 2026 年並展望 2027 年

就先從今年的開源權重模型發布量開始吧。

---

### 1. 2026 年的開源權重 LLM

今年我共統計到 **98 次**重大開源權重 LLM 發布。從原圖 1（[查看原圖](https://substackcdn.com/image/fetch/$s_!mz8G!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F170797a4-2ef1-461b-b3de-03066d92578b_3072x2484.png)）可以看出，12 月是最忙碌的月份。這項統計以我的 [LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/) 為依據——該圖庫是我今年 3 月啟動的專案，專門蒐集並比較各種值得分析的架構資訊。

圖庫主要收錄「值得關注」的架構發布，當然並非涵蓋所有小型或知名度較低模型的完整清單。至於什麼算「一次發布」？舉例來說，我把 Qwen3.5 和 Qwen3.6 分開計算；若圖庫列出同一版本的多種尺寸，則合併算一次並採最早發布日期，例如 [Qwen3.6-27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-6-27b/) 與 [Qwen3.6-35B-A3B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-6-35b-a3b/) 合算為 1 次。同時發布的同版變體也併計，例如 Mistral 在 12 月 17 日推出的 [Mistral 5 Flash](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-5-flash-preview-422b-a24b/)（422B-A24B）與 [Mistral 5 Nano](https://sebastianraschka.com/llm-architecture-gallery/models/mistral-5-nano-preview-95b-a7b/)（95B-A7B）合計為 1 次。

不過，針對 DeepSeek-V4.1-Flash，即使 [10 月 17 日](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1017/) 與 [12 月 14 日](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/) 兩個版本的[架構沒有變動](https://sebastianraschka.com/blog/2026/kimi-k3-1-pro-vs-deepseek-v4-1-flash.html)，我仍將它們分開計算。這是因為我也想把「訓練方式改變」帶來的進步納入考量——畢竟單靠後訓練（post-training），就足以讓一個 LLM 進步非常多。

這和 2025 年相比如何？因為我是 2026 年才開始認真維護這個圖庫，所以不太好直接比較。雖然裡面也有幾張我去年寫文章時畫的 2025 年架構圖，但當時並沒有像今年這樣勤於追蹤所有重大發布。不過我的整體印象是，今年的開源權重模型發布數量確實遠勝去年，而且生態系還迎來不少有趣的新面孔，包括 Thinking Machines Lab 的 Inkling、Poolside 的 Laguna XS.2，以及 Amazon 的 Ergo。等到明年，我就能給出更有意義的 2026 與 2027 年度對照。

*圖 1 與圖 2 概覽了截至 2026 年 12 月 27 日收錄於 LLM Architecture Gallery 的發布與架構圖（[查看圖 2 原圖](https://substackcdn.com/image/fetch/$s_!eYfr!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9e50e7be-e565-406e-8506-3ae4a5044ff8_3840x2160.png)）。*

#### 1.1 開源權重 LLM 的三大陣營

最強的開源權重 LLM 到底落後 GPT／Claude／Gemini 多遠？下一節會直接回答。但在那之前，我想先區分開源權重 LLM 的三個主要陣營（使用場景），因為「最強」的模型未必永遠是每個任務的首選（[查看圖 3 原圖](https://substackcdn.com/image/fetch/$s_!wJPr!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F22fadb1b-d2cb-46fc-8d83-1be47dfa9d03_2400x2263.png)：作者以 4-bit 在 DGX Spark 跑 Muse Glimmer 1.5，其餘數據取自 Artificial Analysis）。

1. **跑在本機硬體上的 LLM。** 我喜歡[在本機執行寫碼代理](https://magazine.sebastianraschka.com/p/using-local-coding-agents)，原因之一是不依賴網路連線與供應商，也不必把程式碼傳到別人的伺服器。另一個對自動化工作流特別重要的好處，是由我們自己決定何時升級底層 LLM。如果花了好幾週測試並最佳化一套流程，供應商卻突然退役或替換模型，那會非常掃興。當然新模型通常更強，但我希望能先測過再切換；要是舊模型剛好最適合我的任務，我也能無限期繼續用下去。不過，假如某個模型剛好勉強塞進工作站或筆電的 GPU 記憶體，它實際上有多好用？能餵進多少程式碼？輸入越長，KV cache 佔用的記憶體就越多，這點我會在第 2.1 節回來談。
2. **透過 API 呼叫的低成本 LLM。** 本機跑很棒，但受限於硬體，很難同時多工跑多個模型——例如讓 3 個寫碼代理平行審查 3 份 pull request，或組個小型群體一起攻克同一個 bug。這時就適合切到託管模型、可透過 API 查詢的雲端推論供應商，挑選能力接近頂尖閉源模型、成本卻只要幾分之一的開源權重 LLM。既然都走 API 了，為什麼還要在意開源或閉源？因為一旦某供應商停掉我愛用的模型，我仍可自己跑那個版本、換另一家供應商，或自行租伺服器託管（詳見第 5.1 節）。
3. **能與頂尖閉源模型正面硬拚難題的 LLM。** 理想上每個任務都用最強模型最好，但實務上又慢又貴。不過面對某些情境（例如掃描程式碼庫漏洞、執行資安稽核、推進科學發現），多付點錢是可以接受的。會定期為這第三陣營買單的人應該少很多，許多人也已經在用 GPT／Claude／Gemini；但留著這個選項仍然很重要，因為閉源模型在特定領域可能設下不少限制。

#### 1.2 開源差距（The open-weight gap）

今年稍早我寫過一篇短文 [《How Far Behind Are Open-Weight Models?》](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)，最近也把裡面的圖表做成了圖庫裡的[互動追蹤工具](https://sebastianraschka.com/llm-architecture-gallery/open-weight-gap/)（[查看圖 4 原圖](https://substackcdn.com/image/fetch/$s_!oRUk!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fde4b1840-b46f-4ea8-84d1-63e819c530a7_2224x1296.png)）。

圖中 [Kimi K3.1 Pro](https://sebastianraschka.com/llm-architecture-gallery/models/kimi-k3-1-pro/) 旁邊的「64 天」是怎麼算出來的？Kimi 在 [Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index) 拿下 **336.8 分**，是我追蹤的開源模型最高分。接著我回頭翻查閉源模型發布紀錄，看我們最早何時能用到分數不低於此的模型——答案是 9 月 1 日的 Claude Fable 5.1。而截至我撰寫這段的 **12 月 23 日**，Kimi 權重釋出後又過了 **49 天**，它依然是追蹤榜上的最高分開源模型，因此差距擴大成 **64 + 49 = 113 天**，將近 4 個月。

#### 1.3 更便宜的模型表現如何？

再來看看略弱一點、但效率高出許多的 [DeepSeek V4.1 Flash 1214](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/) 更新版。它的 Progress Index v1 分數為 **332.9**，只比 Kimi 低約 4 分，但對應到的閉源基準得一路往前推到 **7 月 24 日**的 Claude Opus 5——比 DeepSeek 在 **12 月 14 日**開源早了 **143 天**；若統一以 **12 月 23 日**為基準點，DeepSeek 的落後天數是 **152 天**，Kimi 則是 **113 天**。

然而，若想平行跑多個寫碼代理，我也會參考 [Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents/comparisons/deepseek-harness-vs-kimi-code-cli)。在這項指標上，DeepSeek 與 Kimi 搭配各自的寫碼代理，四捨五入後都拿 **49 分**，但平均每項任務成本分別是 **$0.43** 與 **$2.94**。換句話說，花在 Kimi 一項任務的錢，大約能讓 DeepSeek 跑 **6 項任務**（[查看圖 5 原圖](https://substackcdn.com/image/fetch/$s_!wPlM!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F851113b5-928e-4cdb-876e-2b8d17b720c8_2260x1295.png)）。

#### 1.4 筆電上跑得動的模型呢？

平均要等多久，我們才能在[筆電或工作站](https://www.youtube.com/watch?v=NQuYA7F9MMo&t=4221s)上跑出媲美今日 Claude Opus 等級的 LLM？[Epoch AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap) 給出的答案是「約 **11 個月**」（[查看圖 6 原圖](https://substackcdn.com/image/fetch/$s_!jFSb!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff4f5e27d-523c-4534-bba1-a63932eed85e_2400x2049.png)）。

以具體例子來看：GPT-5 在 **2025 年 8 月 7 日**推出，Epoch Capabilities Index（ECI）得分 **150.0**；而 [Qwen3.8 27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-27b/) 在一年又一週後的 **2026 年 8 月 14 日**發布，ECI 得分 **150.7**。巧合的是，圖上較高那條虛線的兩款模型也剛好相隔 **372 天**（約 **12.2 個月**），而報告中的 11 個月是平均值。值得注意的是，Qwen3.8 27B 與 Muse Glimmer 1.5 這兩款開源模型，都能跑在配備 **48 GB 記憶體**的 MacBook Pro 上。

下表依比較對象順序整理開源權重模型與對標閉源模型在指標分數、時間落差與任務成本上的數據：

| 開源模型 | 對標閉源模型 | 基準指標／分數 | 釋出時落差 | 截至 12/23 落差 | 備註 |
|---|---|---|---|---|---|
| Kimi K3.1 Pro | Claude Fable 5.1（9/1） | Progress Index v1：336.8 | 64 天 | 113 天 | Coding Agent Index 49 分，$2.94／任務 |
| DeepSeek V4.1 Flash 1214 | Claude Opus 5（7/24） | Progress Index v1：332.9 | 143 天 | 152 天 | Coding Agent Index 49 分，$0.43／任務 |
| Qwen3.8 27B（48 GB 筆電級） | GPT-5（2025/8/7） | ECI：150.7 vs 150.0 | 約 1 年又 1 週 | — | 筆電級整體平均約落後 11 個月 |

#### 1.5 開源差距小結

綜合以上圖表，我認為最強的開源權重 LLM（如 Kimi K3.1 Pro）平均落後公開可得的閉源模型約 **3–6 個月**（以 Progress Index v1 精算約為 4 個月）。

我的直覺是，OpenAI 與 Anthropic「內部自用模型」和「對外開放模型」的落差，比多數釋出開源權重的實驗室更大；若真是如此，實驗室之間的真實差距可能比發布日期顯示的更大，我猜大概落在 **6–9 個月**。至於 2027 年，既然閉源與開源似乎以相近速度進步，我預測 Progress Index 上的公開差距仍會維持在 **3–6 個月**左右。雖然發布時機難免造成波動，但我目前沒看到足以讓差距在 2027 年大幅拉開或收斂的強力理由。

---

### 2. LLM 架構有哪些變化？

來到我最愛的主題之一：LLM 架構。當然，所有主流架構依然源自最初的 GPT 架構，也就是源自《[Attention Is All You Need](https://arxiv.org/abs/1706.03762)》的 Transformer——所以我仍建議初學者從 GPT／GPT-2 入手。

那麼今年有什麼新意？多數演進都集中在「如何從既有架構榨出更高效率」。有點反直覺的是，架構越簡單，反而往往越低效；圖 7 就比較了 GPT-2 XL 與 GLM-5.4 在 bfloat16 精度下，每多一個 token 的 KV cache 增長量（[查看圖 7 原圖](https://substackcdn.com/image/fetch/$s_!V4Zs!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F037c09ee-f703-44f4-8833-4d6aae10bbb0_2400x3000.png)）。

今年注意力（attention）模組明顯往三個方向分流：

1. 較經典的 **grouped-query attention（GQA，分組查詢注意力）**
2. **multi-head latent attention（MLA，多頭潛在注意力）**
3. **混合注意力（hybrid attention，在標準與線性／迴圈注意力間交替）**

此外，注意力機制也加入了稀疏注意力（sparse attention）等改良；專家混合模組（MoE）迎來 **Latent MoE**；詞嵌入層加入了 **n-gram 查表**；既有權重堆疊則透過 **looped transformers（迴圈式 Transformer）** 榨出更多效能（[查看圖 8 架構樹原圖](https://substackcdn.com/image/fetch/$s_!s2Ky!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5cbb3a65-eb3e-44e2-a95e-70270e2d0130_2400x3000.png)，Gemma 4 E4B 同時使用跨層 KV 共享與逐層詞嵌入，因此出現在兩條分支上）。

#### 2.1 分組查詢注意力（GQA）

圖 8 中的「GQA → Full attention」，代表模型能存取上下文視窗裡的**所有** token；如果加上滑動視窗（sliding-window attention, SWA）或稀疏注意力，則只能存取其中一個子集。要不要用 SWA 或稀疏注意力，與你選用 MHA、GQA 或 MLA 彼此獨立。

GQA 與標準 multi-head attention（MHA）的差別，在於它讓多個 query head 共享較少組的 keys 與 values，藉此縮減推論時最大的瓶頸之一：KV cache（細節可參考我寫的 [《Understanding and Coding the KV Cache in LLMs from Scratch》](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms)）。在兩對一共享的例子裡（[查看圖 9 原圖](https://substackcdn.com/image/fetch/$s_!ZTEm!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fae9e6354-cdd0-4699-89e6-633771246256_2400x3000.png)），KV cache 直接減半；實務上省得更多——例如 **Muse Glimmer 1.5** 每層有 32 個 query heads，卻只有 2 個 KV heads，等於每 16 個 query heads 共享同一組 K/V，把 KV cache 壓到原本的 **1/16**，這還沒把 SWA 算進去。

簡單說，**GQA 減少「每個 token 要快取多少」，SWA 則減少「總共要快取幾個 token」**。今年我檢視的 **110 款**獨立架構條目中（這裡為了方便，把同一次發布的 dense 與 MoE 尺寸分開算，因此是 110 款而非圖 1 合併後的 98 次發布），有 **72 款（65.5%）** 採用 GQA，其中 **34 款**同時搭配 SWA。

這兩個想法其實都很老牌：[Longformer](https://arxiv.org/abs/2004.05150) 在 2020 年就用了 SWA；[GQA 論文](https://arxiv.org/abs/2305.13245)於 2023 年 5 月問世，短短 4 個月後 [Mistral 7B](https://mistral.ai/news/announcing-mistral-7b) 就同時採用兩者。圖 10 則改繪自我近期文章 [《How US and Chinese LLMs Build on Each Other》](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)，追蹤這兩項技術何時匯聚到 MiMo-V2-Flash（[查看圖 10 原圖](https://substackcdn.com/image/fetch/$s_!58iC!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa21a61f4-9f7c-4cb4-aa5e-4ce24da0daa4_2400x3000.png)）。

我猜 2027 年 GQA 的佔比雖會緩慢下滑，但仍會出現在過半數的 LLM 中，畢竟它經得起時間考驗。我更感興趣的是「到底有幾層需要獨立的 KV cache」：例如在 [Gemma 4 E4B](https://sebastianraschka.com/llm-architecture-gallery/models/gemma-4-e4b/) 中，前 **24 層**就能為全部 **42 層**[供應 keys 與 values](https://sebastianraschka.com/llm-architecture-gallery/kv-sharing/)（[查看圖 11 原圖](https://substackcdn.com/image/fetch/$s_!Jb-o!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac7de553-8023-4f5b-b4b8-301f7522717d_2400x2070.png)）。

#### 2.2 多頭潛在注意力（MLA）

作為 GQA 的替代方案，DeepSeek 在 2024 年 5 月的 [DeepSeek-V2 論文](https://arxiv.org/abs/2405.04434)提出了 MLA。GQA 是讓多個 query head 共享相同的 K/V；MLA 則是讓每個 head 擁有各自的 K/V，但全都從「每個 token、每一層的一個壓縮向量」還原計算出來（[查看圖 12 原圖](https://substackcdn.com/image/fetch/$s_!C1X_!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb53a04a8-ebb2-4423-8ee9-ec632a49fe71_2400x3000.png)）。MLA 當然也能搭配 SWA 等設計（理論上甚至能跟 GQA 結合，只是目前還沒人實作）。

MLA 的誘人之處在於：大幅壓縮 KV cache，卻不犧牲模型表現。DeepSeek-V2 論文發現，GQA 在四項基準測試上都輸給標準 MHA，但 MLA 不僅四項全勝 MHA，在大型 MoE 規模下使用的 KV cache 更只有 MHA 的 **4%**（原理詳見我 [DeepSeek 技術文第 3.1 節](https://magazine.sebastianraschka.com/p/technical-deepseek)）。

今年採用 MLA 的比例穩定微幅上升，我預期 2027 年會持續緩增，且會有更多模型結合 **MLA 與稀疏注意力**。目前在 34 款 MLA 模型中，只有 **14 款**同時使用稀疏注意力，且多集中於下半年（[查看圖 13 原圖](https://substackcdn.com/image/fetch/$s_!y8xg!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F24b812f3-54bf-485b-814a-e66206718a09_2400x1700.png)）。

以 DeepSeek Sparse Attention（DSA）為例：它和 SWA 一樣都限制當前 token 能注意到的 token 數量，差別在於「怎麼挑」。SWA 直接取最近的幾個 token；DSA 則用一個小型 *lightning indexer* 模組給上下文裡的所有 token 打分數，再用 top-*k* 挑選器留下高分者，形成稀疏注意力圖樣（[查看圖 14 原圖](https://substackcdn.com/image/fetch/$s_!jipQ!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1ae0bb63-1bc8-42f7-b61d-5f22e849e7af_2400x1060.png)）。

#### 2.3 迴圈式混合注意力（Recurrent hybrids）

今年最大的趨勢之一，就是迴圈式混合注意力機制的崛起，代表變體如 **Gated DeltaNet**（[查看圖 15 原圖](https://substackcdn.com/image/fetch/$s_!xowX!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc5ffdd8a-b9d1-4647-baa8-cf3e672743b0_2400x3000.png)）。

在一般的 gated attention 中，閘門只控制輸出要放行多少，先前 token 的 K/V cache 仍會隨長度持續膨脹；但在 Gated DeltaNet 中，模型是隨著讀入 token 不斷更新一個「固定大小的記憶體矩陣」，運作概念近似於 RNN 的隱藏狀態（詳見 [《Beyond Standard LLMs》第 2.5、2.6 節](https://magazine.sebastianraschka.com/p/beyond-standard-llms)）。

今年下半年，迴圈式混合架構的比例**成長超過一倍，達到 40.0%**。在三條注意力分支裡，這是我最看好會在 2027 年繼續大幅成長的方向。

#### 2.4 Latent MoE（潛在專家混合）

在標準 GPT-2 區塊中，所有 token 都經過同一座前饋網路；在 MoE 層裡，路由器（router）會為每個 token 挑選一部分專家網路（例如 Mistral Small 4 會在 128 位專家中選 4 位，另加 1 位常駐專家；[查看圖 16 原圖](https://substackcdn.com/image/fetch/$s_!_fbY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe6d4aade-3e5d-46df-95f8-1dce958dabca_2400x3000.png)）。今年我統計到 **82 款 MoE 模型（74.5%）**，這早已是意料中的大勢。

上下半年整體 MoE 佔比幾乎沒變，真正起變化的是採用 **Latent MoE** 的比例（[查看圖 17 原圖](https://substackcdn.com/image/fetch/$s_!lcsh!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2d4f4bcb-5733-46cf-ae81-21c7ea8f5489_2400x3000.png)）。NVIDIA 於 2025 年 12 月發表 [Latent MoE 論文](https://arxiv.org/abs/2512.20856)，目標是在大致相同的推論成本下，讓每個 token 能啟用更多專家，直到 2026 年才在 [Nemotron 3 Super](https://sebastianraschka.com/llm-architecture-gallery/models/nemotron-3-super-120b-a12b/) 實際落地。它的思路就像是「MoE 版的 MLA」：先將 4,096 維輸入向量壓縮成 **1,024 維**，再分派給選中的 **22 位專家**。每位專家的運算負擔變小，而且跨 GPU 傳輸時，在相同精度下只需要送出 **1/4 的位元組量**。

展望 2027 年，整體 MoE 佔比應該仍會落在 75% 上下，但如果 [Latent MoE](https://sebastianraschka.com/llm-architecture-gallery/latent-moe/) 還停留在目前的 **15.9%**，我會非常驚訝——這幾乎是毫不猶豫該採納的設計。

#### 2.5 迴圈式 Transformer（Looped transformers）

迴圈式 Transformer 大概是今年 LLM 架構界最火熱的話題（我曾在 [《GPT-6 Astra, Looped Transformers, and Hidden Reasoning》](https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and) 深入探討）。簡單來說，就是把一組 Transformer 區塊的輸出再餵回同一組區塊重跑，藉此「不增加參數就讓模型變深」。

以 [Nanbeige 4.2 3B](https://sebastianraschka.com/llm-architecture-gallery/models/nanbeige-4-2-3b/) 為例：把第 22 個區塊的輸出餵回第 1 個區塊重跑一次，我們就只需要儲存 **22 組權重**，卻能獲得等效 **44 層**的深度（[查看圖 18 原圖](https://substackcdn.com/image/fetch/$s_!ss63!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0ce129a4-1022-46dc-9f09-e3c437d77c33_2400x3000.png)）。2026 年圖庫收錄的 **5 款** looped transformer 全數在下半年發布，另可對照 2025 年的 [Ouro](https://arxiv.org/abs/2510.25741)（[查看圖 19 原圖](https://substackcdn.com/image/fetch/$s_!4wLi!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb8e971db-529c-44cc-9626-85f052ab9cab_2300x1136.png)）。

重複「哪幾層」有差嗎？[Thinking Machines Lab 的實驗](https://thinkingmachines.ai/news/inkling-2-mini/)顯示，在相同訓練算力下，將 Inkling 2 Mini 的**中間 12 層**拿來重複，在 **28 項評測中有 27 項**準確率勝過重複最後 12 層。直覺很好理解：最前面幾層負責把 token embedding 轉譯成內部表徵，最後幾層負責把內部表徵翻譯回下一個 token 預測，而抽象推理主要發生在中間層。

當最初傳出 OpenAI 的 GPT Astra 採用 looped transformer 時，不少人擔心模型會開始「隱藏思維鏈（chain of thought）」。某種程度上確實可能——每個 token 的內部計算量變大了，模型自然能用更少「外部輸出 tokens」想通問題，讓思維鏈變得更短、更精簡。為了親自驗證，我在 DGX Spark 上拿 Thinking Machines Lab 的 [variable-loop 研究檢查點](https://huggingface.co/thinkingmachines/TML-d24-varloop-research) 做了一個小實驗。單題測試中 3 次循環用掉最少思考 tokens（2 次反而出現反常離群值；[查看圖 20 原圖](https://substackcdn.com/image/fetch/$s_!_k_C!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd05c4a02-f6dd-41a4-a46c-346898450b79_2400x3000.png)）。於是我擴大到 **MATH-500 全部 500 題**，每題上限 3,072 tokens（含最終答案）：結果整體趨勢成立，循環次數越多，平均思考 tokens 越少，準確率也越高（[查看圖 21 原圖](https://substackcdn.com/image/fetch/$s_!bhvu!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3f552353-f394-49d9-9584-cc78d0f713d7_2380x1030.png)）。

我預測 2027 年下半年將有 **30–50%** 的開源權重模型採用 looping。

#### 2.6 N-gram token 詞嵌入

另一項有趣的轉變，是研究者開始回頭關注自 GPT-2 以來幾乎沒變過的輸入詞嵌入層：與其只查單一 token 的向量，何不順便查「兩個」與「三個」連續 token 的組合向量？例如在「New York City」讀到「City」時，Qwen4 會在第二層同時查出「York City」與「New York City」的向量（[查看圖 22 原圖](https://substackcdn.com/image/fetch/$s_!ABXQ!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe58723b7-ac7c-4839-b542-6db2d9ed8133_2400x1925.png)）。

雖然 bigram／trigram 查表可追溯至 [LookupLM](https://arxiv.org/abs/2104.04552)（2021）與 [N-Grammer](https://arxiv.org/abs/2207.06366)（2022），但真正讓它翻紅的是 DeepSeek 今年 1 月的 [Engram 論文](https://arxiv.org/abs/2601.07372)。之後 LongCat、DeepSeek V4.1 Flash、Tencent Hy4-flash 與 Qwen4 等模型相繼採用；今年我追蹤到 **8 款**包含 n-gram 詞嵌入（含 Engram 表）的模型，其中 **7 款**都在下半年推出（[查看圖 23 原圖](https://substackcdn.com/image/fetch/$s_!TvlH!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38dba297-8680-4e40-b6e0-2e3b74a3bd98_2400x3000.png)）。

代價在於 n-gram 表格非常龐大。例如 **Qwen4 35B-A3B** 名義上是 35B 參數，但額外還有 **20B 參數**專供 n-gram 查表——全放進記憶體就等於 55B 模型。實務小技巧：在 `llama.cpp` 開啟 `--lazy-mode on` 把表格卸載到 SSD，能省下 **10.9 GiB** 峰值 RAM，而在[我的實測](https://sebastianraschka.com/blog/2026/good-morning-qwen4.html)中解碼吞吐量僅下滑 **3.5%**。隨著卸載到 CPU 記憶體或 SSD 越來越成熟，2027 年應該會看到更多相關設計，但我預估佔比不太會超過 **20%**。

#### 2.7 長上下文：1M tokens 成為新標準

前述所有 KV cache 優化技巧（SWA、MLA、稀疏注意力、迴圈式混合架構），除了讓本機與雲端推論更省錢，也讓百萬級（1M）上下文視窗變得切實可行（[查看圖 24 原圖](https://substackcdn.com/image/fetch/$s_!Dthv!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F56a77f25-3730-47e4-bac6-fcc9dde2b23c_2400x1560.png)，排除未明列上限的 2025 年 xLSTM 7B）。**2026 年下半年發布的模型中，超過半數已支援 1M 以上 tokens 上下文**，預設門檻明確從 **128K** 跨向 **1M**。

2025 年多數人還是在網頁聊天框複製貼上；到了 2026 年，工程與技術工作者普遍改用 **agent harness**（工具與上下文管理外殼），單一工作階段動輒吃掉 **100K–200K tokens**。支援 1M 視窗，harness 就不必一直頻繁壓縮或砍掉早期紀錄。當然，設定檔寫著 1M 不代表模型在整整 1M 長度都檢索得一樣精準，但預設門檻跳級依然是今年最明確的里程碑。想感受不同架構的記憶體差異，可以玩玩我今年剛更新的 [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/)：在 **128K tokens** 下，Qwen4 35B-A3B 的權重記憶體將近是 Qwen3 30B-A3B 的兩倍，但 KV cache 卻只有約五分之一（**2.77 GB vs. 12.88 GB**；Qwen3 原生 32K，需靠 YaRN 外推至 128K；[查看圖 25 原圖](https://substackcdn.com/image/fetch/$s_!qmle!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4d2ded74-8f03-4a58-9c6d-3fe130971a7e_2355x760.png)）。

#### 2.8 架構總結

下表依技術類別整理 2026 年 LLM Architecture Gallery 110 款架構中的採納數據與 2027 年趨勢預判（同一模型可跨越多個分支，比例彼此重疊）：

| 架構技術 | 2026 年統計數據 | 關鍵觀察與代表案例 |
|---|---|---|
| GQA（分組查詢注意力） | 72／110 款（65.5%） | 仍為小型與部分新興前沿模型預設；其中 34 款併搭 SWA |
| MLA（多頭潛在注意力） | 34 款中 14 款併搭稀疏注意力 | 日益成為大型前沿模型首選，可省下高達 96% KV cache（僅餘 4%） |
| Recurrent hybrids（迴圈混合） | 下半年翻倍至 40.0% | 高於 72 KiB/token 的 46 款模型無一採用；大型模型約佔 25% |
| MoE（專家混合） | 82／110 款（74.5%） | 上下半年整體穩定；其中 Latent MoE 佔 15.9%（代表：Nemotron 3 Super） |
| Looped transformers | 5 款（全在下半年） | 預測 2027 下半年達 30–50%（約 19–31 款）；重複中間層成效最佳 |
| N-gram 詞嵌入（含 Engram） | 8 款（7 款在下半年） | Qwen4 35B-A3B 查表多佔 20B；預估 2027 年不超過 20% |
| 1M+ 上下文視窗 | 下半年逾半數模型 | 從 2025 年的 128K 預設檔位正式跨入 1M |

*對應原文圖 26（架構樹佔比，[原圖](https://substackcdn.com/image/fetch/$s_!7ySt!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb1ac7796-e744-4f7a-8619-3dcb1d1a16e0_2400x3000.png)）、圖 27（依參數量分組，[原圖](https://substackcdn.com/image/fetch/$s_!im0y!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8911b088-5262-449c-a433-224b48b6d57f_2370x1990.png)）與圖 28（依 bfloat16 KV cache/token 分組，排除未知的 Step-5 Preview，[原圖](https://substackcdn.com/image/fetch/$s_!ucVf!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3651451c-75f5-4b3c-9f44-b230ae570aff_2370x1990.png)）。*

為什麼我們會在意一個多數人本機跑不動的 500B 模型有多省 KV cache？想像你在同一台託管模型上平行跑 **100 個寫碼代理**——權重只需存一份，卻要維護 **100 份 KV cache**。若上下文是 **128K tokens**，每 token 只要省 **8 KiB**，單一代理就省 **1 GiB** 顯示卡記憶體，100 個就是 **100 GiB**，對推論供應商來說非常可觀。

總結來說，如果你幾年前就懂 GPT-2，現在的底子依然很夠用。今年的改變幾乎都在更妥善地利用記憶體與算力；預期 2027 年效率依舊是主旋律，且會有更多迴圈式混合架構——小模型配 GQA，大模型配 MLA。

---

### 3. 訓練下一個 LLM

訓練細節通常比架構更難取得，但好消息是圖庫裡仍有 **36 篇**今年的論文與技術報告揭露了部分訓練資訊。前面兩節技術密度已經很高，這一節我想退一步，談談訓練領域較宏觀的發展與未解問題。

#### 3.1 預訓練到底用了多少資料？

從這 36 份公開資料來看（[查看圖 29 原圖](https://substackcdn.com/image/fetch/$s_!58jO!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F999a0a57-87ec-4ccc-bde2-8d12823b3242_2380x1750.png)），開源 LLM 的預訓練 token 數中位數從 2025 年的 **14.8 兆**升至 2026 年的 **18.8 兆 tokens**（同樣需留意 2025 年收錄較不完整，且僅部分實驗室會公開資料量）。

閉源模型則更誇張。閉源實驗室很少揭露訓練規模，所以我看到 [Elon Musk](https://x.com/elonmusk/status/2136508265571721228) 在 12 月 25 日直接貼出 Grok 數字時相當驚訝：他估算把 **3.6 兆參數**的 looped transformer 在 **130 兆 tokens**（將近 MiMo-V2.6-Flash 的 3 倍！）上預訓練，若用 **220,000 顆 NVIDIA GB300 GPU**，約需 **20 天**。

換算成 Oracle [公開牌價](https://www.oracle.com/il-en/a/ocom/docs/corporate/pricing/oracle-paas-and-iaas-global-price-list.pdf#page=58)租用 GPU，這趟訓練就要燒掉近 20 億美元：

`220,000 GPUs × 20 days × 24 hours × $18 = $1,900,800,000`

若改成買斷硬體，依 Epoch AI 估算每櫃 GB300 NVL72（內含 72 顆 GPU）約 **385 萬美元**，總硬體成本約 **117.6 億美元**（約 120 億美元）。

#### 3.2 誰能拿專有資料來訓練？

既然部分閉源模型已經吃到 130 兆 tokens，下一批資料要從哪裡來？我不知道 Grok 的資料來源，但我最近確實收到一封來自可信顧問公司（與 SpaceX 無關）的洽詢信，內容是想授權我的**生產環境 CUDA 程式碼**用於 LLM 訓練（[查看圖 30 原圖](https://substackcdn.com/image/fetch/$s_!EdbC!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcdd2b265-64e6-4644-9735-2b2b84673b7f_2400x1304.png)）。

我認為 2027 年及之後 ChatGPT、Claude、Gemini、Muse 與 Grok 的對決，關鍵就在於**誰能取得最多經過實戰考驗的企業程式碼**。（聰明的企業可能會多方議價，而最聰明的企業會把資料留給自己。）大型藥廠、律所與製造商往往坐擁資料寶庫，也有能力從較強的開源模型出發自行微調，把程式碼留在內部（[查看圖 31 原圖](https://substackcdn.com/image/fetch/$s_!HRYD!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbca23cad-7a46-4e85-9c0e-7712b82202b5_2400x1304.png)）。畢竟，若某家公司花了 20 年記錄哪些製程改動能降低不良率、哪些不行，又何必把核心優勢授權給下一代 GPT，讓競爭對手直接問它怎麼降不良率？

#### 3.3 Pretraining loss 告訴了我們什麼？

說到專有程式碼，[OpenAI](https://openai.com/index/perplexity-and-intelligence/) 會用自家保留下來的一部分程式碼庫計算 pretraining loss（log-perplexity），藉此預估模型在後訓練後的實力（[查看圖 32 原圖](https://substackcdn.com/image/fetch/$s_!KoQj!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F37caf657-8b9f-4a40-9408-9e68b4c0991c_1976x1230.png)）。

最驚人的是：OpenAI 花了約 **3 年**才把 loss 從 GPT-3.5 的 **0.99** 降到 GPT-5.2 的 **0.89**；但**光是今年一年**，就從 **0.89** 一舉壓到 GPT-6.2 Astra 的 **0.76**——單年進步幅度超過前三年總和！考量到越接近資料集的不可約損失（irreducible loss）應該越難下降，這點尤其令人印象深刻。

當然，我[近期也把這些數據](https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4#%C2%A7what-can-we-learn-about-post-training-from-openais-loss-curve-dec-8)對照 Artificial Analysis Progress Index v1 畫出來（[查看圖 33 原圖](https://substackcdn.com/image/fetch/$s_!P-v_!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53d6e82f-655c-4863-9809-91b33871c34a_2400x1916.png)）：`o1-preview` 幾乎就在 GPT-4o（8 月版）正上方，代表**幾乎相同的 pretraining loss，卻在後訓練加入推理訓練後多出 54 分**。儘管如此，回想 2024、2025 年大家都在爭論預訓練是不是「撞牆了」，從 2026 年 OpenAI 純預訓練端的降幅來看，我完全沒看到高原期——這恐怕是 2026 年最被低估的進展之一。

#### 3.4 後訓練、推論時擴展與 harness 工程

我在去年的報告預測，2026 年較大比例的進步會來自推論時擴展與工具改良；回看 OpenAI 的 pretraining loss 曲線，我顯然稍微低估了純預訓練的進步。

但後訓練的威力同樣不容小覷。[Z.ai](https://z.ai/blog/glm-5.3) 表示 **GLM-5.2 與 GLM-5.3 共用同一個預訓練底模**，因此可以完全排除預訓練差異；GLM-5.3 投入更多算力做強化學習與多樣化任務後，在報告中 **8 項寫碼基準全數大勝 GLM-5.2**（[查看圖 34 原圖](https://substackcdn.com/image/fetch/$s_!RgIj!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F83dcdb3f-6542-47ae-894b-b737b90a5e22_2400x1300.png)）。

不過有個小但書：在 DeepSWE 上，Z.ai 把逾時上限從 GLM-5.2 的 **2 小時**拉長到 GLM-5.3 的 **6 小時**。雖然找不到同為 6 小時的直接對照，但 [DeepSWE 團隊](https://deepswe.datacurve.ai/)在 **113 道任務**（v1.1，使用 `mini-swe-agent`）測過不同推理強度（reasoning effort；[查看圖 35 原圖](https://substackcdn.com/image/fetch/$s_!0sl_!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F38c45fe2-2a93-4d24-abf0-107fdb5ee6f6_2400x1016.png)）。下表依變因層次比較推理強度、後訓練與 harness 對得分的影響：

| 比較項目 | 固定條件 | 變動條件與數值結果 |
|---|---|---|
| 推論時擴展（DeepSWE v1.1） | 同模型 GLM-5.2、同 `mini-swe-agent` | High → Max 推理強度：**+7.5 個百分點**，單次平均成本 **+$1.08** |
| 後訓練（DeepSWE v1.1） | 同底模、同 Max 推理強度、同 harness | GLM-5.2 Max → GLM-5.3 Max：**+25.2 個百分點** |
| Harness 工程（15 套框架） | Max 推理強度（比較 GPT-6 Luna 與 GLM-5.3-Flash） | 在 Devin CLI 相差 **18.4 分**；在 Codex 僅差 **1.9 分** |

*圖 36 原圖顯示 Artificial Analysis 跨越 15 套寫碼代理 harness 的實測（星號代表兩模型使用同套 harness 的不同版本，[查看原圖](https://substackcdn.com/image/fetch/$s_!nmqK!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa58ad8bd-d5ca-44a4-b6a7-be263f263c5414_2400x1850.png)）。*

所以我去年的預測算對嗎？很難給出精確百分比，但 2026 年 LLM 之所以大幅躍進，正是因為這五條戰線同時發力：**LLM 架構、預訓練、後訓練、推論時擴展、harness 工程**。

#### 3.5 遞迴自我改進（RSI）是聖杯嗎？

如果前幾年 AI 圈最大流行詞是 AGI，今年肯定非 **RSI（recursive self-improvement，遞迴自我改進）**莫屬。完整版 RSI 指的是 LLM 自主研發出更強的下一代，再由下一代去研發下下一代；也有人談「軟式 RSI」（LLM 跑實驗，人類做關鍵研究決策）與沒有遞迴的「自動化研究」（全程固定用 LLM A 研發 LLM B、C；[查看圖 37 原圖](https://substackcdn.com/image/fetch/$s_!K9oE!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20922396-0a90-43f1-ad13-2011378daf19_2380x1720.png)）。

我把 RSI 看成一條光譜，而非二元開關。就連啟動 RSI 迴圈的提示詞怎麼寫，都會大幅影響結果。以第 2.5 節的 Inkling 2 Mini（24 個區塊）為例：如果具體問「該重複哪 12 個連續區塊 3 次？」，LLM 只要試遍 13 種可能；但如果泛問「不增加參數怎麼提升準確率？」，它會不會想到去重複 Transformer 區塊？在 2027 年，**算力依然是前沿訓練的瓶頸**，真正的勝負手在於「有限預算下，系統該預測並挑選哪些改動來實際跑實驗」。

這也是為什麼我在[回覆 Dwarkesh Patel](https://x.com/rasbt/status/2128252093400236223?a=Ig_ym6DvtqVh2tHM3ZI&s=20) 時說，就算某家實驗室先跑通全自動 RSI，也不代表其他家就玩完了。在假設兩間實驗室 A、B 每月各能跑一次大模型的思想實驗裡（[查看圖 38 原圖](https://substackcdn.com/image/fetch/$s_!0mVR!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb30048f8-0cc7-4946-b8df-457114ed8237_2400x1590.png)），A 先上 RSI，B 前 4 個月靠人類研究員挑改動，但第 5 個月 B 啟動 RSI 的第一次執行，就可能把 validation loss 降下前面 A 五輪總和的兩倍。無論如何，LLM 探索我們不會主動嘗試的複雜架構，確實有機會挖出像 2016 年 AlphaGo 對弈李世乭時令人困惑、事後卻成為關鍵致勝一手的那記「第 37 手（Move 37）」。

---

### 4. 文字分類器以「決策模型」之姿回歸

去年 12 月要是有人說 2026 年底的驚喜黑馬會是「文字分類器」，我絕對不會信。畢竟文字分類是 NLP 最古老的任務之一，所以當 TypeSafe AI 帶著 [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) 亮相時，我原本嗤之以鼻：「這不就是包了漂亮 API 的分類器嗎？我自己也能寫。」實際測過後我完全改觀——它跨任務的泛化能力令人驚艷，我[甚至讓它即時玩俄羅斯方塊](https://sebastianraschka.com/videos/tetris-jev/)。如今，幾乎每家主要 AI 公司都推出了自家閉源決策模型。

#### 4.1 什麼是決策模型？為什麼會爆紅？

簡言之，決策模型是**通用型文字分類器**：它不逐字生成自由文字，而是吃進一段輸入文本（Email、客服工單、代理目前狀態）與候選選項清單，直接回傳選擇結果與校準後的機率（[詳見我先前從 Bag-of-Words 談到 Jev 的專文](https://magazine.sebastianraschka.com/p/classifier-history-and-jev)）。它剛好卡在兩個極端之間：

1. **通用 LLM（如 GPT-6、Claude）**：開箱即用，但因逐字生成而較慢、較貴，可靠性也未必更好。
2. **任務專屬分類器（如微調的 ModernBERT 或加上分類頭的 Qwen4）**：針對單一窄任務夠快夠準，但無法泛化到沒微調過的新任務。

從這個角度看，Jev 有點像「分類領域的 ChatGPT 時刻」——不用自己微調，就能隨插即用丟進各種日常流程。

#### 4.2 決策模型怎麼給選項打分？

假設用 ModernBERT 把客服工單分派給 3 個團隊。不同於傳統為每個團隊設一個輸出節點，彈性決策模型可以共用**單一輸出節點**，在同一個 batch 裡重複放入同一張工單 3 次、搭配不同團隊描述，得出 3 個分數（如 `3.0`、`1.0`、`0.5`），再經 softmax 算出「帳務（billing）」機率為 **82%**；新增第 4 個團隊只需多塞一列（[查看圖 39 原圖](https://substackcdn.com/image/fetch/$s_!ZQIc!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F96f819b7-31c4-4634-afe3-37e527995e7f_2400x1384.png)）。

但若有 100 個團隊，同張工單重跑 100 次就太浪費。開源的 [GLiDE V1.2](https://arxiv.org/abs/2611.26509) 改把工單與 100 個團隊描述全放進**單一提示詞**，並從 [Qwen3.8 27B](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-27b/) 的輸出權重矩陣複製 **255 列**初始化分類頭（每個答案代碼一列），再僅對 A、B、C 的分數做 softmax（[查看圖 40 原圖](https://substackcdn.com/image/fetch/$s_!dUUo!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa692382c-e05b-4958-ad86-0169ceb6e807_2400x1384.png)）。順帶一提，OpenAI 的 Nikunj Handa 在 [Latent Space Podcast](https://www.youtube.com/watch?v=z9OkBD2-MDU&t=1731s) 提到，首版 [Decisions API](https://openai.com/index/decisions-api/) 直接沿用既有的 GPT-6 Luna 權重。想進一步比較不同實作路線，也推薦閱讀 Cameron Wolfe 的 [《Decision Models: Jev, Kev, Mammoth, Nimble, and More》](https://cameronrwolfe.substack.com/p/decision-models)。

#### 4.3 決策模型基準測試

決策模型已經熱門到 [Artificial Analysis](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index) 為它設立獨立榜單（2026 年 12 月 29 日的 **Decision Index v2.1** 涵蓋 6 項基準，同時計入準確率與信心校準；[查看圖 41 原圖](https://substackcdn.com/image/fetch/$s_!SSzY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F95014a17-5aea-4775-8846-c07532a198ea_2300x2760.png)）。目前市場除了開源代表 GLiDE 與始祖 Jev 外，也已擠滿 Google（Gemini Decision 2）、OpenAI（GPT-6 Luna Decisions）、Microsoft（Microsoft-Decision-1.1）、NVIDIA（Nemotron 3.5 Decision）等選項。比較上較棘手的是我們不知道 Jev 的參數量；我推測上榜的 GLiDE v1.3 應是最大的 **27B** 版本，而從 GLiDE 論文（於單張 RTX PRO 6000 GPU 測試 5 款規模）的數據來看，底模尺寸對分數與延遲的影響非常巨大（[查看圖 42 原圖](https://substackcdn.com/image/fetch/$s_!Wjgy!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbf257551-3775-42a6-99c5-b1f95d12bf9e_2400x1090.png)）。

#### 4.4 決策模型對 2027 年的意義

我現在每週都會用 Jev 幫我從信箱篩出記帳所需的收據與發票。最近一次執行共發出 **561 次 API 請求**，就算每次都算滿 1,000 個輸入 tokens，總花費也**不到 3 美分**！它便宜到根本不必煩惱找更便宜的替代品，唯一可能讓我改用本機 GLiDE 的理由只剩隱私考量。決策模型沒那麼吸睛，應該不會在 2027 年掀起動搖天下的新聞，但它肯定會在日常工作流裡紮根留存。

---

### 5. 回顧 2026 年並展望 2027 年

#### 5.1 其他四個值得記錄的 2026 年發展

**1. 權重空間程式設計（Weight-space programming）。** 概念是讓一個 LLM 直接寫 Python 程式碼去檢視並修改另一個 LLM 的權重，全程不做半步梯度下降。MIT 的 Rikiya Takehi 等人在[實驗](https://rikiyat.github.io/blog/weight-space-programming/)中給了 GPT-6 Astra 50 次前向傳遞預算去動 Qwen3.5-0.8B（評測輸出上限 32,768 tokens；[查看圖 43 原圖](https://substackcdn.com/image/fetch/$s_!1QYP!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1dcfaff0-43c7-463d-9030-7aadb204462c_2400x1030.png)），結果它只改動了 **0.016% 的權重**，就大幅拉高 MATH-500 準確率（推測主因是縮短輸出，避開原模型寫不出答案就爆上下文限制的問題）。不過這類效果其實也能靠幾十步 RLVR 達成：我在新書 [《Build a Reasoning Model (From Scratch)》](https://sebastianraschka.com/reasoning-from-scratch/) 第 6 章用 GRPO 訓練 Qwen3-0.6B-Base 50 步（輸出上限 2,048 tokens；[查看圖 44 原圖](https://substackcdn.com/image/fetch/$s_!m8Qs!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0f34cc39-a315-4c30-b886-a11ecffa6ddb_2400x1030.png)）。以 [Lambda](https://lambda.com/pricing) 每小時 **$1.99** 單卡粗估（不含最終評測；[查看圖 45 原圖](https://substackcdn.com/image/fetch/$s_!RYsH!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F89bd5dec-2d9f-48f0-9144-5a1022548641_2400x1673.png)），GRPO 僅約 **$2**，權重空間程式設計則約 **$35**。認真微調仍會仰賴梯度下降，但想對開源模型做幾個快速小調整，這確實大幅降低了門檻。

**2. LLM 投入數學研究。** 繼 2025 年 11 月前後寫碼大爆發後，數學很可能是今年 LLM 進步最震撼的領域（computer use 也很強）。5 月 [OpenAI 模型](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)推翻了 Paul Erdős 高齡 80 年的單位距離猜想；9 月 [OpenAI](https://openai.com/index/navier-stokes-solution/) 發表受迫版 Navier-Stokes 方程式證明；11 月 [Levent Alpöge](https://alpo.ge/remark.pdf) 宣布與 Claude 協作完成黎曼猜想的 Lean 形式化證明。這不代表數學家失業——每個案例都仍須專家把模型指向對的問題，且成本高得驚人：解出 Navier-Stokes 的團隊同時出動約 **10,000 個平行代理**，總共生成約 **1,300 億 tokens**；按 [GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) 每百萬輸出 tokens **$40** 的標準費率換算，光輸出成本就高達 **520 萬美元**，前沿實驗室外的研究者根本負擔不起。

**3. 閉源鎖定與研究限制。** 使用閉源模型的風險不只是下架，還包括拒絕協助特定技術工作。Anthropic 在 [12 月 18 日宣布](https://www.anthropic.com/news/expanding-safeguards-ai-research)限制新款 Opus 模型協助「所有規模的 LLM 預訓練研究」（但內部研究模型不受限）；近期開發者也抓包 [Claude Desktop 未經告知進行裝置指紋採集](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)，Anthropic 雖在 [12 月 29 日致歉](https://x.com/addyosmani/status/2137782466043654191)並稱屬部分個人帳號防詐測試，仍讓人感覺信任受損。（就我個人而言，我下半年根本沒用 Anthropic 的模型，雖然從基準看來它們確實非常強。）這些都是我更重視開源權重模型的原因。

**4. 我們未來還能自由下載權重嗎？** 10 月[中國商務部](https://english.mofcom.gov.cn/News/SpokesmansRemarks/art/2026/art_74bf283f105a4b19a11f7430df3671ae.html)提出針對特定 LLM 的出口管制，但對合規開源發布保留自動許可，MiniMax 一週後便完成註冊，目前影響似乎有限。接著 12 月 9 日，兩位美國眾議員提出 [TRACE Act](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/xhtml/BILLS-119hr11301ih.html)，若立法通過，日後從 Hugging Face 下載特定外國 LLM 得提供經認證的電話號碼；隔天 12 月 10 日，兩位參議員則提出 [Open-Source AI Leadership Act](https://www.govinfo.gov/content/pkg/BILLS-119s5896is/html/BILLS-119s5896is.htm) 以鼓勵採用*美國*開源模型。我前面預測 2027 年開源差距維持 3–6 個月，前提正是各實驗室依然願意**而且被允許**釋出最強權重。

#### 5.2 我的 2026 年度 AI 關鍵字

去年我選的是 *benchmaxxing*（過度針對基準分數調校）。今年我把 4 個候選詞拿去[投票](https://x.com/rasbt/status/2137980827967660518)，截至 12 月 29 日開票約 7 小時，**harness** 以 **2.0 個百分點**領先 RSI（[查看圖 46 原圖](https://substackcdn.com/image/fetch/$s_!HRkY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ea17aa7-b4f3-47bf-9f28-c67da608f62a_882x366.png)）。這非常貼切：今年幾乎整個技術圈都從聊天介面轉向寫碼 harness（Codex、Pi、OpenCode、Claude Code 等）或通用代理 harness（OpenClaw、Hermes、dots、Grokbot、Muse 等）。（想拆解架構元件可看我的 [《Components of A Coding Agent》](https://magazine.sebastianraschka.com/p/components-of-a-coding-agent)。）

#### 5.3 回顧我去年對 2026 年的 5 項預測

下表依序檢視 2025 年 12 月提出的 5 項預測與 2026 年兌現分數（作者自評 2 項全對、3 項部分命中）：

| 2026 年預測 | 評分 | 2026 年實際發展 |
|---|---|---|
| 1. 推出快速便宜的消費級文字擴散模型 | 部分命中 | Google [Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/) 仍屬實驗階段，雖有 [Mercury 3](https://www.inceptionlabs.ai/blog/introducing-mercury-3)，但未成主流（倒是冒出決策模型！） |
| 2. 本機 LLM 廣泛支援工具呼叫 | 全數命中 | OpenCode、Pi、Qwen Code、Claude Code（經 Ollama）皆已支援，離線讀寫改測成為日常 |
| 3. RLVR 跨出數學與程式設計 | 全數命中 | 例如 [Genentech 研究員](https://arxiv.org/abs/2609.04735)以 RLVR 訓練 Qwen3.6 35B-A3B 修改分子結構 |
| 4. 降低對傳統 RAG 的依賴 | 部分命中 | 許多企業改讓代理直接用 `grep` 搜檔案，但缺乏正式統計數據 |
| 5. 進步主因來自工具改良與推論時擴展 | 部分命中 | 從跨 15 套 harness 的巨大分差可見一斑，但難以精確切出貢獻百分比 |

#### 5.4 我的 2027 年五大預測

1. **迴圈式 Transformer 大普及。** 我預估 **2027 下半年將有 30–50%** 的開源權重發布重複使用 Transformer 區塊。若下半年維持與 2026 下半年相同的 **63 次**發布，就代表得從目前的 **5 款**暴增至 **19–31 款**（[查看圖 47 原圖](https://substackcdn.com/image/fetch/$s_!bl67!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffa4df0f5-043e-477b-9da7-88ccc94cae8d_2400x1170.png)）。
2. **開源差距續留 3–6 個月。** 在 Artificial Analysis Progress Index 上，最強開源權重模型預計仍落後公開可得的閉源模型約 **3–6 個月**。
3. **「評論者（reviewers）」的崛起。** 今年我用寫碼代理寫了不少小工具（如專屬的待辦／行事曆／排程 App），但我真的想把每個 5 美元的 App 和服務都自己重做一遍嗎？想像自己 vibe-code 一個類似 Zoom 或 Riverside 的錄音軟體，錄完 2 小時卻發現少錄了 1 個人的聲音；或者自製 Dropbox，結果得讓代理 24 小時待命修資安漏洞。只要收費合理，牽涉伺服器通訊、資安與維護的成熟服務仍相對安全。與此同時，2027 年新軟體與新遊戲會爆量湧現，真正稀缺的不再是「寫出程式」，而是品味與測試迭代——如果某位可信評論者花一個月測了 10 款 Podcast 錄音 App 並幫我篩掉垃圾（slop），那比我自己亂試或自己重寫還值錢。
4. **從 computer use 走向機器人。** 目前讓 LLM 接機器人主要有兩條路（[查看圖 48 原圖](https://substackcdn.com/image/fetch/$s_!F7AL!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbba7d9f7-c63a-4472-bfcf-965b137300a0_2400x1790.png)）：直接輸出低階夾爪姿態，或下高階指令給專屬 VLA（視覺－語言－動作）模型。[Hengyuan Hu 等人](https://arxiv.org/abs/2607.11119)今年已用 Codex 搭配 GPT-6 Astra，不訓練專屬策略模型就直接透過視覺介面操控 Stretch 4 機器人。我預測 2027 年會有越來越多做法直接拿通用 computer-use 代理，靠截圖、滑鼠點擊與鍵盤輸入，像人類遠端操作一樣控制機器人。
5. **AI（內容）疲乏。** 最後一個預測比較不那麼技術：白天都在跟 LLM 打交道，我睡前反而更愛翻閱實體小說，而且多半是 LLM 問世前寫的（搞不好 2027 年我最愛的科幻子類型是「AI 時代之前寫的 AI 小說」）。在工作上越依賴生成式 AI，我們在閒暇時就越不想消費 AI 生成的內容，反而會刻意尋找人類創作者。為什麼會有人願意聽一場 1–2 小時、五個人互相插嘴又離題的 Podcast，而不是看 LLM 縮寫成一段？因為離題往往最有趣，而且我們想聽的是「人」。（誠實揭露：我上個月也開了自己的 Podcast [《Ahead of AI to Go》](https://magazine.sebastianraschka.com/s/ahead-of-ai-to-go)，不過單集短很多啦。）

感謝大家今年讀完這麼長的文章，以及所有用心的留言與提問，期待 2027 年繼續交流！

<div class="sep">· · ·</div>

## 當「模型本身」退成元件，真正決定勝負的是架構經濟學與驗證品味

Raschka 這份年度總結之所以值得反覆對照，在於它把 2026 年的社群雜音收斂成兩條極其冷靜的工程主線：**效率工程全面接管架構設計**，以及 **harness 與後訓練成為比純模型分數更有體感的槓桿**。

從數據來看，2026 年最反直覺的訊號藏在三處落差的並列對比之中。第一，OpenAI 內部程式碼庫的 pretraining loss 單年降幅（0.89 → 0.76）超過前三年總和，證明「預訓練撞牆論」至少在資料與算力仍可擴張的閉源巨頭手中並未發生；然而，同一顆底模 GLM-5.2 到 5.3 靠後訓練就能多跳 25.2 個百分點，同一款模型塞進 Devin CLI 與 Codex 的差距更能達 18.4 分——這意味著在真實產品端，「買哪個 API」的權重正在快速被「怎麼編排工具與上下文」稀釋。第二，開源模型追趕公開閉源版的時間差穩在 3–6 個月，甚至 DeepSeek V4.1 Flash 用六分之一成本跑平 Kimi K3.1 Pro；但 Raschka 自己也點出兩道陰影：閉源實驗室「內部模型 vs. 公開版」的落差恐達 6–9 個月，且中美雙邊若對權重釋出或下載築牆（如 TRACE Act），這條 3–6 個月的安全墊隨時可能斷裂。第三，決策模型的強勢回歸與 `grep` 取代傳統 RAG，都在提醒架構設計者：**不是每個節點都需要昂貴的自回歸生成**，把低成本分類、校準機率與確定性工具拆出來，才是 2026 年真正省錢又穩健的系統工程。

不過，這份回顧仍有兩個值得保持保留的盲點。其一，文中所有「110 款架構趨勢」幾乎全數取樣自**開源權重社群**，而最強的閉源模型（GPT-6.2/6.3 Astra、Claude Opus 5.6、Gemini 4 等）並未公開完整架構細節；把開源的 GQA、MLA、Looped Transformer 比例直接當成整個前沿領域的共識，難免忽略了閉源實驗室可能已經走上不同分支（例如內部未揭露的稀疏或記憶結構）。其二，Raschka 在「評測評論者崛起」與「AI 內容疲乏」中樂觀預期人類品味會自然勝出，卻低估了**驗證成本的不對稱**：當新軟體、論文與測試報告都以十倍速傾瀉而下，光靠少數可信評論者未必撐得住過濾壓力；未來真正稀缺的，恐怕不只是「寫心得的人」，而是能設計可重現基準、保留完整執行軌跡，並把「品味」轉譯成自動化測試閘門的系統建造者。

換言之，走進 2027 年，AI 工程的競爭焦點已經從「追逐最強單一模型」轉移到三件事：**用 1/6 成本搭配對的 harness 跑出同等結果、替高頻判斷接上便宜且校準良好的決策模型，以及建立不依賴單一供應商封鎖線的評估與備援彈性。** 當模型能力越容易取得，「省下多少 KV cache、減少多少錯誤路由、能替讀者篩掉多少 slop」這些樸素卻可量化的工程決策，才會真正拉開差距。
