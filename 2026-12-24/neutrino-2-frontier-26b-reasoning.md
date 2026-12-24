---
title: "Neutrino-2：把 26B 前沿推理模型壓進 4.8 GB，在無風扇 MacBook Air 跑出破百 tok/s"
description: "Neutrino-2 把 26.4B 迴圈推理模型壓縮 11 倍至 4.8 GB，保留 98.8% 準確率，無風扇 M5 Air 跑破百 tok/s，131K 上下文僅佔 6.3 GB。"
date: 2026-12-24
author: Fermion Research
layout: post
permalink: /2026-12-24/neutrino-2-frontier-26b-reasoning.html
image: /2026-12-24/og-neutrino-2-frontier-26b-reasoning.png
---

<div class="hero-badge">AI News · 2026-12-24</div>

![](/ai-articles/2026-12-24/og-neutrino-2-frontier-26b-reasoning.png)

**原文連結：** [Neutrino-2: Frontier 26B Reasoning in 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/)

## 摘要

- Fermion Research 正式推出 **Neutrino-2**，將 Thinking Machines Lab 旗下 26.4B 參數的迴圈式推理模型（looped reasoning model）Inkling-2-Mini 壓縮 11 倍至僅 **4.8 GB**（較 19.5 GB 官方釋出版縮小 4 倍），在九項推理、數學、程式設計、工具呼叫與多語基準測試中保留高達 **98.8%** 的官方版準確率（平均 86.97% 對比 88.01%）。
- 針對最容易在低位元量化下產生誤差累積的迴圈架構，Neutrino-2 保留完整推理迴圈，並以 **16.8 分／GB**（MMLU-Pro 與 GPQA-Diamond 平均值除以模型體積）創下開源模型最高智慧密度；在全部 11,689 道評測題中實現 **0 次重複鬼打牆迴圈**，甚至以 4.8 GB 體積在同套評測中以 87.0% 勝過 113.6 GB 的 16-bit Qwen4-35B-A3B（86.4%）。
- 透過從頭打造的 Metal 4、ARM64 NEON 與 CUDA 融合式（fused）sub-2-bit kernel 直接在暫存器內解碼權重，加上僅 131 MB 的客製化 speculative decoding（推測解碼）draft head，Neutrino-2 在無風扇 16 GB Apple M5 MacBook Air 上可達 **102.1 tok/s** 持續吞吐（數學推理 80.5 tok/s、單步峰值 150 tok/s、不掛 draft head 為 44.4 tok/s），純 CPU 模式也能跑出 17.3 tok/s，單張 NVIDIA H100 在 batch 288 下則可達 **2,073 tok/s**。
- 同步推出的 **Fermion-KV** KV-cache 壓縮演算法，讓 Neutrino-2 在 16 GB MacBook Air 上跑滿 **131,072 tokens** 上下文時，總記憶體佔用僅需 **6.3 GB**（compact 模式，KV cache 僅佔 0.85 GB），在 65K 上下文下比未壓縮 FP16 的 prefill 快 1.85 倍、decode 快 1.35 倍；在 H100 vLLM 測試中對 Qwen3-8B 的吞吐量亦比標準 BF16 提升 1.1 至 2.2 倍。
- Fermion 同時開源零相依性的本機代理介面 **Fermion Collider**（Apache-2.0），支援自訂 Python 工具與 MCP 伺服器；Neutrino-2 模型權重則採 **Fermion Community License 1.1** 釋出，研究、教育、個人使用以及年營收與募資皆低於 100 萬美元的新創公司皆可免費使用。

<div class="sep">· · ·</div>

將 26.4B（264 億）參數的迴圈式推理模型壓縮 11 倍至 4.8 GB：在九項基準測試中保留官方釋出版 98.8% 的準確率，在無風扇 16 GB MacBook Air 上跑出超過 100 tok/s，在單張 H100 上達到 2,073 tok/s，並透過 Fermion-KV 以 6.3 GB 記憶體裝下完整的 131K 上下文。

> **圖 1 · 智慧與體積前沿（Intelligence-vs-Size Frontier）**：4.8 GB 的 Neutrino-2 在九項推理、數學、程式設計與工具使用基準測試中的表現。圖表對比 2025 年 12 月至 2026 年 12 月經過驗證的開源權重模型與 sub-2-bit 同級模型之磁碟檔案大小（對數尺度）與準確率（藍色曲線為左上角 Pareto frontier；藍點為 Neutrino-2；琥珀色為官方釋出版；灰色為其他對照模型。*Mistral-Large-3 675B 為非推理模型；BFCL 僅計入相同單輪 function calling 測試結果）。

今天我們發表 **Neutrino-2**：一個僅佔 4.8 GB 的 264 億參數推理模型。它的體積比 16-bit 權重小了 11 倍，小到足以把前沿等級的推理模型放進一台無風扇筆電裡[1]。Neutrino-2 是基於 Thinking Machines Lab 推出的 [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) 所打造。

