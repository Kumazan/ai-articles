---
title: "前沿 AI 能力約 11 個月後就能跑在筆電上：Epoch AI 實測 400 億參數以下開源模型追趕軌跡"
description: "Epoch AI 統計顯示，可跑在 48GB MacBook Pro 的 400 億參數以下開源模型平均落後前沿 11.2 個月；寫碼僅差 5 至 7 個月，但離線事實記憶落後 28.5 個月。"
date: 2026-12-27
author: Avery Yen (Epoch AI)
layout: post
permalink: /2026-12-27/laptop-open-models-eci-gap.html
image: /2026-12-27/og-laptop-open-models-eci-gap.png
---

<div class="hero-badge">AI News · 2026-12-27</div>

![](/ai-articles/2026-12-27/og-laptop-open-models-eci-gap.png)

**原文連結：** [Frontier AI performance arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

## 摘要

- **平均落後 11.2 個月，但趨勢正在小幅擴大**：自 2024 年 1 月起，可跑在 48GB MacBook Pro 上的 400 億參數以下開源權重模型，在 Epoch Capabilities Index（ECI）上平均落後前沿模型 11.2 個月（90% 信賴區間為 9.8 至 12.2 個月）；不過因小模型年增約 13.5 分、低於前沿的 17.2 分，差距從 2024 年 1 月的 6.3 個月擴大至 2026 年 12 月的 16.2 個月。
- **Muse Glimmer 1.5 刷新筆電級開源紀錄**：Meta 於 2026 年 12 月 18 日釋出的 300 億參數模型 Muse Glimmer 1.5 拿下 ECI 156.3 分，已逼近 2026 年 2 月前沿的 Claude Opus 4.6 與 Gemini 3.1 Pro；若趨勢延續，筆電級開源模型有望在 2027 年中（90% 信賴區間為 2027 年 5 月至 11 月）追上 Claude Fable 5。
- **寫碼推理逼近前沿，離線事實記憶落差懸殊**：拆解單項基準測試後，小模型在代理式寫碼與 STEM 推理（Terminal-Bench 4.1、FrontierCode 2.0、CritPt v2）僅落後前沿約 5 至 7 個月，但在考驗離線事實記憶的 SimpleQA Verified 上卻落後 28.5 個月，且分數變異有 73% 由總參數量的對數值解釋。
- **48GB MacBook Pro 實測可跑 256K 上下文代理任務**：Epoch AI 以配備 M5 Pro 晶片、售價 3,299 美元的 48GB MacBook Pro 實測三款頂尖小模型跑 OhMyPi 程式代理任務，三者皆支援至少 256,000 Token 上下文並在 1 小時內完賽，生成速度介於 38.3 至 157.4 tok/s，已可比肩雲端 API 中位數速度。
- **五大架構創新推升小模型效率**：多 Token 預測、卸載式 n-gram 查找表、稀疏與線性注意力機制、層循環（layer looping）與混合專家架構（MoE），讓 400 億參數以下模型得以在筆電記憶體內發揮高推理效能。
- **4-bit 量化對能力影響極微**：實測 Gemma 4 31B IT 的原廠 4-bit QAT（145.4 vs 145.9）、Muse Glimmer 1.5 的原廠 INT4（154.7 vs 156.3）以及 Qwen3.8 27B 的 llama.cpp 4-bit GGUF，均未見一致的能力折損，意味著開發者在筆電端跑 4-bit 量化模型已相當務實。

<div class="sep">· · ·</div>

2026 年 12 月 22 日 · 作者：Avery Yen

自 2024 年 1 月以來，體積小到能塞進一台 48GB MacBook Pro 的最強開源權重（open-weight）模型，依 Epoch Capabilities Index（ECI）衡量，平均需要 11.2 個月就能追上前沿模型的能力水準。如今，願意動手設定的使用者已經不必連上任何雲端 API 供應商，就能在筆電本機跑起代理（agent），完成寫碼任務與各種進階推理工作流程——而這種能力水準，在去年此時還只有雲端託管的大型語言模型（LLM）才辦得到。我們也在一台 48GB MacBook Pro 上，實際用目前分數最高的三款模型跑了一次程式開發代理任務，驗證它們確實具備實用性。

以下兩張表列出自 2024 年 1 月起，在 ECI 上創下紀錄的 400 億參數以下開源權重模型，以及同期創下整體前沿紀錄的所有模型。各表依序呈現模型名稱、開發機構、發布日期、（若適用）參數量與 ECI 分數。

### 在 ECI 創下紀錄的 400 億參數以下開源權重模型

| 模型 | 開發機構 | 發布日期 | 參數量（十億） | ECI 分數 |
| :--- | :--- | :--- | ---: | ---: |
| phi-3-small 7.4B | Microsoft | 2024-04-23 | 7.4 | 116.1 |
| Gemma 2 27B | Google DeepMind | 2024-06-24 | 27.0 | 119.0 |
| Phi-4 | Microsoft Research | 2024-12-12 | 14.0 | 129.7 |
| QwQ-32B | Alibaba | 2025-03-05 | 32.5 | 136.4 |
| Qwen3-32B | Alibaba | 2025-04-29 | 32.8 | 136.7 |
| Qwen3-30B-A3B-Thinking (Jul 2025) | Alibaba | 2025-07-30 | 30.0 | 138.1 |
| Qwen3.5-35B-A3B | Alibaba | 2026-02-24 | 35.0 | 143.9 |
| Gemma 4 31B IT | Google DeepMind | 2026-04-02 | 31.0 | 145.9 |
| Qwen3.6 27B | Alibaba | 2026-04-22 | 27.0 | 146.7 |
| Qwen 3.8 27B | Alibaba | 2026-08-14 | 27.0 | 150.7 |
| Inkling 2 Mini | Thinking Machines | 2026-11-20 | 26.4 | 151.0 |
| Muse Glimmer 1.5 | Meta AI | 2026-12-18 | 30.0 | 156.3 |

### 在 ECI 創下紀錄的整體前沿模型

| 模型 | 開發機構 | 發布日期 | ECI 分數 |
| :--- | :--- | :--- | ---: |
| GPT-4 Turbo (Nov 2023) | OpenAI | 2024-01-25 | 125.0 |
| Claude 3 Opus | Anthropic | 2024-02-29 | 125.9 |
| GPT-4 Turbo (Apr 2024) | OpenAI | 2024-04-09 | 126.3 |
| GPT-4o (May 2024) | OpenAI | 2024-05-13 | 128.6 |
| Claude 3.5 Sonnet | Anthropic | 2024-06-20 | 130.0 |
| o1-mini | OpenAI | 2024-09-12 | 135.2 |
| o1 | OpenAI | 2024-12-17 | 141.1 |
| Claude 3.7 Sonnet | Anthropic | 2025-02-24 | 141.3 |
| Gemini 2.5 Pro (Mar 2025) | Google DeepMind | 2025-03-31 | 144.3 |
| o3 | OpenAI | 2025-04-16 | 146.9 |
| o3-pro | OpenAI | 2025-06-10 | 147.3 |
| GPT-5 | OpenAI | 2025-08-07 | 150.0 |
| GPT-5 Pro | OpenAI | 2025-10-07 | 151.5 |
| Gemini 3 Pro | Google DeepMind | 2025-11-18 | 152.7 |
| GPT-5.2 Pro | OpenAI | 2025-12-11 | 157.2 |
| GPT-5.4 Pro | OpenAI | 2026-03-05 | 160.3 |
| GPT-5.5 Pro | OpenAI | 2026-04-23 | 163.0 |
| Claude Fable 5 | Anthropic | 2026-06-09 | 163.6 |
| Claude Opus 5 | Anthropic | 2026-07-24 | 164.3 |
| Claude Fable 5.1 | Anthropic | 2026-09-01 | 166.2 |
| GPT-6 Astra | OpenAI | 2026-09-03 | 169.4 |
| Claude Fable 5.2 | Anthropic | 2026-11-09 | 172.1 |
| GPT-6.3 Astra | OpenAI | 2026-12-11 | 174.8 |
| GPT-Ada | OpenAI | 2026-12-21 | 177.4 |

若細看各項特定基準測試，前沿模型與小型開源模型（定義為 400 億參數以下）之間的落差幅度其實非常懸殊。小型開源模型在代理式寫碼與 STEM 推理方面離前沿更近，但在離線世界知識上則明顯落後得多。與此同時，開源權重模型供應商也透過[多 Token 預測（multi-token prediction）](https://research.meta.ai/blog/introducing-muse-glimmer-open-agentic-model#faster-generation-through-speculative-decoding)、[權重壓縮（weight compression）](https://blog.google/innovation-and-ai/technology/developers-tools/quantization-aware-training-gemma-4/)以及[記憶體效率更高的架構](https://arxiv.org/abs/2505.06708)，讓本機工作流程變得越來越實用。如果這股趨勢持續下去，我們有望在 2027 年中左右（90% 信賴區間為 2027 年 5 月至 11 月），在筆電級大小的開源模型上看到追平 Claude Fable 5 的能力。

*註：Epoch AI 的研究成果採 [Creative Commons Attribution（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/) 授權，註明來源與作者即可自由使用、散布與重製。*

## 深入解讀這張趨勢圖

體積小到能跑在 48GB Mac（例如售價 3,299 美元的 MacBook Pro）上的開源權重模型，正朝著 2027 年中達到 Claude Fable 5 水準的方向邁進。Meta 於 2026 年 12 月 18 日發布的 Muse Glimmer 1.5（300 億參數），創下了 400 億參數以下模型的新紀錄——ECI 達 156.3 分，已接近 2026 年 2 月的 Claude Opus 4.6 與 Gemini 3.1 Pro。

自 2024 年 1 月起，創紀錄的 400 億參數以下開源權重模型，其年度進步幅度低於整體前沿（依 2026 年 12 月 21 日的 ECI 重新擬合結果，每年約進步 13.5 個 ECI 分數，對比前沿的 17.2 分），平均落後前沿趨勢線 11.2 個月才達到同等水準（90% 信賴區間為 9.8 至 12.2 個月），但整體仍呈現穩定上升的軌跡。

雖然 ECI 能捕捉綜合能力，但單項基準測試的表現卻與整體趨勢分歧劇烈。小型開源模型在代理式寫碼與 STEM 推理上與前沿相當接近（在 Terminal-Bench 4.1、FrontierCode 2.0 與 CritPt v2 上約落後 5 至 7 個月），但在離線事實記憶（SimpleQA Verified）上卻落後約 28 個月。

自 2026 年 1 月以來，只有 Google 的 Gemma、阿里巴巴（Alibaba）的 Qwen、Thinking Machines 的 Inkling Mini，以及 Meta 的 Muse Glimmer，曾登上 ECI 400 億參數以下類別的榜首。為了確認這些模型在實務上真的跑得動，我們拿其中分數最高的三款模型，在一台 48GB MacBook Pro 上實際進行寫碼測試，並預留至少 256,000 Token 的上下文視窗空間。

這波進展背後由多項架構與訓練創新所推動：

- **多 Token 預測（Multi-token prediction）**：一次預測多個 Token，加快文字生成速度。
- **卸載式 n-gram 查找表（Offloaded n-gram lookup tables）**：把常見 Token 序列的查找表卸載到 SSD 或系統記憶體（RAM），把顯示記憶體（VRAM）空間留給模型權重與上下文。
- **稀疏與線性注意力機制（Sparse and linear attention）**：降低長提示詞的記憶體與運算成本，讓 256,000 Token 上下文視窗在筆電上成為可行方案。
- **層循環（Layer looping）**：重複使用神經網路層，在不增加記憶體需求的前提下擴展推論時運算量。
- **混合專家架構（Mixture-of-experts，MoE）**：每個 Token 僅啟用一小部分參數，大幅削減運算需求。

## 資料來源

本分析採用截至 2026 年 12 月 21 日的 Epoch Capabilities Index（ECI）基準測試資料。（由於每當有新評測結果加入，ECI 分數都會重新估計，因此本文報告的分數與每年進步分數均以該次重新擬合為準，無法直接與較早的 ECI 快照數值比較。）我們將所有受測模型的整體前沿，與 Epoch 實測過且參數量低於 400 億的開源權重模型進行比較（排除如「Qwen Flash」等僅限私有託管的變體模型）。整體前沿包含 GPT-Ada 這類限制存取的模型；若將其排除，平均落差會從 11.2 個月微調為 11.1 個月。

至於下方「分析方法與結果」一節中的單項基準拆解，我們採用了 Epoch AI 的 [CritPt v2](https://epoch.ai/benchmarks/critpt-v2) 與 [SimpleQA Verified](https://epoch.ai/benchmarks/simple-qa-verified) 資料集，並搭配 Artificial Analysis 的 [Terminal-Bench 4.1](https://artificialanalysis.ai/evaluations/terminalbench-4-1) 與 [FrontierCode 2.0](https://artificialanalysis.ai/evaluations/frontiercode-2-0) 排行榜（快照日期皆為 2026 年 12 月 21 日）。

## 分析方法與結果

為了估計核心的 ECI 能力落差，我們針對自 2024 年 1 月以來所有創紀錄模型，以及 400 億參數以下創紀錄開源權重模型，分別擬合線性趨勢線，得出平均落後 11.2 個月（90% 信賴區間為 9.8 至 12.2 個月）。具體作法是針對 2024 年 1 月 1 日之後的每一天，計算 400 億參數以下模型的趨勢線要過多久才能達到前沿趨勢線的水準。

這道落差已從 2024 年 1 月的 6.3 個月擴大至 2026 年 12 月的 16.2 個月，原因在於 400 億參數以下模型的 ECI 成長斜率較緩：整體前沿每年增加 17.2 個 ECI 分數（90% 信賴區間為 16.6 至 17.8），而 400 億參數以下模型每年僅增加約 13.5 分；不過由於 400 億參數以下創紀錄的模型數量較少，這個成長率的不確定性也較高（90% 信賴區間為 10.9 至 14.9）。

針對單項基準測試，我們計算截至 2026 年 12 月 21 日的當下前沿落差，步驟如下：

- 找出目前可得、參數量低於 400 億且分數最高的開源權重模型。
- 若該模型的分數達到或超過某個歷史前沿模型，即視為已追上該模型。
- 找出符合資格的前沿模型最後一天穩居榜首的日期，並計算該日至 2026 年 12 月 21 日之間相隔的時間（沿用 Epoch 2026 年 5 月開源與閉源比較報告所採用的「最後交會日」慣例）。

下表依序比較四項基準測試中，最強的 400 億參數以下模型、追平紀錄的距今月數、依最後榜首日計算的落差，以及所追平的歷史前沿模型：

| 基準測試 | 最強 <400 億參數模型 | 追平紀錄距今 | 落差（依最後榜首日） | 追平的前沿模型 |
| :--- | :--- | ---: | ---: | :--- |
| Terminal-Bench 4.1 | Muse Glimmer 1.5 | 6.8 個月 | 6.4 個月 | Claude Opus 4.8（2026 年 5 月） |
| FrontierCode 2.0 | Muse Glimmer 1.5 | 5.4 個月 | 5.0 個月 | GPT-5.6 Terra（2026 年 7 月）* |
| CritPt v2 | Qwen4 35B-A3B | 16.5 個月 | 6.7 個月 | GPT-5（2025 年 8 月）* |
| SimpleQA Verified | Qwen4 35B-A3B | 33.7 個月 | 28.5 個月 | Claude 3 Opus（2024 年 2 月） |

*註：「追平紀錄距今（Age of matched record）」是從所追平前沿模型的發布日算起，而非從它最後一天居首的日期算起，並列呈現供對照。標記 `*` 的 FrontierCode 2.0 與 CritPt v2 在該時期有多款前沿模型缺乏公開分數（例如 FrontierCode 2.0 排行榜上沒有 GPT-5.6 Sol 或 Claude Fable 5 的分數），因此表列追平對象僅為該時間點有公開成績的最高分模型，實際落差只會大於或等於此數值（下限）。此外，截至 2026 年 12 月 22 日，Muse Glimmer 1.5 在 CritPt v2 上已以 [62.0%](https://artificialanalysis.ai/evaluations/critpt-v2) 超越 Qwen4 35B-A3B，但對應時期缺乏可拿來比對的前沿模型公開成績。*

不同於寫碼與技術推理，SimpleQA Verified 上的離線事實記憶能力與「參數量」高度綁定，而非發布日期。目前最強的小型開源模型（Qwen4 35B-A3B）得分僅為 12.9%，只比 2024 年 2 月的前沿水準 12.6%（Claude 3 Opus）略高一點，遠不及 2024 年 8 月躍升至 26.0% 的 GPT-4o。在 Epoch 的 SimpleQA Verified 資料集所收錄的 29 款公開開源權重模型中，總參數量的對數值（log(total parameters)）就能解釋約 73% 的分數變異（r = 0.86，R² = 0.73），而發布日期幾乎完全沒有解釋力（r = -0.13，R² = 0.02）。（不論是否將 n-gram 查找表計入參數量，這個結論皆成立。）

### 48GB MacBook Pro 本機程式代理實測

為了驗證分數最高的 400 億參數以下模型在開發者筆電上確實堪用，我們在一台 48GB MacBook Pro（M5 Pro）上，使用多組原廠與第三方權重、不同量化方式與檔案格式，執行了一項簡短（約 1 小時）的程式開發代理任務。透過 OhMyPi 實測確認，Muse Glimmer 1.5、Inkling 2 Mini 與 Qwen4 35B-A3B 皆具備至少 256,000 Token 的可用上下文空間，且三款模型都在 1 小時限時內順利完成寫碼部分。

我們為每款模型分別開啟獨立的 OhMyPi 工作階段端到端執行任務：Inkling 2 Mini 與 Qwen4 35B-A3B 跑在 Inco.AI 的 Splash 1.8.2（一款針對 Apple Silicon 打造的 AI 推論引擎）上；Muse Glimmer 1.5 則直接開箱使用 Meta 的 muse-inference。針對 Qwen4 35B-A3B，我們採用了一版專為 Splash 最佳化的第三方量化感知訓練（QAT）版本，僅用於速度基準測試；Inkling 2 Mini 則使用原生權重，Muse Glimmer 1.5 則直接使用 Meta 官方的 INT4 權重。

下表依序列出三款模型在本機實測中的推論引擎、總執行耗時、生成 Token 數與生成速度（tok/s）：

| 模型 | 推論引擎 | 執行耗時 | 生成 Token 數 | 生成速度（tok/s） |
| :--- | :--- | ---: | ---: | ---: |
| Qwen4 35B QAT | Splash | 3m 56s | 33,531 | 157.4 |
| Inkling 2 Mini native | Splash | 16m 16s | 60,417 | 71.9 |
| Muse Glimmer 1.5 INT4 (QAD) | muse-inference | 6m 40s | 15,024 | 38.3 |

在這些實測中，生成吞吐量介於 38.3 tok/s（Muse Glimmer 1.5）至 157.4 tok/s（Qwen4）之間。這組數據來自單一任務，並不代表所有工作負載的表現。作為對照參考，在 2026 年 12 月 5 日的快照中，中位數雲端供應商提供 GPT-6.2 Astra 的速度為 45 tok/s、Claude Fable 5.2 為 75 tok/s（資料來源為 OpenRouter 端點統計，由 [i10x](https://i10x.ai/news/ai-model-speed-index-december-2026-fastest-providers-uptime) 報導）。

### 4-bit 量化是否會拖垮基準分數？

為了檢驗使用第三方量化權重是否會讓基準測試表現退步，我們也將 Qwen3.8 27B 的全精度版本與 [llama.cpp 的 4-bit GGUF](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF?show_file_info=Qwen3.8-27B-Q4_K_M.gguf) 權重在五項基準測試上進行正面對照，結果並未觀察到一致的能力折損。

下表依序比較 Qwen3.8 27B 全精度 FP16（vLLM）與 4-bit GGUF Q4_K_M（llama.cpp）在五項基準測試的成績：

| 基準測試 | Qwen3.8 27B FP16 (vLLM) | Qwen3.8 27B GGUF Q4_K_M (llama.cpp) |
| :--- | ---: | ---: |
| GPQA Diamond | 89.2% | 91.9% |
| SimpleQA Verified | 9.7% | 7.7% |
| Mock AIME | 88.3% | 97.8% |
| Chess Puzzles | 18.0% | 15.0% |
| Mystery Game | 17.0% | 17.0% |

## 假設與研究限制

我們在 Epoch Capabilities Index 中呈現的是各模型全精度（「原生」）版本於最佳設定下的基準分數，且只要可行，皆直接使用第一方供應商釋出的權重進行獨立評測。整份分析僅納入可供下載的開源權重模型，並排除「Qwen Flash」等私有託管變體。由 Epoch 以外機構計算的第三方排行榜，可能採用不同的評估條件，或依賴未公開的權重檔案。

為了確認把模型塞進筆電所需的量化處理是否會帶來能力損失，我們評測了 Google 官方為 [Gemma 4 31B IT](https://huggingface.co/google/gemma-4-31B-it-qat-w4a16-ct) 提供的 4-bit QAT 權重，以及 llama.cpp 團隊為 [Qwen3.8 27B](https://huggingface.co/lmstudio-community/Qwen3.8-27B-GGUF/blob/5a7da681f60570ab5b439a587e912d2e5eddb582/Qwen3.8-27B-Q4_K_M.gguf) 製作的 4-bit 訓練後量化（PTQ）權重（Qwen 團隊本身不釋出低於 8-bit 精度的量化權重檔）。

在 ECI 上，Gemma 4 31B IT 全精度得分為 145.9，4-bit QAT 則為 145.4。Meta 官方為 Muse Glimmer 1.5 提供的 INT4 權重，採用量化感知蒸餾（quantization-aware distillation）而非 QAT 製成，得分為 154.7，對比全精度的 156.3，這 1.6 分的差距仍落在兩組分數的不確定範圍內。Qwen3.8 的 4-bit GGUF 版本在上述五項抽樣基準中也未呈現一致的能力折損（第三方量化版本不計入正式 ECI 分數）。

我們的量化折損結果僅限於這三組正面對照，但整體顯示全精度模型代表量化模型表現的絕對上限，只是在實務上未必每次都能完全觸及。當不同權重格式各自對應不同的推論引擎、平台或硬體時，要單純分離出量化的影響並不容易。

凡是條件允許之處，我們都盡量在相同平台（Linux 上的 vLLM）進行評測；但因為 GGUF 檔案並非為 vLLM 設計，Qwen3.8 的 4-bit 測試改在 Linux 上的 llama.cpp 執行。考量市面上筆電、晶片組、量化演算法、供應商與位元率組合極為龐雜，系統性地逐一評測各種量化方案、權重壓縮位元率、第三方重新量化版本與本機環境，已超出我們評測計畫的範疇。雖然筆電使用者在實務上確實能以接近 4-bit 精度執行模型且幾乎不損效能，但我們並不掌握其他精度或方案的數據。

文中所引用的 Mac 價格為截至 2026 年 12 月 21 日的售價。本報告並未外推小型 LLM 的運算需求，因此假設到了 2027 年中，相同的硬體規格依然能順暢執行 400 億參數以下的開源模型。未來若開源權重的算力需求、模型規模改變，或出現更快、記憶體更大的開發者筆電與其他技術突破，都可能讓更強的 AI 能力提早落地於特定硬體與平台。此外，我們測試所用的 48GB M5 Pro 晶片組態同樣有推出售價 2,499 美元的 Mac Mini 版本，但我們並未另行實測該機型。

## 開放資料下載

Epoch AI 同步釋出本分析的三份 CSV 原始資料（均更新至 2026 年 12 月 21 日）：

- [ECI 創紀錄的 400 億參數以下開源權重模型資料（CSV）](https://epoch.ai/data/charts/laptop-open-models-eci-gap/eci_open_weight_under_40b.csv)
- [ECI 創紀錄的所有模型資料（CSV）](https://epoch.ai/data/charts/laptop-open-models-eci-gap/eci_all_models.csv)
- [趨勢線與 90% 信賴區間資料（CSV）](https://epoch.ai/data/charts/laptop-open-models-eci-gap/eci_trend_lines.csv)

<div class="sep">· · ·</div>

## 「11 個月差距」的真正訊號：別被平均數騙了，看懂本機開源模型的甜蜜點與硬天花板

這份 Epoch AI 報告之所以在開發者社群引發熱議，不只是因為「48GB 筆電就能跑去年雲端前沿」很振奮人心，更因為報告裡的細部數據戳破了兩個常見迷思。

第一個迷思是「開源小模型正在追上前沿」。標題裡的「平均落後 11.2 個月」其實是一個把時間攤平後的數字——翻開分析章節就會發現，這道鴻溝並沒有收斂，反而是從 2024 年 1 月的 6.3 個月，一路拉寬到 2026 年 12 月的 16.2 個月（前沿每年多拉開 3.7 個 ECI 分數）。換句話說，筆電端開源模型追趕前沿的相對速度其實正在放慢；之所以開發者體感上覺得「本機模型突然能打了」，是因為前沿能力的絕對基線拉得太高，光是落後一年的水準，加上 38 至 157 tok/s 的生成速度與 256K 上下文，就已經跨過日常寫碼與代理任務的實用門檻。

第二個關鍵洞察藏在單項基準測試的嚴重分化裡。代理式寫碼與 STEM 推理只落後 5 到 7 個月，但 SimpleQA Verified 離線事實記憶卻停留在 2024 年 2 月的水準，落後整整 28.5 個月，而且參數量對數值就解釋了 73% 的得分變異。這給正在設計本機 AI 工作流的工程團隊一個極為務實的架構指引：**別把 30B 等級的本機模型當成離線百科全書，而該把它當成高性價比的推理與執行核心，把所有需要精確事實與領域知識的查詢全面外包給 RAG、本機程式碼索引或外部搜尋工具**。只要系統設計順著這個能力分布走，就能避開小模型最致命的記憶短板，同時吃下免 API 費用、零資料外洩與低延遲的紅利。

最後值得留意的，是開源權重生態背後的「隱性集中化」。2026 年以來能在 400 億參數級距登頂的只剩 Google、阿里巴巴、Thinking Machines 與 Meta 四家，而且這次 MacBook Pro 實測的高速表現高度仰賴特定推論引擎與專屬量化格式（例如 Splash 搭配 QAT、Meta 自家 `muse-inference` 搭配 INT4 QAD）。對打算把本機模型納入長期開發流程的團隊來說，硬體門檻（48GB 統一記憶體已成 256K 長上下文實戰起跳線）與推論堆疊的相容性，將比單純看排行榜分數更能決定實際落地成敗。
