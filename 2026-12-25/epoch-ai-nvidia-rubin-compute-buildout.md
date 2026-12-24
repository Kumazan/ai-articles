---
title: "Nvidia Rubin 能加速 AI 算力擴張嗎？Epoch AI 拆解銷量、規格與實測落差"
description: "Epoch AI 估算 Nvidia 上季售出約 20 萬顆 Rubin GPU，帳面 FP8 算力相當於 3.5 顆 GB300，但受限記憶體頻寬，推論性價比僅增約 20%，實測成熟度將決定明年算力成長是 2 倍還是 3.5 倍。"
date: 2026-12-25
author: Josh You（Epoch AI）
layout: post
permalink: /2026-12-25/epoch-ai-nvidia-rubin-compute-buildout.html
image: /2026-12-25/og-epoch-ai-nvidia-rubin-compute-buildout.png
---

<div class="hero-badge">Epoch AI · 2026-12-25</div>

![](/ai-articles/2026-12-25/og-epoch-ai-nvidia-rubin-compute-buildout.png)

**原文連結：** [Will Nvidia’s Rubin accelerate the AI compute buildout?](https://epoch.ai/latest/nvidia-rubin-ai-compute-buildout)

## 摘要

- **首季出貨即達 20 萬顆規模**：Epoch AI 依據 Nvidia 2027 財年第三季（截至 2026 年 10 月 25 日）揭露的近 200 億美元 Vera Rubin 平台營收，扣除約 20% 網路營收並以每顆約 7.5 萬美元算力營收回推，估算單季已售出約 20 萬顆（中位數 21 萬顆，信賴區間 17 萬至 24 萬顆）Rubin GPU，相當於近 180 萬顆 H100 等效算力（H100e），推升單季總出貨至約 570 萬 H100e（季增近 40%）。
- **帳面 FP8 算力延續倍增曲線**：以 8-bit（FP8）規格衡量，單顆 Rubin 峰值算力達 17.5 PFLOP/s，相當於 3.5 顆 Blackwell GB300 或 8.8 顆 Hopper H100；換算整櫃系統成本與功耗後，Rubin NVL72 的 FP8 算力性價比為 GB200／GB300 的 1.7 至 1.9 倍，每瓦 FP8 算力更超過 GB300 的兩倍。
- **記憶體容量原地踏步，推論性價比增幅收斂**：Rubin 單卡 HBM 容量與 GB300 同為 288 GB（僅比 H100 多 3.6 倍），頻寬則提升至 19.2 TB/s（為 GB300 的 2.4 倍、H100 的近 6 倍）；納入每櫃約 700 萬美元的系統定價後，單位美元記憶體容量反而低於 GB300（3.0 TB 對比 5.4 TB），在 Epoch AI 的推論效能指標（IPI）下，每美元推論效能僅比 Blackwell 多約 20%。
- **早期實測顯著低於帳面倍率**：在 Nvidia 自家 MLPerf 的 DeepSeek-V3 FP8 預訓練基準中，Rubin 單卡效能僅為 GB300 的 2 倍（其他模型與工作負載甚至低至 1.4 倍）；但在 SemiAnalysis 的 InferenceX 代理式推論測試中，以每秒每用戶 75 至 100 token 服務 DeepSeek-V4 Pro 時，單卡吞吐可達 GB300 的 2.2 至 4.8 倍，且互動速度要求越高優勢越明顯。
- **2027 年算力成長落在 2 倍或 3.5 倍的關鍵分岔**：假設 Nvidia 2027 年營收成長如財測達 75%，正好抵銷 Rubin 相對 Blackwell 的漲幅，意味晶片總出貨顆數大致持平；屆時單顆 Rubin 實戰等效於 2 顆或 3.5 顆 GB300，將直接決定明年截至 7 月季度的算力出貨是從 400 萬 H100e 成長至 800 萬（維持近年 2.1 至 2.2 倍趨勢），還是躍升至 1,400 萬 H100e。
- **軟體堆疊成熟度與競爭格局仍是變數**：歷史經驗顯示新架構訓練效能會隨軟體最佳化大幅攀升（H100 在 2024 年間提升 34% 至 57%），因此 Rubin 未來仍有機會靠攏帳面倍率；不過文中也提醒，主要對手 Broadcom 的成長速度看來更快，Nvidia 市占未必長期不變。

<div class="sep">· · ·</div>

Nvidia 已於今年 8 月開始銷售最新一代旗艦 AI 晶片——Rubin GPU<sup>[1]</sup>。Rubin 接棒先前分別於 2024 年底與 2022 年推出的 Blackwell 與 Hopper 世代<sup>[2]</sup>。這款新晶片有望帶動 AI 運算容量更快速地成長，但實際增幅有多大，取決於它的理論規格究竟有多少能轉化為實務上的效能提升。

AI 晶片長期以來進步神速，隨著晶片商推陳出新，每隔兩年[成本效益](https://epoch.ai/data-insights/chip-performance-per-dollar)與[能源效率](https://epoch.ai/data-insights/ml-hardware-energy-efficiency)大致都會雙雙翻倍<sup>[3]</sup>。Nvidia 是全球最大的 AI 晶片供應商，掌握[全球市場](https://epoch.ai/data/ai-chip-sales)過半的營收與總算力份額。因此，Nvidia 每一次世代交替都是整個 AI 產業的里程碑，會直接牽動業界訓練與運行次世代 AI 模型的能力。

若以我們預設的算力指標（帳面 8-bit 運算效能）來評估，Rubin 的效能與效率提升與 Nvidia 過往幾個世代相當，延續了歷史成長軌跡。以 FP8 浮點運算計算，一顆 Rubin 相當於 3.5 顆 GB300，或是 8.8 顆 H100 GPU。Rubin 量產爬坡的第一季，就已大幅推升 Nvidia 以 FP8 H100 等效算力（H100e）計價的單季出貨容量；未來一年內，Rubin 很可能會讓這項指標出現強勁成長（例如超過 3 倍）。

然而，Rubin 相對前代晶片的優勢，在原始運算效能上遠大於在記憶體容量與頻寬上的領先。我們同時納入[算力與記憶體](https://epoch.ai/publications/inference-performance-index)考量的推論效能指標（Inference Performance Index，IPI）顯示，Rubin 相對 Blackwell 的優勢其實溫和許多（每美元效能僅高出約 20%）。截至目前為止，Rubin 在至少部分真實基準測試中的表現，相較 Blackwell 仍低於帳面規格；隨著平台逐步成熟，Rubin 能否真正兌現帳面水準仍有待觀察。若表現不如預期，未來一年算力出貨的實際增幅可能更接近 2 倍，與前一年大致持平。

在這篇更新報告中，我們將說明如何估算 Nvidia 迄今售出的 Rubin GPU 數量、比較它與歷代晶片的規格與實測表現，並進一步探討這對 AI 運算容量成長的意涵。

## 估算 Rubin 的實際銷量

如需更多資料與方法論細節，請參閱我們的 [AI Chip Sales explorer](https://epoch.ai/data/ai-chip-sales?view=graph&tab=h100_equivalents&designerSelect=nvidia)，以及專門針對 [Rubin 的方法論章節](https://epoch.ai/data/ai-chip-sales-documentation/methodology#rubin)。

我們估算 Nvidia 在截至 2026 年 10 月 25 日的財季中，約售出 20 萬顆 Rubin GPU（中位數為 21 萬顆，信賴區間為 17 萬至 24 萬顆）<sup>[4]</sup>。若以 8-bit（FP8）浮點運算能力換算，20 萬顆 Rubin 相當於將近 180 萬顆 Hopper H100 GPU（簡稱 H100e），亦即 Nvidia 在 2022 至 2023 年間的旗艦 GPU。整體而言，我們認為 Nvidia 上一季共出貨約 570 萬 H100e（原文圖表呈現自 2022 年 1 月至 2026 年 10 月按 Ampere、Hopper、Blackwell、Rubin 世代區分的單季出貨量，該季總量升至約 570 萬 H100e，其中 Rubin 占約 180 萬 H100e），較前一季成長近 40%。由於 Nvidia 主要出貨對象是中介商，而非最終部署硬體的 AI 公司或雲端業者，因此在 10 月 25 日當下，實際已交到終端客戶手中的 Rubin 數量，會明顯低於該季售出的 20 萬顆<sup>[5]</sup>。

由於 Nvidia 並未公開 Rubin GPU 的實際出貨顆數，我們根據其財報營收數據與 Rubin 售價估算來回推出貨量。Nvidia 揭露，上一財季 Vera Rubin 平台貢獻了近 [200 億美元](https://s201.q4cdn.com/141608511/files/doc_financials/2027/Q327/NVDA-F3Q27-Quarterly-Presentation.pdf)營收<sup>[6],[7]</sup>。這 200 億美元屬於系統層級營收，因此不能直接用 200 億美元除以單顆晶片價格來估算顆數。

為了估算實際晶片數量，我們首先依照 Nvidia 整體資料中心業務的營收結構，假設 Rubin 營收中有 20% 來自網路設備（networking），剩下 160 億美元則屬於非網路的 Rubin 營收，也就是 Nvidia 財報所稱的「運算（compute）」營收。多數 Rubin GPU 預期是以每櫃 72 顆 GPU 的 NVL72 機櫃形式出貨<sup>[8]</sup>。[分析師估算](https://epoch.ai/data/ai-chip-sales-documentation/methodology#rubin)，一套 Rubin NVL72 機櫃對客戶的報價約為 750 萬至 780 萬美元，平均每顆 GPU 超過 10 萬美元（不過這對多數買家而言[高估了實際成本](https://x.com/SemiAnalysis_/status/2057878550049370340)），而 GPU 晶片本身的價格為 5.5 萬美元。在扣除網路設備成本、大型買家（就採購量而言占 Nvidia 客戶大宗）可能享有的折扣，以及部分非由 Nvidia 銷售的零組件後，我們推估 Nvidia 每顆 Rubin GPU 可認列的運算營收約為 7.5 萬美元（合理區間介於 6.5 萬至 8.65 萬美元之間）<sup>[9]</sup>。將 160 億美元的 Rubin 相關運算營收除以 7.5 萬美元，即可得出約 21 萬顆 Rubin GPU 的出貨量。

考量到 Rubin 目前仍處於量產爬坡初期，上季單一平台就售出逼近 200 萬 H100e 的算力規模相當驚人：Vera Rubin 平台的 200 億美元營收，目前還不到 Nvidia 整體資料中心營收的 20%。隨著 Rubin 在接下來幾季逐步取代 Blackwell 成為主力平台，加上 Nvidia 整體營收持續擴張，Rubin 的銷售量很可能再成長至少五倍。這意味著 Nvidia 很快就會進入單季出貨突破 1,000 萬 H100e 的時代。

## Rubin 與 Nvidia 歷代 AI 晶片相比表現如何？

Rubin 相較於前幾代 Nvidia 晶片是一次重大躍進；在多項核心指標上，一顆 Rubin 的效能就足以抵過數顆 Blackwell GPU。但歸根究柢，真正關鍵的衡量標準不是單顆晶片有多強，而是相對於採購成本與電力投入，它能換回多少效能。為了將 Rubin 與舊世代 Nvidia 晶片做比較，我們從兩個問題切入：

- 在關鍵算力與記憶體指標上，需要幾顆 Blackwell 或 Hopper GPU 才能匹敵一顆 Rubin 的能力？
- 相較於這些舊晶片，Rubin 每花一美元或每耗一瓦電力，能多產出多少算力與記憶體資源？

### 算力（Compute）

從帳面規格來看，單顆 Rubin GPU 每秒可執行的運算次數遠超前幾代 Nvidia 晶片。不過，晶片的峰值每秒運算次數取決於所使用的數值格式（numerical format），也就是 GPU 在計算過程中以多高的精確度表示數字。位元數越低的格式通常算得越快，但精確度也越低。

在當今前沿 AI 模型訓練最常用的 FP8 精度下<sup>[10]</sup>，Rubin 的峰值規格高達 17.5 PFLOP/s（每秒 17.5 千兆次浮點運算），是 Blackwell GB300 的 3.5 倍、H100 的約 8.8 倍<sup>[11]</sup>。在前述出貨量估算中，我們便是以 FP8 規格將每顆 Rubin 折算為 8.8 H100e。然而，換成其他數值格式時，Rubin 的領先幅度就會縮小：在 4-bit（FP4）精度下（常見於推論，且正逐漸變得可用於[訓練](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/)），Rubin 僅領先 GB300 約 2.3 倍；在 16-bit 精度下，更只領先 1.6 倍<sup>[12]</sup>。

想整合不同數值格式的效能表現，常見做法是採用美國出口管制所使用的指標——總處理效能（Total Processing Performance，TPP）<sup>[註]</sup>。TPP 的算式是將晶片每秒運算次數乘以該數值格式的位元精度，再取所有格式中的最高值。依此標準衡量，Rubin 相對 GB300 的優勢縮減為 2.3 倍，不如單看 FP8 原始算力那麼懸殊，但仍相當於 8.8 顆 H100<sup>[13]</sup>。

（註：關於 FP4、FP8 與 TPP 跨世代衡量的討論，可參見 [IFP 報告附錄](https://ifp.org/should-the-us-sell-hopper-chips-to-china/#appendix-3-on-measuring-performance-across-generations-of-chips-fp4-vs-fp8-flop-s-vs-tpp)。）

下表整理原文圖表與註腳中，依 H100、GB200、GB300 與 Rubin 順序對照的單卡算力、TPP 與記憶體規格：

| 單卡規格指標 | H100 | GB200 | GB300 | Rubin |
| --- | --- | --- | --- | --- |
| 8-bit（FP8）峰值算力（PFLOP/s） | 1.979 | 5 | 5 | 17.5 |
| 4-bit（FP4）峰值算力（PFLOP/s） | — | 10* | 15 | 35 |
| 最大 TPP（PFLOP/s × bits） | 15.8 | 40 | 60 | 140 |
| HBM 記憶體容量（GB） | 80 | 186 | 288 | 288 |
| HBM 記憶體頻寬（TB/s） | ~3.4 | 8 | 8 | 19.2 |

*註：H100 16-bit 為 0.989 PFLOP/s；GB200 在 4-bit、8-bit、16-bit 下 TPP 均為 40 PFLOP/s × bits（換算 4-bit 為 10 PFLOP/s）。數據彙整自原文圖表說明與註腳 13。*

### 記憶體容量與頻寬

每秒運算次數固然重要，因為運算畢竟是晶片的核心職責；但 AI 晶片的記憶體容量與頻寬，對於儲存與搬運模型參數等資料同樣至關重要<sup>[14]</sup>。在實務上，許多 AI 工作負載屬於[記憶體受限（memory-bound）](https://epoch.ai/publications/inference-performance-index)而非算力受限（compute-bound），代表實際效能更多受制於資料存取速度，而不是晶片理論上能算多快。

在這方面，Rubin 的進步就溫和許多。它的高頻寬記憶體（HBM）容量與 GB300 同為 288 GB，僅為 H100 的 3.6 倍；不過在記憶體頻寬上，Rubin 達到 19.2 TB/s，是 GB300 的 2.4 倍，接近 H100 的 6 倍。

### 能源效率與性價比

綜合上述規格，升級至 Rubin 對性價比與能源效率會帶來多大改變？為了更真實反映實際部署的總體成本，我們採用各世代常見機櫃級系統的售價與功耗，而非單看單顆 GPU 的價格與瓦數<sup>[15]</sup>。

以算力性價比來看，Rubin NVL72 約為 Blackwell GB200 的 1.7 倍、GB300 的 1.9 倍<sup>[16]</sup>。而在能源效率方面，若以每瓦 FP8 算力計算，Rubin 是 GB300 的兩倍以上。

下表依 H100（DGX 8×H100）、GB200 NVL72、GB300 NVL72 與 Rubin NVL72 順序，整理原文圖表與註腳中的系統成本、功耗、算力效率與記憶體效率對比：

| 系統層級成本與效率指標 | H100 | GB200 | GB300 | Rubin |
| --- | --- | --- | --- | --- |
| 估算系統售價（單卡均攤） | $270K（$34K/卡） | $3.35M（$46.5K/卡） | $3.85M（$53.5K/卡） | $7.0M（$97K/卡） |
| 機櫃功耗（單卡均攤） | 10.2 kW（1,275 W） | 132 kW（1,830 W） | 140 kW（1,940 W） | 187 kW（2,597 W） |
| 每百萬美元 FP8 算力（PFLOP/s） | ~59 | 107 | 94 | 180 |
| 每百萬瓦 FP8 算力（PFLOP/s） | ~1,550 | 2,700 | 2,600 | 6,700 |
| 每百萬美元 HBM 容量（TB） | 2.4 | 4.0 | 5.4 | 3.0 |
| 每百萬美元 HBM 頻寬（TB/s） | 99 | 172 | 150 | 197 |
| 每百萬瓦 HBM 容量（TB） | 63 | 101 | 148 | 111 |
| 每百萬瓦 HBM 頻寬（TB/s） | ~2,600 | 4,400 | 4,100 | 7,400 |

*註：機櫃功耗僅計入機櫃本體，不含資料中心層級的 IT 與廠務設施額外耗電。數據彙整自原文圖表說明與註腳 15。*

單看 FP8 規格，Rubin 的性價比與能源效率相較 Blackwell 大致雙雙翻倍，與 Nvidia 過去數代產品的演進節奏一致，顯示 AI 晶片效能的進步並未放緩。然而，由於 Rubin 在記憶體容量與頻寬的增幅小於純算力增幅，改以記憶體指標來檢視時，它的性價比與能效優勢就沒那麼亮眼：單位美元與單位瓦數所換得的記憶體容量雙雙不增反減，而頻寬優勢也比純算力溫和得多。

## Rubin 在實戰中的真實表現

在我們預設的算力指標（帳面 8-bit 運算效能）下，一顆 Rubin 相當於 3.5 顆 GB300 與 8.8 顆 H100 GPU。但這組倍率會隨數值格式不同、以及究竟看重算力還是記憶體而劇烈變動。那麼在實戰中，一顆 Rubin 真的能抵這麼多顆舊世代 GPU 嗎？以下我們從真實基準測試，以及更精細的訓練與推論模型來檢視 Rubin 的表現。

在訓練端，Nvidia 自家公布的 MLPerf [基準測試結果](https://developer.nvidia.com/blog/?p=125323)顯示，以 FP8 精度預訓練 DeepSeek-V3 時，Rubin 的單卡效能僅比 GB300 高出 2 倍<sup>[17]</sup>；在其他模型與工作負載類型上，Rubin 相對 GB300 的領先幅度甚至滑落至僅剩 1.4 倍<sup>[18]</sup>。雖然這些實測遠低於理論上相對 GB300 的 3.5 倍優勢，但早期基準測試往往會低估新晶片的最終潛力。新世代晶片的訓練效能通常會隨軟體堆疊成熟而持續改善——例如 SemiAnalysis 就曾發現，H100 的訓練效能在 2024 年一整年間提升了 [34% 至 57%](https://newsletter.semianalysis.com/p/h100-vs-gb200-nvl72-training-benchmarks)。因此，理論上的 3.5 倍或許略顯樂觀，但等平台成熟之後，仍有可能成為合理近似值。

在 [SemiAnalysis](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-agentic-inference) 的代理式推論基準（[InferenceX](https://inferencex.semianalysis.com/infx/inference)）中，Rubin 則大幅甩開 GB300：在服務 DeepSeek-V4 Pro 且維持每秒每用戶 75 至 100 token 的速度時，單卡產出的 token 數可達 GB300 的 2.2 至 4.8 倍，而且在更高的輸出速度下，Rubin 的領先幅度還會進一步拉大<sup>[19]</sup>。由於 Rubin 相對 Blackwell 的吞吐量優勢會隨 token 互動速度（interactivity）劇烈變化<sup>[20]</sup>，這組數據解讀起來並不容易——合適的倍率在某種程度上取決於使用者有多重視更快的回應速度。拿單一「標準」的每用戶輸出速度來評比未必公平，因為 Blackwell 與 Rubin 各自在經濟上最划算的服務速度點可能根本不同<sup>[21]</sup>。

另一方面，Epoch 自家建構的[推論效能指標（Inference Performance Index，IPI）](https://epoch.ai/publications/inference-performance-index)——依據 FLOP/s 與記憶體規格來建立晶片在代理式推論場景的效能模型——評估一顆 Rubin 約相當於 2.2 顆 GB300，這比 InferenceX 測出的領先幅度溫和許多<sup>[22],[23]</sup>。若再代入前述系統層級售價估算，Rubin 每美元僅比 GB300 多提供約 20% 的 IPI 效能<sup>[24]</sup>。

綜合以上證據來看，在大多數實務用途中，一顆 Rubin 大致可抵超過兩顆 GB300，而將它視同 3.5 顆 GB300 雖然偏樂觀，但也並非毫無可能。目前訓練基準僅呈現相對 GB300 約 2 倍的增幅，但隨著軟體調校成熟，後續表現預期會向上爬升；我們的 IPI 模型對 Rubin 推論優勢給出較保守的 2.2 倍估算，但 InferenceX 普遍測出更顯著的領先。即便 Rubin 最終在推論端的相對表現不如訓練端，訓練端的顯著優勢仍會為它的整體價值提供重要支撐。

## 這對 Nvidia 整體算力出貨意味著什麼？

我們究竟賦予 Rubin 多高的「有效算力」倍率，會直接牽動未來一年 Nvidia 有效算力出貨的成長速度。我們針對截至 2027 年 7 月的財季，與一年前同期（當時 Nvidia [主要銷售](https://epoch.ai/data/ai-chip-sales?view=graph&tab=h100_equivalents&cumulative=false&designerSelect=nvidia) Blackwell GPU，估計單季出貨約 400 萬 H100e）比較，模擬了兩種算力出貨情境<sup>[25]</sup>：

下表依比較基準（2026 年 7 月財季）與 2027 年 7 月財季的兩種情境，列出原文圖表推估的 Nvidia 單季 AI 算力出貨規模：

| 情境與期間 | 單顆 Rubin 換算倍率 | 預估單季算力出貨（H100e） | 較 2026 年同期成長幅度 |
| --- | --- | --- | --- |
| 2026 年 7 月財季（以 Blackwell 為主） | — | 400 萬 | 基準 |
| 2027 年 7 月財季（保守情境） | 1 Rubin = 2 GB300（5 H100e） | 800 萬 | 約 2.0× |
| 2027 年 7 月財季（帳面 FP8 預設情境） | 1 Rubin = 3.5 GB300（8.8 H100e） | 1,400 萬 | 約 3.5× |

兩種情境皆假設 Nvidia 2027 年營收成長 75%（符合該公司[近期財測](https://finance.yahoo.com/technology/ai/articles/nvidia-raises-fiscal-2028-growth-111523249.html)），且屆時銷售的 AI 晶片全數為現行版 Rubin，而非可能於 2027 年開始出貨的中期升級版 Rubin Ultra<sup>[26]</sup>。在較悲觀（就效能提升幅度而言）的情境下，一顆 Rubin 僅折算為 2 顆 GB300（5 H100e），而非預設的 3.5 顆 GB300（8.8 H100e）<sup>[27]</sup>。這個 2 倍倍率是為了示意而選定，靈感源自前述較保守的基準與模型結果（如 MLPerf 訓練測試與 IPI），並非對應單一特定指標。

關鍵在於，Nvidia 預估的 75% 營收成長，幾乎正好被 Rubin 相較 Blackwell 的漲價幅度抵銷——換句話說，Nvidia 明年實際出貨的 AI 晶片「總顆數」將大致與今年持平。因此，一顆 Rubin 實戰究竟等於 2 顆還是 3.5 顆 Blackwell，直接決定了 Nvidia 未來一年的有效算力出貨究竟是成長 2 倍還是 3.5 倍。

作為對照，我們先前[建模型估算](https://epoch.ai/data-insights/ai-computing-capacity-additions-doubling)，2026 年第二季 Nvidia 的 8-bit 算力出貨年增約 2.1 倍（全市場整體算力出貨則年增約 2.2 倍）。若採帳面 FP8 規格計算，Rubin 將在明年為 Nvidia 的算力出貨增速帶來一次顯著跳升；但若落入較悲觀的實測倍率，成長步調則會與近年既有趨勢一致。考量 Nvidia 在 AI 晶片市場掌握龐大市占，它的算力出貨增速，仍是衡量整個 AI 產業可用總算力擴張速度的重要風向球<sup>[28]</sup>。

## 原文註腳與方法補充

1. 根據 Nvidia 於 8 月 26 日提交的[監管申報文件](https://s201.q4cdn.com/141608511/files/doc_financials/2027/NVDA-2027-Q2-10Q-Final-including-exhibits.pdf)，Rubin 的「量產出貨（production shipments）」於 2027 財年第三季（始於 2026 年 7 月 27 日）展開，因此 Nvidia 至少在 8 月或 7 月底便已開始大規模銷售 Rubin；在此之前亦已有部分驗證與展示系統[交付](https://wccftech.com/worlds-top-cloud-providers-now-getting-worlds-fastest-ai-platform-nvidia-vera-rubin/amp/)。
2. Nvidia 官方稱這款晶片為 [「Rubin GPUs」](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) 而未賦予特定型號編號，但不少第三方稱其為「R200」或「VR200」。
3. Nvidia 慣例上每兩年推出一次主力 AI GPU 世代交替，中間穿插一次幅度較溫和的中期升級。Hopper 於 2022 年底由 H100 打頭陣，隨後推出的 H200 記憶體容量較 H100 增加 76%，但 FLOP/s 算力維持不變；Blackwell 由 B200／GB200 首發，2025 年推出的中期升級版 B300／GB300 記憶體增加 50% 並強化 4-bit 效能。Nvidia 規劃中的 Rubin 中期升級版名為 Rubin Ultra，詳細規格目前尚未確認。
4. 本文全程採用 Nvidia 財季，以便用最新資料討論 Nvidia 自身趨勢。Epoch AI 的 [AI Chip Sales explorer](https://epoch.ai/data/ai-chip-sales?view=graph&tab=h100_equivalents&designerSelect=nvidia&cumulative=false) 則採日曆季，因此這批出貨量會橫跨 2026 年日曆第三季與第四季。
5. 晶片銷量估算依據 Nvidia 營收推算；Nvidia 是在產品[實際交付給買方](https://www.investopedia.com/terms/r/revenuerecognition.asp)時認列營收，而非收到貨款時。不過這裡的「買方」是直接採購商，通常是伺服器組裝廠等經銷或中介商，再由其將整機售予 Microsoft 等超大規模雲端業者或終端買家。儘管如此，早在 10 月前已有部分 Rubin 系統交付並投入運作——CoreWeave 在 [9 月便已將 Rubin NVL72 機櫃上線](https://coreweave.com/news/coreweave-delivers-nvidia-vera-rubin-nvl72-performance-at-production-scale-starting-with-cognition)並開放給客戶（率先由 Cognition 採用）。
6. 名詞釐清：「Nvidia Vera Rubin」（以[天文學家 Vera Rubin](https://en.wikipedia.org/wiki/Vera_Rubin) 命名）指整體技術平台，涵蓋 Rubin GPU、Vera CPU，以及伺服器與系統層級設計與元件（特別是 [Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) 伺服器）。
7. 針對部分季度與晶片的組合，Nvidia 揭露程度不如這次明確，因此需要額外估算。
8. 例如，黃仁勳（Jensen Huang）在 Nvidia 8 月的[財報電話會議](https://www.fool.com/earnings/call-transcripts/2026/08/31/nvidia-nvda-q2-2027-earnings-call-transcript/?referring_guid=8b7ef6ef-97cc-4c12-9ed0-b9e2a30a57d3)中預測，「全球絕大多數資料中心」都將建構在 Rubin NVL72 之上。
9. Nvidia 從每座機櫃認列的營收略低於終端客戶（如雲端與 AI 公司）實際支付的價格，因為客戶是向伺服器廠採購、伺服器廠會收取微幅利潤，且部分零組件可能由伺服器廠或客戶向 Nvidia 以外的供應商採購。
10. 不過 Thinking Machines 已展示過（部分）[4-bit 訓練](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/)。
11. [Blackwell](https://www.nvidia.com/en-us/data-center/gb300-nvl72/) 與 [Rubin](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) 的單顆 GPU 規格，是以 NVL72 整櫃規格除以每櫃 72 顆 GPU 得出。
12. 根據 [SemiAnalysis](https://newsletter.semianalysis.com/p/vera-rubin-extreme-co-design-an-evolution?open=false#%C2%A7rubin) 的分析，Nvidia 在設計 Rubin 時刻意優先強化 FP4 與 FP8 效能而非 16-bit 效能，預期多數訓練與推論都將轉向更低位元的數值格式（這也是長期的歷史[趨勢](https://epoch.ai/data-insights/training-precision)）。
13. H100 在 16-bit 可達 0.989 PFLOP/s、8-bit 可達 1.979 PFLOP/s，TPP 為 15.8 PFLOP/s × bits。GB300 在 4-bit 可達 15 PFLOP/s，TPP 為 60 PFLOP/s × bits；其 8-bit 與 16-bit 換算出的 TPP 較低，均為 40 PFLOP/s × bits。Blackwell 世代較早期的 GB200 在 4-bit、8-bit 與 16-bit 下的 TPP 都是 40 PFLOP/s × bits，因此 Rubin 在 TPP 上相對 GB200 的優勢，與在 8-bit FLOP/s 上相對 GB200／GB300 的優勢一樣，都是 3.5 倍。
14. 記憶體容量與記憶體頻寬都取決於 AI 晶片上的高頻寬記憶體（HBM）。容量用來存放模型權重、啟動值（activations）——當整個模型能塞進單台伺服器時，訓練與推論都會更有效率——以及推論階段的 KV cache；頻寬則決定這些資料能以多快速度傳輸。容量與頻寬的最佳比例因工作負載而異，且可能隨時間演變：近年來頻寬相對於容量的比重正在[持續拉高](https://newsletter.semianalysis.com/p/long-live-the-short-king-why-4-hi)，一方面出於技術考量，另一方面則是因為記憶體晶圓漲價與供應吃緊，使得堆高容量成本高昂。
15. 系統售價均採用上市初期的整套系統估價：2023 年 DGX 8×H100 伺服器為 [27 萬美元](https://epoch.ai/data/ai-chip-sales-documentation/methodology)（單卡 3.4 萬美元）；72 卡 GB200 NVL72 機櫃採用 [SemiAnalysis 估算的 320 萬至 350 萬美元](https://epoch.ai/data/ai-chip-sales-documentation/methodology)中點 335 萬美元（單卡 4.65 萬美元）；GB300 NVL72 依據[報導的 370 萬至 400 萬美元](https://www.datacenterdynamics.com/en/news/apple-to-spend-1bn-on-nvidia-gb300-nvl72-systems-report/)取 385 萬美元（單卡 5.35 萬美元）；Rubin NVL72 則根據分析師[估算](https://epoch.ai/data/ai-chip-sales-documentation/methodology#rubin)並針對大客戶折扣粗略下修為 700 萬美元（單卡 9.7 萬美元）。功耗數據採用：8×H100 為 [10.2 kW](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html)（單卡 1,275 W）、GB200 NVL72 為 [132 kW](https://www.hpe.com/psnow/doc/a50009224enw.html?jumpid=in_pdp-psnow-qs)（單卡 1,830 W）、GB300 NVL72 為 [140 kW](https://www.trendforce.com/presscenter/news/20250318-12522.html)（單卡 1,940 W）、Rubin NVL72 為 [187 kW](https://dam-cdn.nvd.orangelogic.com/AssetLink/56p68o47y6f1yucpubl0ump1c0aif422.pdf)（單卡 2,597 W）。上述數字僅含機櫃本身功耗，未計入資料中心層級的[額外 IT 與廠務設施耗電](https://epoch.ai/data-insights/gpus-power-usage-in-ai-data-centers)。
16. GB300 的 FP8 FLOP/s 與 GB200 相同，但因配備更大容量記憶體而定價較高，因此單純以 FLOP 為基準比較時，數據上會略顯失真。
17. Rubin 與 Hopper 之間缺乏直接同場實測，但 Blackwell 看來確實兌現了它在 FLOP/s 上的 H100e 規格：Blackwell GB200 在 Llama 3.1 405B 預訓練中[跑出](https://developer.nvidia.com/blog/nvidia-blackwell-delivers-up-to-2-6x-higher-performance-in-mlperf-training-v5-0/)單卡相當於 H100 2.2 倍的效能，僅略低於 8-bit 帳面 2.5 倍優勢；幾個月後，GB200 在同一基準達到 H100 的 [3.2 倍、GB300 更達到 4.2 倍](https://developer.nvidia.com/blog/nvidia-blackwell-enables-3x-faster-training-and-nearly-2x-training-performance-per-dollar-than-previous-gen-architecture/)，但這是建立在轉用 4-bit 精度的前提下。
18. 相較推論，預訓練通常更偏向算力受限（compute-bound）而非記憶體受限；不過強化學習（RL）需要生成大量長序列 rollout，其硬體特性可能更接近代理式推論。
19. 推算自 [InferenceX](https://inferencex.semianalysis.com/) 的[結果圖表](https://substackcdn.com/image/fetch/$s_!zMPG!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac2da106-c1f2-4c85-ab6c-858908f06c05_2048x1322.png)：以總擁有成本（TCO）每美元計算，Rubin 在每秒每用戶 75 token 時領先 Blackwell 1.4 倍，在 100 tps/user 時領先 3.1 倍；再乘以 SemiAnalysis 估算的每 GPU 小時 TCO 比值（Rubin 為 3.61 美元、GB300 為 2.31 美元）即得單卡吞吐倍率。到了 170 tps/user 時，Rubin 領先超過 60 倍，但這應解讀為「Rubin 讓過去做不到的高互動速度變得可行」。
20. 一般而言，單卡總吞吐量與單一模型實例的 token 互動速度（每秒輸出 token 數）之間存在取捨。從 Blackwell 升級到 Rubin 會將這條權衡曲線同時向外與向上推移，因此在更高的每用戶輸出速度下，效益放大更明顯。
21. 理想上應該拿 Rubin 在「自身營收最大化 token 速度」下的推論營收，去對比 Blackwell 在「自身營收最大化 token 速度」下的推論營收；但這取決於市場對不同回應速度 token 的真實需求彈性，屬於經驗經濟問題而非純技術問題，無法在此定論。
22. 在 IPI 模型下，一顆 Rubin 約相當於 18 顆 H200 與 50 顆 H100；IPI 評估 Hopper 世代遠不如新架構適合代理式推論。
23. 與 InferenceX 類似，IPI 的優勢也會隨互動速度變動。IPI 的處理方式是針對每次輸出速度翻倍給予相同權重來計算加權平均：在每秒每用戶 50 至 400 token 區間內，IPI 推估 Rubin 相對 GB300 的推論優勢介於 [1.8 倍至 6.9 倍](https://github.com/jasonlizhengjian/inference-performance-index/blob/master/docs/research/rubin-spec-update/capacity_at_targets.csv)之間，加權平均後為 2.2 倍。
24. 計算方式為將 2.2 倍除以 Rubin NVL72（700 萬美元）與 GB300 NVL72（385 萬美元）的系統售價比。
25. 2026 年 7 月財季估算取自 AI Chip Sales 模型；截至 2027 年 7 月財季的估算則假設 Nvidia 運算營收成長 75%，再除以每顆 Rubin GPU 的非網路運算營收 7.5 萬美元（未計入記憶體成本上漲可能引發的額外漲價）。
26. Nvidia 給出的 75% 營收成長財測針對的是 2028 財年（2027 年 1 月至 2028 年 1 月），直接套用到上述特定財季屬於簡化假設；此外，這項財測看來適用於公司整體營收，而非單指資料中心／AI 營收（後者目前約占總營收 93%）。
27. 此處的「悲觀」是指從能否達成更高算力成長的角度來看。
28. 然而，Nvidia 的市占率未必始終不變，因此 Nvidia 自身的成長率也可能與全產業出現分歧——特別是它的主要競爭對手 Broadcom，目前的成長速度看來[更快](https://epoch.ai/data-insights/tpu-production-doubling)（亦見 [Broadcom 財報表現](https://finance.yahoo.com/markets/article/broadcom-stock-climbs-on-strong-outlook-revenue-and-earnings-beats-094354142.html)）。

<div class="sep">· · ·</div>

## 帳面 3.5 倍與實測 2 倍之間：從 Rubin 看懂 AI 基礎設施的新瓶頸

這篇 Epoch AI 報告最值得反覆品味的，不是「Rubin 一季賣了 20 萬顆」這組驚人的出貨估算，而是它把一個常被財報與發表會掩蓋的結構落差攤在陽光下：**單顆 GPU 變強了，但「系統漲價」加上「HBM 容量停滯」正在改寫每一美元能買到的真實 AI 產能。**

從數字結構上就能看出三個對產業影響深遠的訊號：

- **FP8 帳面算力正在失去單一代表性**：Rubin 透過刻意犧牲 16-bit 進度（僅 1.6 倍）來衝高 FP8（3.5 倍），讓 H100e 曲線維持著「每兩年性價比與能效雙雙翻倍」的漂亮斜率。但 2026 年年底的主流工作負載早已不是單純的密集型預訓練——長上下文推理模型、多輪工具呼叫代理，以及高度依賴長 rollout 的強化學習後訓練，全部卡在記憶體容量與頻寬上。當單卡 HBM 停留在 288 GB、機櫃報價卻從 GB300 NVL72 的 385 萬美元跳升至 700 萬美元，每百萬美元能買到的 HBM 容量反而從 5.4 TB 掉回 3.0 TB。對需要撐大 batch size 或長期留存龐大 KV cache 的推論服務商來說，這代表「換最新一代硬體」不再自動等於單位成本腰斬。
- **「互動速度（tps/user）」成為算力經濟學的分水嶺**：文章點出一個極容易被忽略的評估盲點——為何 IPI 說 Rubin 每美元推論效能只贏 Blackwell 20%，SemiAnalysis 的 InferenceX 卻能在高速度區間跑出 3.1 倍甚至 60 倍以上的懸殊差距？因為兩套基準押注了不同的產品形態。如果企業服務的是背景批次處理、離線文件分析或低延遲要求不高的聊天機器人，沿用 GB300 甚至混搭降價舊卡在 TCO 上反而更有優勢；但一旦工作流轉向即時語音、高速程式碼代理或需要大量 test-time compute 思考步數的互動產品（要求穩定突破 100 至 170 tps/user），Rubin 19.2 TB/s 頻寬換來的不是「便宜 20%」，而是「原本跑不動的使用者體驗終於成立」。
- **Nvidia 晶片出貨「顆數持平」的隱藏訊號**：Nvidia 預估 75% 的營收成長幾乎全被系統單價上漲吸收，代表 2027 年出貨顆數可能與今年相去不遠。這既反映了先進封裝與 HBM 供應鏈的實體上限，也意味著明年整個 AI 產業的算力擴張是否真的能從 2 倍躍升至 3.5 倍，將高度押注於兩件事：一是 CUDA 與推論框架能否在未來 12 個月內把 MLPerf 實測從 2 倍拉近到帳面水準；二是 Google TPU（Broadcom 代工）與各家客製化 ASIC 的放量速度是否會打破「只看 Nvidia 出貨量就能推估全球算力」的慣例。

對正在規劃 2027 年推論架構與算力預算的工程團隊而言，這份分析提供了一個非常務實的檢核框架：評估新一代硬體時，別再只看簡報上的 FP8 PFLOP/s 或單一吞吐數字，而要直接把自家核心業務拆成「吞吐優先（memory-capacity bound）」與「低延遲互動優先（bandwidth bound）」兩條曲線，各自核對每美元與每瓦的真實 TCO。在硬體世代紅利開始出現結構分化的階段，買對層級的算力，往往比盲目追逐最新旗艦更能拉開成本優勢。