在不到全精度體積十分之一的大小下，Neutrino-2 在九項基準測試中保留了官方釋出版 98.8% 的準確率。它在 MATH-500 上與官方釋出版打平，在 HumanEval+、BFCL 與 MGSM 上甚至反超官方版，並且在全部 11,689 道評測提示中沒有出現任何一次重複迴圈（repetition loop）。

這讓 Neutrino-2 擁有當今所有開源模型中最高的智慧密度：**每 GB 16.8 分**。以 4.8 GB 的身形，它擊敗了體積高達其 142 倍的開源模型。它在研究所等級的科學與綜合推理上超越 675B 的 Mistral-Large-3（非推理模型）與 119B 的 Mistral-Small-4；在沙盒程式設計與指令遵循上領先 Qwen4-35B；在推理與競賽數學上則勝過 Nemotron-3.5 30B 與 Gemma 4 26B。面對所有 sub-2-bit 釋出模型（Majorana-1、Bonsai 2.5、LookAtMyQuant、Loyal、Unsloth），它在準確率保留率與 Apple Silicon 執行速度上雙雙排名第一。

而且它非常快。在無風扇的 16 GB Apple M5 MacBook Air 上，Neutrino-2 的持續生成速度最高可達 **102.1 tok/s**，單步峰值更衝上 **150 tok/s**。這比 Bonsai 2.5 27B 快了超過 6 倍，比我們在同一台筆電上測試過次快的 25B 以上模型快了將近 4 倍。即使完全關閉 GPU，僅靠 CPU 核心依然能跑出 **17.3 tok/s**，甚至快過跑滿 GPU 的 Bonsai 2.5 27B、Gemma 4 12B 與 Loyal-Puli 30B。就算不掛載 draft head，單純解碼也有 **44.4 tok/s**，仍是我們在同機實測過次快 25B 以上模型的 1.7 倍。搭配我們全新推出的 KV-cache 壓縮技術 **Fermion-KV**，完整的 131,072-token 上下文只要 6.3 GB 記憶體就能裝下。在單張 NVIDIA H100 上，它更能以 **2,073 tok/s** 提供服務。

## 壓縮迴圈架構模型的難題

迴圈式模型（looped models）是最難壓縮的模型類型。網路中的一部分會在每個 token 上反覆執行，因此核心區塊裡只要出現任何量化誤差，就會在自我回饋中不斷放大，並在冗長的推理鏈裡層層疊加。

標準的低位元量化格式同樣不適合這種架構。社群常見的做法往往得把模型大部分退回 4-bit 或 8-bit，結果檔案體積卡在 7 GB 到 9 GB 之間，準確率照樣下滑。Neutrino-2 完整保留了推理迴圈，並把體積壓到 4.8 GB，達成目前所有開源模型中最高的智慧密度。

下表依序比較目前主流開源模型的磁碟體積、MMLU-Pro、GPQA-Diamond、兩項平均分以及智慧密度（每 GB 得分）：

| 模型 | 體積 | MMLU-Pro | GPQA-Diamond | 平均 | 智慧密度（pts/GB） |
| --- | --- | --- | --- | --- | --- |
| **Neutrino-2** | **4.8 GB** | **82.2%** | **78.8%** | **80.5%** | **16.8** |
| LookAtMyQuant v4 | 4.7 GB | 79.2% | 75.0% | 77.1% | 16.3 |
| Majorana-1 | 5.6 GB | 82.0% | 77.8% | 79.9% | 14.3 |
| Gemma 4 12B QAT | 7.0 GB | 77.2% | 78.8% | 78.0% | 11.2 |
| Qwen3.5-4B | 9.3 GB | 79.1% | 76.2% | 77.7% | 8.3 |
| Official release（官方釋出版） | 19.5 GB | 84.1% | 85.6% | 84.8% | 4.3 |
| Nemotron-3.5 30B NVFP4 | 21.6 GB | 81.9% | 75.4% | 78.7% | 3.6 |
| Mistral-Small-4 119B FP8 | 120.9 GB | 78.0% | 71.2% | 74.6% | 0.6 |
| Mistral-Large-3 675B FP8* | 681.5 GB | 80.9% | 64.1% | 72.5% | 0.1 |

*註：Mistral-Large-3 675B FP8 為非推理模型。*

## 九項基準測試：保留官方釋出版 98.8% 準確率

只看困惑度（perplexity）會掩蓋壓縮模型真正的失效方式：推導證明到一半陷入無窮迴圈、工具呼叫產出殘缺的 JSON、程式碼「差一點就能跑」、或者一離開英文表現就崩壞。因此我們直接測試真正重要的任務。我們在完全相同的設定下，讓 Neutrino-2 與 19.5 GB 官方釋出版在九項涵蓋推理、數學、程式設計、指令遵循、工具使用與多語能力的基準測試上正面交鋒[2]。

下表依序呈現 Neutrino-2（4.8 GB）與官方釋出版（19.5 GB）在九項基準測試中的準確率及保留率：

| 基準測試 | Neutrino-2 (4.8 GB) | 官方釋出版 (19.5 GB) | 保留率 |
| --- | --- | --- | --- |
| MATH-500 | **98.40%** | 98.40% | 100.00% |
| GSM8K | 96.36% | 96.44% | 99.92% |
| HumanEval+ | **93.29%** | 92.68% | 100.66% |
| MGSM（11 種語言） | **89.78%** | 89.38% | 100.45% |
| IFEval（strict） | 89.65% | 92.98% | 96.42% |
| MMLU-Pro | 82.20% | 84.05% | 97.80% |
| GPQA-Diamond | 78.79% | 85.61% | 92.03% |
| BFCL | **78.06%** | 76.13% | 102.54% |
| MBPP+ | 76.19% | 76.46% | 99.65% |
| **九項平均** | **86.97%** | **88.01%** | **98.82%** |

在僅有四分之一體積的情況下，Neutrino-2 於 MATH-500 與官方版平手，並在 HumanEval+、BFCL 函式呼叫以及涵蓋 11 種語言的 MGSM 上反超官方版。九項平均保留率達 98.8%，檔案卻比官方釋出版小 4 倍、比 16-bit 權重小 11 倍。

> **圖 2 · 對官方釋出版的還原度（Fidelity to the Official Release）**：4.8 GB Neutrino-2 與 19.5 GB 官方釋出版在全部九項基準測試上的正面對比（平均 86.97% 對比 88.01%，保留率 98.8%）。其中 MATH-500、HumanEval+、MGSM 與 BFCL 四項達平手或超越。

目前沒有任何其他 sub-2-bit 釋出模型能保留更高的準確率。Neutrino-2 以 98.8% 寫下基礎模型準確率保留的新高，而且贏得乾乾淨淨。其他 sub-2-bit 模型要嘛靠禁用特定 token 來硬壓重複迴圈，要嘛在伺服器推論環境裡又把權重解壓回 56 GB 到 112 GB。就連官方 model card 也提醒原模型可能會陷入冗長推理迴圈；但 Neutrino-2 直接從壓縮後的 4.8 GB 權重執行，跑完全部 11,689 道測試題沒有出現任何一次迴圈。

> **圖 3 · Sub-2-Bit 準確率保留排行**：比較各款 sub-2-bit 釋出模型經過驗證的基礎模型基準保留率（排除 top-1 token 一致率與單一基準子集指標）。Neutrino-2 以 4.8 GB 達成 98.8% 居首，領先於相同九項套件測得的 Majorana-1（98.3%）、依其官方 16 項基準回報的 Bonsai 2.5 27B（97.4%），以及同套九項評測的 LookAtMyQuant v4（93.6%）。標註「官方回報」者係採用各廠商自行發布的評測套件。

下表依序列出各款 sub-2-bit 模型的體積與基礎模型準確率保留率：

| 模型 | 體積 | 基礎模型保留率 |
| --- | --- | --- |
| **Neutrino-2** | **4.8 GB** | **98.8%** |
| Majorana-1 | 5.6 GB | 98.3% |
| Bonsai 2.5 27B | 6.0 GB | 97.4%（官方回報） |
| Majorana-1S | 4.9 GB | 96.9%（官方回報） |
| LookAtMyQuant v4 | 4.7 GB | 93.6% |
| Loyal Pack-of-Pups | 11.6 GB | 92.0%（官方回報） |
| Loyal-Puli 30B | 7.0 GB | 85.0%（官方回報） |

這份還原度不只停留在選擇題，而是貫穿各項實務能力面向。原文圖 4 將 Neutrino-2 直接與 19.5 GB 官方版、其他官方推理模型及 sub-2-bit 同級模型並列，對比沙盒 Python 寫碼（HumanEval+、MBPP+）、競賽數學（MATH-500）與嚴格格式指令遵循（IFEval）；圖 5 則彙整 4.8 GB Neutrino-2 相較於磁碟佔用從 14 GB 到 682 GB（體積大 2.8 倍至 142 倍）的較大官方開源權重模型之已驗證準確率領先幅度，所有分數皆直接取自官方 model card 與論文。

### 與 Qwen4-35B-A3B 正面對決

Qwen4-35B-A3B 在 16-bit 下的體積達 113.6 GB：由 35B MoE 骨幹、20B n-gram embedding 以及 2B MTP 模組組成，總計 56.8B 參數。它的大小是 Neutrino-2 的 24 倍，就算壓到 4-bit 也塞不進一台 16 GB 筆電。

我們把官方 16-bit Qwen4-35B-A3B 放進與 Neutrino-2 完全相同的評測框架，使用同一批 11,689 道提示與評分程式碼實測。結果 Neutrino-2 九項平均拿下 **87.0%**，高於 Qwen4 的 **86.4%**。其中 Neutrino-2 在 IFEval 領先 9.7 個百分點、在 MBPP+ 領先 5.6 個百分點，並在 HumanEval+ 與 MATH-500 上皆佔優勢。至於 Qwen4 在這次測試的 GPQA-Diamond 拿到 87.1%，也與 Qwen 官方 model card 公布的 86.9% 相符。

> **圖 5b · 與 Qwen-4 正面對決**：4.8 GB Neutrino-2 與官方 16-bit 113.6 GB Qwen4-35B-A3B 在完全相同的九項基準評測框架（11,689 道提示、相同評分程式碼）下的對等比較。

## 在真實晶片上的實測速度

逐一生成 token 的瓶頸在於記憶體頻寬：每產生一個 token，都必須讓作用中的權重完整流過迴圈的每一次運算。如果推論引擎在運算前把壓縮權重解壓回 16-bit，壓縮帶來的頻寬優勢就會瞬間歸零。我們自行撰寫了 **Metal 4、ARM64 NEON 與 CUDA kernel**，直接把 Neutrino-2 的壓縮權重讀進 GPU 暫存器與 SIMD 通道中解碼，全程不在記憶體裡展開[3]。

在無風扇 16 GB Apple M5 MacBook Air 上，Neutrino-2 搭配 131 MB speculative decoding head 的持續輸出最高可達 **102.1 tok/s**；不掛 draft head 為 **44.4 tok/s**；純 CPU 核心運行也有 **17.3 tok/s**。就算把 GPU 完全關掉，它依然快過吃滿整顆 M5 GPU 的 Bonsai 2.5 27B、Gemma 4 12B 與 Loyal-Puli 30B。掛上 draft head 後，速度比 Bonsai 2.5 27B 快了超過 6 倍，最高更達 Loyal-Puli 30B 的 12 倍。

我們的 Metal 4 kernel 深度仰賴 M5 的 GPU Neural Accelerators，以及 M3 以後世代導入的新式快取架構（Dynamic Caching）。M1 與 M2 Mac 也能跑 Neutrino-2，但速度衰減幅度最大，目前還未能吃滿記憶體頻寬；我們很快就會推出針對 M1 與 M2 的最佳化。

> **圖 6 · 無風扇 16 GB Apple M5 MacBook Air 實測**：在同一台無風扇 16 GB Apple M5 MacBook Air 上實測的單串流解碼吞吐量，所有對照模型皆執行於各自的原生 Metal GPU 執行環境（CPU 佔用率 18–25%，零 `-fa 1` CPU fallback）：AtomicChat 26B 與 Unsloth 26B 使用 llama.cpp 1.2.0 build 13368（`-fa 0` 原生 Metal）；Bonsai 2.5 27B 使用 PrismML 官方 Metal 分支 `prism-b12389`（6.0 GB `PTQ1_0` 為 16.2 tok/s；PrismML 官方預設 7.5 GB `PQ2_0-mtp` 一般模式為 13.5 tok/s、chat MTP 為 10.3–11.5 tok/s）；LookAtMyQuant v4 與 Loyal-Puli 30B 則使用各自的官方 MLX 執行器。

下表依序整理 Neutrino-2 在無風扇 Apple M5 MacBook Air 上各執行模式的實測解碼速度與細節（採用 Fermion Metal 4 `M=1..16` 推測解碼執行環境）：

| 執行模式 | 實測速度 | 詳細數據與備註 |
| --- | --- | --- |
| 結構化輸出推測解碼（`T=0.0`） | **102.1 tok/s**（`τ = 8.28`） | 持續 102.14 tok/s；開啟 32K Fermion-KV 達 98.4–98.9 tok/s；單步峰值 150.0 tok/s |
| 數學推理推測解碼 | **80.5 tok/s** | 數學推理 80.46 tok/s（`τ = 4.97`） |
| 不掛載 draft head | **44.4 tok/s** | 純 GPU 標準解碼 |
| 純 CPU 模式（ARM64 NEON，0% GPU） | **17.3 tok/s**（平均） | 100% 關閉 GPU，仍快過跑滿 GPU 的 Bonsai 2.5、Gemma 4 12B 與 Loyal-Puli |

我們也在 M5 Air 上進行了 5 題現場定性抽測（算術、代數證明、Python 程式碼、嚴格 JSON、停止控制；`T=0.0`、上限 1,024 tokens）：Neutrino-2 拿下 **5/5（0 次迴圈）**，領先 LookAtMyQuant v4（4/5，0 次迴圈）、Unsloth 26B（4/5，0 次迴圈）、AtomicChat 26B（3/5，0 次迴圈）、Loyal-Puli 30B（3/5，1 次迴圈）、Gemma 4 12B（2/5，0 次迴圈）與 Ministral-3 8B（2/5，0 次迴圈）。至於 Liquid LFM2.5 24B Q4 在這台 16 GB Air 上則直接觸發 Metal 記憶體不足（Out-of-Memory）失敗。

### 客製化 131 MB 推測解碼 Draft Head

記憶體頻寬決定了任何模型一次生成一個 token 的速度天花板。為了突破這層限制，我們自行訓練了一個僅 **131 MB**（只佔模型總體積 2.7%）的 speculative decoding head，訓練資料來自超過 **1.65 億個 tokens** 由 Neutrino-2 自身產生的推理、數學、程式碼編輯與工具呼叫軌跡。

Neutrino-2 會在輸出前驗證每一個草擬出來的 token，因此**準確率完全不受影響**。這個 draft head 會直接讀取 Neutrino-2 的內部表徵，再由我們的 Metal 4 管線一次平行驗證最多 16 個 tokens，讓長距離猜測的效益充分發揮。速度因此從不掛 draft head 的 44.4 tok/s，一舉拉升至數學推理的 80.5 tok/s 與持續輸出最高 102.1 tok/s，單步峰值可達 150 tok/s。

在清單、表格與 JSON 等結構化輸出上，Neutrino-2 在同一台 MacBook Air 上最高可跑出 102.1 tok/s；開啟思考的數學題也有 80.5 tok/s。我們目前正著手訓練下一代 draft head，要讓速度再往上推進。

### 原生 Kernel 與企業部署

多數 sub-2-bit 模型在硬碟上看起來很輕巧，一跑起來卻慢如龜速。原因在於通用推論引擎會在每次矩陣乘法前把權重膨脹回 16-bit，或者掉進緩慢的 fallback 路徑，讓壓縮帶來的速度紅利蕩然無存。我們從零打造了適用於 **Apple Metal 4、ARM64 NEON** 以及 **NVIDIA CUDA SM80、SM89 與 SM90** 的融合式（fused）sub-2-bit kernel，直接在 SIMD 通道與 GPU warp 暫存器內即時解碼壓縮權重。

這項工程投入在每一級硬體上都立竿見影。在 MacBook Air 上，Neutrino-2 跑出 44.4 至 102.1 tok/s；關掉 GPU 後，單靠 ARM64 NEON CPU kernel 就有 17.3 tok/s，超越吃滿整個 Metal GPU 的 Bonsai 2.5 27B（16.2 tok/s）、Gemma 4 12B（14.0 tok/s）與 Loyal-Puli 30B（8.6 tok/s）。而在單張 NVIDIA H100 上，batch 288 的服務吞吐量可達 2,073 tok/s。

編譯好的 Metal 4 與 ARM64 NEON 二進位檔今天起就直接內建於 `fermion-research` 套件中，供 Apple Silicon Mac 本機使用；同一道 `pip install -U fermion-research` 指令也能在配備 NVIDIA GPU 的 Linux 環境跑起 Neutrino-2。在公司內部，Fermion 還打造並維運速度明顯更快的專有資料中心與邊緣運算 kernel，包括吞吐量高於公開二進位檔的 Hopper 與 Blackwell 生產級推論堆疊。有意授權內部 kernel 的團隊可[聯繫部署團隊](https://www.fermionresearch.com/deploy/)。

當前沿等級的 26B 推理模型只需 4.8 GB，生產環境的推論經濟帳就會徹底改寫。我們的工程團隊直接與企業合作，針對特定領域對 Neutrino-2 進行客製化後訓練（post-training），並部署於我們的專有 kernel 堆疊上；相較前沿 API 或標準開源權重部署，最高可削減 **90%** 的推論成本，同時大幅加快反應速度。若想為自家工作負載評估客製部署，歡迎[聯繫部署團隊](https://www.fermionresearch.com/deploy/)。

### 單張 NVIDIA H100 跑出 2,073 tok/s

在 `B=288` 批次服務下，單張 NVIDIA H100 80 GB 能以 **2,073 tok/s** 的速度提供 26B 推理服務，總記憶體用量為 **78 GiB**。

> **圖 7 · NVIDIA H100 實測**：4.8 GB Neutrino-2 在單張 H100 80 GB 上以 `B=288` 批次提供服務的吞吐量達 2,073 tok/s，佔用 78 GiB GPU 記憶體。

## 推出 Fermion-KV

壓縮模型權重只解決了一半的問題。只要把整個程式碼庫、一篇長篇論文或一段長時代理工作階段丟進模型，標準的 16-bit KV cache 就會隨著每個 token 不斷膨脹。在 16 GB 筆電上，較大的模型遠在觸及 131K tokens 之前就會先記憶體不足；在資料中心 GPU 上，這也直接卡死了單卡能同時服務的使用者上限。

我們全新推出的 KV-cache 壓縮演算法 **Fermion-KV** 正是為了解決這個痛點，並且今天起直接內建在 Neutrino-2 的執行環境中。在無風扇 16 GB MacBook Air 上，它能把完整的 **131,072-token** 上下文裝進總計 **6.3 GB** 的記憶體裡（balanced 模式為 6.5 GB），替系統保留約 9.7 GB 可用空間，其中 KV cache 本身只佔 **0.85 GB**。在大海撈針測試中，它找出了藏在 10% 到 95% 不同深度的 **6/6** 支針；在 65K 上下文長度下，其 prefill 速度比未壓縮 FP16 快 **1.85 倍**、decode 快 **1.35 倍**。

Fermion-KV 的適用範圍不限於 Neutrino-2。在四個開源模型家族的對照中，它在相同記憶體預算下全面勝過 SealKV。在我們於 H100 上實測的 vLLM 整合環境中，它在 Qwen3-8B 的 **16/16** 組設定下都繳出標準 CUDA-graphed BF16 的 **1.1 倍至 2.2 倍**吞吐量，並在 **32/32** 組端對端實測中全數擊敗批次化的 FlashAttention-3 SealKV[4]。Fermion-KV 即日起在 Collider 與 Neutrino-2 執行環境中上線，所有指令皆支援 `--kv auto | compact | fp16`。我們很快就會對外開放給其他模型使用，首先發布獨立技術報告以及 Hopper CUDA 與 vLLM 支援，緊接著釋出獨立開源版本。

> **圖 8 · 滿載 131K 上下文的 Fermion-KV 記憶體佔用**：在 16 GB MacBook Air 上同時容納模型權重與完整 131,072-token 上下文視窗所需的統一記憶體總量（十進位 GB）。開啟 Fermion-KV 後，Neutrino-2 僅需 6.3 GB（compact）或 6.5 GB（balanced），還剩約 9.5 至 10 GB 空間；相比之下，標準 FP16 KV 會攀升至 9.9 GB，而較大的模型檔案更會突破 12.7 GB 的 Metal 工作集上限，在 131K 時直接發生記憶體不足錯誤。

## Fermion Collider

Neutrino-2 直接整合進 `fermion-research`。只要一行 `pip install -U fermion-research`，就能一次取得本機聊天工具、瀏覽器 Studio、OpenAI 相容伺服器、預編譯 kernel 與 Fermion-KV。我們今天也同步發表 **[Fermion Collider](https://www.fermionresearch.com/products/collider/)**（`collider`）——專為 Neutrino-2 打造、零外部相依性的開源（Apache-2.0）代理介面。

Collider 100% 在你的本機運行：不需要 API key、沒有遙測回傳、不用訂閱費。它把整套技術堆疊的優勢集結起來：BFCL 工具呼叫達 78.1%（高於官方釋出版）、靠 draft head 在無風扇 MacBook Air 跑破 100 tok/s，以及僅用 6.3 GB 記憶體撐起完整 131K 上下文，在 16 GB 筆電上仍留出約 9.7 GB 給其他日常應用程式。

Collider 開箱即附均衡預設值（medium 推理力道、上限 16,384 輸出 tokens 並依力道調整 4,096 tokens 的思考預算、自動思考收斂加上內建的思考迴圈熔斷器，以及依上下文自動切換的 `--kv auto | compact | fp16`；若需深度推理只要傳入 `--effort high`）。由於 Collider 採 Apache-2.0 完全開源且刻意設計為模組化架構，工程團隊可以檢視代理迴圈的每一行程式碼，自由掛載自訂 Python 工具（`--tool-module`）或 MCP 伺服器（`--mcp-config`），直接在上面建構私有的領域專屬代理。

```bash
$ pip install -U fermion-research
$ fermion serve neutrino-2 --kv auto       # 終端機 1：於 :8000 啟動本機 OpenAI API
$ collider                                 # 終端機 2：互動式本機代理（effort=medium）
$ collider "Read the notes in this folder and summarize them"
$ collider --mcp-config ./mcp.json         # 掛載自訂 MCP 工具
```

執行 `pip install -U fermion-research` 會在 Apple Silicon Mac 與 Linux NVIDIA GPU（單張 H100、batch 288 下可達 2,073 tok/s）上同步安裝 `collider` 與 Neutrino-2 執行環境。詳細說明請見 [Collider 文件](https://www.fermionresearch.com/docs/collider/)，或前往 [GitHub 檢視 Apache-2.0 原始碼](https://github.com/fermionresearch/collider)。

## 為什麼 Neutrino-2 是關鍵轉折點

Sub-2-bit 模型並不是今天才出現，但凡是實際試用過的人都知道為什麼過去沒人拿它當主力。你總是得在各種災難裡挑一個吞下去：困難推理題準確率崩盤、推理鏈跑到一半鬼打牆、在真實硬體上解碼龜速、伺服器端一載入就解壓膨脹回 56 GB 或 112 GB，不然就是上下文一拉長就記憶體爆掉當機。

Neutrino-2 是第一個把這些問題一次解決的釋出版本：九項基準保留官方版 98.8% 準確率；11,689 道測試題零重複迴圈；直接從 4.8 GB 壓縮權重在入門款 MacBook Air 跑出 44 到 102 tok/s、單張 H100 衝上 2,073 tok/s；完整 131K 上下文只要 6.3 GB。這是有史以來第一次，體積不到 5 GB 的模型能當你的主力模型，而不只是備用方案。

## 即日起開放使用

透過 `fermion-research`，不到一分鐘就能在 Apple Silicon Mac 或配備 NVIDIA GPU 的 Linux 上於本機啟動 Neutrino-2。它內建務實的預設參數：medium 推理力道、最高 16,384 輸出 tokens、隨力道縮放的思考預算以及內建迴圈熔斷機制；需要深度推理時加上 `--effort high` 即可。

核心執行環境（CLI、Studio UI 與 OpenAI 相容 API）：

```bash
$ pip install -U fermion-research
$ fermion chat neutrino-2                  # 在終端機進行互動式本機推理
$ fermion serve neutrino-2 --kv auto       # 於 :8000 提供 OpenAI API（--kv auto|compact|fp16）
$ fermion studio neutrino-2                # 具備 131K 上下文的本機瀏覽器 Studio UI
```

透過 Python OpenAI SDK 連線至 `localhost:8000`：

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8000/v1",
    api_key="fermion-local",
)
resp = client.chat.completions.create(
    model="neutrino-2",
    messages=[{"role": "user", "content": "Prove infinitely many primes are 4k+3."}],
)
print(resp.choices[0].message.content)
```

模型權重已在 [Hugging Face](https://huggingface.co/FermionResearch/Neutrino-2) 上線，完整規格與基準數據可至 [Neutrino-2 模型頁面](https://www.fermionresearch.com/models/neutrino-2/) 查閱，技術文件位於 [fermionresearch.com/docs](https://www.fermionresearch.com/docs/)。若需針對 Neutrino-2 進行客製化後訓練或授權內部資料中心 kernel，請[聯繫部署團隊](https://www.fermionresearch.com/deploy/)。接下來幾天內，我們還會推出獨立開放的 Fermion-KV 技術發布（含 Hopper CUDA 與 vLLM 支援），隨後再推出主打快速客製後訓練的 **Neutrino-2 Forge**。

### 授權條款

Neutrino-2 權重採 **Fermion Community License 1.1** 釋出；Fermion Collider CLI 則採 **Apache-2.0** 開源授權。下表依序整理 Fermion Community License 1.1 的適用對象與授權條件：

| 使用情境 | 授權條件 |
| --- | --- |
| 研究、教育與個人使用 | 免費 |
| 年營收低於 100 萬美元且募資低於 100 萬美元的公司 | 免費（須註冊一次） |
| 較大規模企業 | 需取得商業授權（[fermionresearch.com/deploy](https://www.fermionresearch.com/deploy/)） |

### 註解與評測方法

1. Neutrino-2 是採用迴圈架構的 26.4B 推理模型。官方釋出版佔用 19.53 GB，16-bit 權重佔用 52.14 GB。Neutrino-2 的標準權重檔大小為 4,795,427,584 bytes（4.80 GB，較官方釋出版小 4.07 倍、較 16-bit 權重小 10.87 倍）。
2. Neutrino-2 與 19.53 GB 官方釋出版皆於完全相同的九項基準測試套件下評測（共 11,689 道提示、思考預算 `B=30,000`、HumanEval+ 與 MBPP+ 採沙盒程式碼執行、IFEval 採 prompt-strict 指標，Neutrino-2 的 prompt-loose 為 92.05%）。官方釋出版平均為 88.01%，對照同套件下的保留率為 Neutrino-2 的 98.8%（86.97%）、Majorana-1 的 98.3%（86.49%）與 LookAtMyQuant v4 的 93.6%（82.37%）。Bonsai 2.5、Majorana-1S 與 Loyal 的保留率皆取自各廠商在自家評測套件回報的數據。其餘外部模型數據均來自 2025 年 12 月至 2026 年 12 月的一手官方 model card 與論文；BFCL 比較僅繪製嚴格同框架下的單輪 function calling 結果。
3. Apple Silicon 數據實測於無風扇 16 GB Apple M5 MacBook Air（10 核心 GPU，建議 Metal 工作集為 12.71 GB），使用真實模型權重與客製化 131 MB speculative decoding head 搭配 `M=1..16` Metal 4 驗證管線（結構化輸出持續解碼 102.1 tok/s、數學推理 80.5 tok/s、單步峰值最高 150 tok/s；不掛 draft head 標準解碼為 44.4 tok/s）。所有對照模型皆於同台機器上執行各自原生 Metal GPU 執行環境（AtomicChat 與 Unsloth 為 `-fa 0` 原生 Metal；Bonsai 2.5 27B 為 PrismML 官方 `prism-b12389` Metal 分支；LookAtMyQuant v4 與 Loyal-Puli 30B 為官方 MLX 執行器）。NVIDIA 服務吞吐量則以原生 CUDA kernel 實測於單張 H100 80 GB、batch 288。
4. Fermion-KV 的多模型品質評測涵蓋 Qwen3-8B、Qwen2.5-7B-Instruct、Llama-3.1-8B-Instruct 與 Mistral-7B-v0.2 的 40 份保留集 16K 文件（平均 KL 散度 0.0021，在 4/4 款模型上皆勝過 SealKV）。M5 Air 65K 正面對照實測 prefill 較 FP16 快 1.85 倍、decode 快 1.35 倍；131K 滿載記憶體採十進位 GB 回報（compact 模式 6.3 GB，為 131K 預設值；balanced 模式 6.5 GB，為 32K 與 65K 預設值）。H100 上於 CUDA-graphed vLLM 實測 Qwen3-8B，在 16/16 組設定下吞吐量為標準 BF16 的 1.1×–2.2×（包含單一排程波次內 1.17×–1.18×），並在 32/32 組端對端對照中勝過批次化 FlashAttention-3 SealKV。

<div class="sep">· · ·</div>

## 數據亮眼背後：看懂 Sub-2-Bit 推理壓縮的真正突破與隱藏門檻

Neutrino-2 之所以在社群引發熱議，關鍵不只是「把 26B 壓到 4.8 GB」這個數字，而是它點出過去低位元量化始終跨不過的三道工程門檻：**迴圈架構的誤差累積、通用推論框架反解壓造成的頻寬浪費，以及長上下文被 KV cache 吃光記憶體的現實**。只要三件事少做一件，小於 5 GB 的推理模型在真實開發流程裡就會淪為玩具。把權重量化、融合式 Metal/CUDA/NEON kernel、專屬 speculative decoding head 與 KV-cache 壓縮打包成同一條垂直整合管線，才是這篇發布真正值得推論工程師借鏡的地方。

不過，拆開亮眼的基準成績單，仍有幾個容易被行銷敘事淡化的前提值得冷靜檢視：

- **高難度科學推理仍最先反映量化折損**：雖然九項平均保留率高達 98.82%，但仔細看 Table 2，GPQA-Diamond 仍從官方版的 85.61% 下滑至 78.79%（掉了 6.82 個百分點，保留率 92.03%），IFEval strict 也下滑了 3.33 個百分點。對需要高度嚴密知識推理或複雜多條件格式約束的任務，sub-2-bit 壓縮並不是零代價；多數分數拉平其實來自 MATH-500、GSM8K 等已接近飽和的基準。
- **「智慧密度（pts/GB）」與跨架構對比的框架效應**：拿開啟 `B=30,000` 思考預算的迴圈推理模型去比對 Mistral-Large-3 675B 等非推理模型，或與不同評測套件上的廠商自報數字並列，視覺上極具衝擊力，但實際上是在用推論階段算力（test-time compute）換取權重體積。當推理鏈拉長時，使用者付出的代價會從記憶體轉移到總生成時間與 token 消耗量；此外，BFCL 只計入單輪 function calling，距離真實多輪、高狀態相依的代理工作負載仍有落差。
- **商業模式的核心在「推論執行環境鎖定」而非純粹開源**：Neutrino-2 採 Fermion Community License 1.1，對年營收或募資超過 100 萬美元的企業設下商業授權門檻；真正開放原始碼（Apache-2.0）的是外層代理工具 Collider，而最快、最具資料中心成本優勢的 Hopper/Blackwell kernel 則完全閉源專有，連公開釋出的 Metal/NEON 也是預編譯二進位檔。這種「社區權重＋開源外殼＋專有高速 kernel」的策略相當務實，但企業團隊在導入前必須先盤點供應商鎖定風險與跨硬體（尤其是尚未最佳化的 M1/M2 與其他 GPU）的遷移成本。

對正在打造本機或私有部署代理系統的開發者來說，Neutrino-2 與 Fermion-KV 釋放了一個明確訊號：端側 AI 的瓶頸已經從「能不能把模型塞進記憶體」，正式轉向「能不能在 16 GB 筆電上同時撐住長上下文、工具呼叫與可接受的互動延遲」。如果後續獨立開源的 Fermion-KV 能在 vLLM 與主流開源模型上重現文中的記憶體與吞吐表現，這項 KV 壓縮技術對整個產業的長遠影響，很可能會比 Neutrino-2 單一壓縮權重本身還要更大。
