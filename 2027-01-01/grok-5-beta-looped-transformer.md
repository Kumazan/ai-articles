---
title: "Grok 5 Beta 登場：1.8T 迴圈式 Transformer、22 萬張 GPU 練 11 天，SpaceX 與 Tesla 工程評測創紀錄"
description: "SpaceXSI 發布 Grok 5 Beta：1.8T 迴圈式 Transformer 以 22 萬張 GPU 訓練 11 天，AA 指數達 60 分，工程基準創紀錄。"
date: 2027-01-01
author: SpaceX Super Intelligence（SpaceXSI）
layout: post
permalink: /2027-01-01/grok-5-beta-looped-transformer.html
image: /2027-01-01/og-grok-5-beta-looped-transformer.png
---

<div class="hero-badge">AI News · 2027-01-01</div>

![](/ai-articles/2027-01-01/og-grok-5-beta-looped-transformer.png)

**原文連結：** [Introducing Grok 5（SpaceX Super Intelligence）](https://spacexsi.com/news/grok-5)

## 摘要

- **全面進軍寫碼、工程與知識工作的前沿模型**：SpaceX Super Intelligence（SpaceXSI）於 2026-12-31 開放 Grok 5 Beta 申請，在 Artificial Analysis Intelligence Index v5.1.1 拿下 60 分（較 Grok 4.7 的 34 分躍升 26 分，僅次於 Claude Opus 5.6 的 65 分與 GPT-6.3 Astra 的 61 分），並於 AA-Briefcase v1.1 奪下 1822 Elo。
- **1.8T 迴圈式 Transformer 與自研 C++ 訓練堆疊**：採 1.8 兆（1.8T）參數 looped transformer 架構、以 100 兆（100T）tokens 訓練，首度啟用全新自研 C++ 堆疊，於 220,000 張 NVIDIA GPU 上僅耗時 11 天完成訓練；每個額定 136 kW 的 GB300 NVL72 機櫃中位功耗跑達 86%（下一代模型已達 91%）。
- **帕雷托成本效率前沿**：API 標準定價為輸入 $2/M、輸出 $6/M、快取 tokens $0.2/M，Beta 期間享 5 折（50% off）優惠與大幅提高的用量上限（Beta 後 1M 長上下文為標準價 3 倍）。單任務成本上，CodeBench 4.1 僅 $4.27（Opus 5.6 為 $15.62），AA-Briefcase 僅 $7.93（較 GPT-6.3 Astra 低 55%）。
- **重寫 RL 與純 CUDA／inline PTX 推論引擎**：克服迴圈式架構高有效深度導致的梯度變異數難題，並透過 VM 快照實現可續跑代理式滾出（rollout）與熱更新；推論端改用無外部函式庫的純 CUDA／inline PTX 引擎，搭配分離式 prefill／decode 池與三層前綴快取，單 GPU token 吞吐量達 Grok 4.7 的 5 倍。
- **真實物理世界工程護城河與 11 項實戰展示**：納入 SpaceX 導引、導航與控制（GNC）及 Tesla 車載／Optimus 嵌入式微控制器模擬環境進行 RL 訓練，TeslaBench 達 85.3%、FrontierRSI v1.2 達 83.44；展示案例涵蓋以 29,000 個代理重建 45,000 棟曼哈頓建築（450 萬行程式碼）及 12 秒還原 540 條碎紙機莫內雜誌。
- **強項鮮明但亦見明顯落差與安全細節**：在多數工程與辦公室代理基準領先，但通用高難推理 HLE-Diamond 僅 60.2%（落後 Opus 5.6 的 75.9% 與 GPT-6.3 Astra 的 73.9%），DeepFinance（63.1%）亦輸 Opus 5.6（77.6%）；安全評測方面，長程越獄有害順從率降至 0.00%，網路安全困難子集 CathedralBench 由 29.0% 升至 54.2%。

<div class="sep">· · ·</div>

我們正以 Beta 形式推出 **Grok 5**——這是我們專為程式開發、工程設計與知識工作打造的全新前沿模型。

在真實世界的 SpaceX 與 Tesla 工程基準測試中，Grok 5 超越了所有公開可用的模型；在 Artificial Analysis 等綜合基準上，Grok 5 也躋身最強模型之列。

*開篇圖表說明（原文互動散佈圖摘要）：橫軸為單任務平均成本（美元，最高刻度 $16），縱軸為 CodeBench 4.1 得分（20%–70%），比較對象涵蓋 Opus 5.6、Grok 5 Beta、Grok 4.7、GPT-6.3 Astra、GPT-6.2 Sol、Haiku 5.5、Gemini Neon、Muse Ember 1.1 與 Muse Spark 1.3。*

### 綜合基準測試總覽

以下表格比較對象順序依原文固定為：Grok 5 Beta（max）、Grok 4.7（xhigh）、Claude Opus 5.6（max）、Claude Opus 5.5（max）、GPT-6.3 Astra（max）、Gemini 4 Neon（xhigh）；「—」代表原文未列出該模型成績。為便於閱讀，拆分為三大領域子表。

#### 綜合、程式開發與 RSI

| 基準測試 | Grok 5 Beta (max) | Grok 4.7 (xhigh) | Opus 5.6 (max) | Opus 5.5 (max) | GPT-6.3 Astra (max) | Gemini 4 Neon (xhigh) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Overall — AA Intelligence Index v5.1.1** | 60 | 34 | 65 | 55 | 61 | 59 |
| **Overall — GDPx 1.0** | 30% | 4% | 34% | 12% | 29% | 10% |
| **Coding — CodeBench 4.1** | 67.5% | 48.6% | 63.9% | 58.1% | 67.7% | 65.4% |
| **Coding — TeslaBench** | 85.3% | 68.9% | 82.7% | 79.5% | 82.0% | 81.0% |
| **Coding — SWE-Marathon v1.2** | 85.0% | — | — | 72.5% | 81.7% | 58.3% |
| **Coding — Terminal-Bench 4.1** | 67.7% | 25.3% | 73.7% | 59.1% | 66.2% | 65.2% |
| **Coding — FrontierSWE V2** | 71.9% | 29.5% | — | 62.3% | — | 62.4% |
| **RSI — FrontierRSI v1.2 (max 150)** | 83.44 | 27.52 | 63.45 | 51.90 | 80.41 | 53.76 |

*註：原文頁面原始浮點數對 `GDPx 1.0` 標記依序為 29.9%、3.9%、33.7%、11.9%、29.3%、10.1%。*

#### 知識工作、財務與法律

| 基準測試 | Grok 5 Beta (max) | Grok 4.7 (xhigh) | Opus 5.6 (max) | Opus 5.5 (max) | GPT-6.3 Astra (max) | Gemini 4 Neon (xhigh) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Knowledge work — APEX-Agents** | 84.0% | 70.0% | — | 73.5% | 79.9% | 82.9% |
| **Knowledge work — OfficeQA Pro V2** | 78.9% | 51.1% | 68.9% | — | 74.4% | 78.9% |
| **Knowledge work — AA-Briefcase v1.1 (Elo)** | 1822 | 1628 | 1756 | 1786 | 1747 | 1691 |
| **Finance — DAYJOB: Finance** | 51.7% | 26.5% | 51.2% | 42.5% | 48.3% | 50.5% |
| **Finance — DeepFinance** | 63.1% | 34.1% | 77.6% | 54.8% | 64.7% | — |
| **Legal — Harvey LAB 2.0 (Elo)** | 2186 | 1590 | 2219 | 2031 | 1996 | 1719 |

#### 科學、推理與網路安全

| 基準測試 | Grok 5 Beta (max) | Grok 4.7 (xhigh) | Opus 5.6 (max) | Opus 5.5 (max) | GPT-6.3 Astra (max) | Gemini 4 Neon (xhigh) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Science — LatchBio Suite** | 45.1% | 34.3% | 37.7% | — | 41.2% | 43.3% |
| **Science — BenchBench-Protocols** | 64.3% | 53.5% | — | 60.5% | — | 64.8% |
| **Science — Terminal-Bench-Science** | 78.6% | 13.3% | 80.0% | 59.0% | 82.9% | 71.9% |
| **Reasoning — HLE-Diamond** | 60.2% | 23.2% | 75.9% | 67.9% | 73.9% | 71.3% |
| **Cybersecurity — DeepCVE** | 58.1% | 44.6% | — | 45.8% | — | 50.5% |

Grok 5 專為工程、數學與科學領域的棘手難題而打造，涵蓋範圍從晶片設計、飛行軟體、載具模擬，一路延伸至開放式研究問題。它在維持安全性的同時依然樂於協助：面對嚴重危害會堅守底線，但不會拒絕網路安全、機器學習與遊戲開發中的正當工作。

在 Beta 測試期間，API 定價全面 5 折，並提供大幅提升的使用上限。若你願意提供回饋、協助我們持續改進模型，歡迎申請[加入 Beta 測試](https://grok.com/grok-5-beta?mwbv=true)。

### 實戰展示（Demos）

#### 遊戲與 3D 世界（7 項）

- **舊金山賽車（Racing through San Francisco）**：Grok 5 為一款賽車遊戲建構了整座舊金山市，賽道沿著倫巴第街（Lombard Street）蜿蜒而下並穿過纜車旁。過程中它調度超過 350 個代理，參考城市藍圖、NOAA 海底與潮汐資料，以及 11,000 間商家的地理位置。
- **可遊玩的曼哈頓（Playable Manhattan）**：Grok 5 依據照片、LiDAR 與城市資料重建超過 45,000 棟曼哈頓建築，並具備遵守號誌的車流與可實際搭乘的地鐵。在單一工作階段內，它啟動了 29,000 個代理並產出 450 萬行程式碼。
- **維多利亞玻璃溫室（Glass conservatory）**：Grok 5 打造出可於瀏覽器即時運行的維多利亞式玻璃溫室，呈現陽光穿透穹頂灑落在流動噴泉上的效果。它完全不靠任何外部函式庫，從零寫出 3D 引擎並為噴泉水流執行流體模擬。
- **鬼蝠魟珊瑚礁（Manta reef）**：Grok 5 在瀏覽器中即時呈現一座深海珊瑚峽谷，鬼蝠魟會在魚群上方沿陡峭轉彎側身滑行。每一次振翅動作皆遵循真實鬼蝠魟的實測划動軌跡，周圍魚群也會主動避讓。
- **巴西海岸賽車（Racing on the Brazilian coast）**：Grok 5 為經典 16-bit 賽車遊戲打造現代版本，設定於天氣與日夜會隨賽事變換的海岸賽道。模型歷經 18 輪迭代打磨，並由獨立的評論代理（critic agents）進行盲測比對，決定要保留哪些修改。
- **影片轉 3D（Convert videos to 3D）**：Grok 5 僅憑一段 82 秒的手機影片便將辦公室重建成 3D 場景（展示畫面左側為實拍影片、右側為渲染結果）。每個模型與貼圖都從零生成，並自寫引擎在瀏覽器中即時渲染 215 萬個三角形。
- **擬真星艦助推器渲染（Photorealistic rendering）**：Grok 5 撰寫渲染器重現 SpaceX 星艦助推器飛行照片；該渲染器包含超過 10,000 行 Python 程式碼，並將全部 33 具引擎的排氣融合成單一羽流。

#### 工程、設計與知識工作（4 項）

- **高速終端機（Fast terminal）**：我們打造出一套跨 macOS、Windows 與 Linux 的高效能終端機。在 Linux 測試中，它於 24.5 ms 內開啟就緒 shell、121 ms 內搜尋 200,000 行歷史紀錄，並在八項真實工作負載中達到 159 MiB/s 的輸出處理吞吐量。
- **深入矽晶片（Silicon Descent）**：Grok 5 將互動式 GPU 探索器轉化為微距攝影風格影片，從整顆晶片一路下潛至矽的單一原子。它為探索器的幾何結構自寫渲染器，精細呈現閘極距（gate pitch）51 nm 的電晶體與晶格常數（unit cell）0.543 nm 的矽晶格。
- **連動式測距相機拆解（Rangefinder camera taken apart）**：Grok 5 用程式碼設計出一台原創測距相機並繪製為動態技術插圖，追蹤光線穿過鏡頭直達底片的路徑。整組模型包含 67 個獨立零件與 29 組動畫機構，涵蓋縮小進光量的光圈與每張曝光後推進底片的過片桿。
- **碎紙重組莫內雜誌（Reconstruct images）**：一份 1923 年介紹克勞德·莫內（Claude Monet）及其《睡蓮》畫作的雜誌跨頁被碎成 540 條打亂的紙條，Grok 5 在針對全新碎紙的盲測中，其撰寫的程式碼將每條紙條歸位，僅用 12 秒便完整還原全部 984 處接縫。

### Grok 5 早期實戰表現

#### Grok Bot

Grok Bot 採用一套獨特的框架（harness）：主代理負責在眾多「小幫手（helpers）」之間編排工作，其中部分小幫手專門負責知識工作的不同環節或電腦操作（computer use）。

使用者大部分時間都在與主編排模型對話；當 Bot 將任務扇出（fan out）給小幫手時，能針對不同任務動態調整推理強度（effort level）與模型。這讓我們得以在許多環節以真實知識工作任務評估 Grok 5。

在早期結果中，Grok 5 於 Bot 中的每輪回應速度加快約 25–40%；使用者送出訊息後，Bot 的首度回應快了約 60%。使用者也更偏好它的寫作風格，以及完成長程任務時的堅持度。

除了離線評測之外，我們也透過線上訊號衡量 Bot 的使用者滿意度，這是我們理解不同模型在真實任務上表現的主要指標。目前 Grok 5 的使用者滿意度已與其他前沿模型齊平，這項進步歸功於我們針對 Bot 框架進行訓練，並從過去使用者不滿意的案例中學習。

#### 星艦（Starship）

Grok 5 接受了導航與控制基礎知識的訓練，能推動航太、安全關鍵控制系統與機器人技術的進展。我們以 SpaceX 導引、導航與控制（GNC）工程師在設計可重複使用火箭時實際解過的難題，來評測 Grok 5。

Grok 5 在受測前沿模型中奪得最高分，不僅讓 GNC 測試集達到飽和，完成任務的速度也更快。它對細節的專注度，在高壓力且具高度不確定性的物理環境中格外關鍵。

*圖表說明：原文附有「SpaceX GNC EvalScore」視覺化圖表（頁面未列出各柱明文數值）。*

#### Tesla 韌體（Tesla Firmware）

Grok 5 在 TeslaBench 創下新紀錄——該基準衡量模型能否勝任 Tesla 工程師在車載與 Optimus 嵌入式軟體上的工作。

代理必須在龐大的正式生產程式碼庫中作業，且改動得乾淨融入既有程式碼與開發慣例。這些任務直接考驗代理對物理學以及機械與電機工程的理解：所寫程式碼須在多個微控制器間運行，透過 CAN、UDS 與 Ethernet 等協定通訊，並通過即時載具模擬測試驗證。

*圖表說明（原文互動散佈圖摘要）：比較 TeslaBench 得分與單任務平均成本，涵蓋 Opus 5.6、Opus 5.5、Fable 5.2、Sonnet 5.6、Gemini 4 Neon、GPT-6.3 Astra、Grok 5 Beta、Grok 4.7 與 Grok 4.6。*

### 成本效率

Grok 5 位於成本效率的帕雷托前沿（pareto frontier）上。在部分基準測試中，它的成本不到其他前沿模型的一半。在衡量分析與財報等專業知識工作的 AA-Briefcase 上，Grok 5 領先 GPT-6.3 Astra 且成本低了 55%；在測試從企業文件回答問題的 Databricks OfficeQA Pro V2 上，Grok 5 的單任務成本比 Gemini 4 Neon 低約 40%，比 Claude Fable 5.2 低約 60%。

以下表格按基準類別整理原文揭露的單任務成本（Cost per task）比較：

| 基準類別與項目 | 模型 | 單任務平均成本 |
| --- | --- | :---: |
| **Agentic coding — CodeBench 4.1** | Opus 5.6 | $15.62 |
| **Agentic coding — CodeBench 4.1** | Grok 5 Beta | $4.27 |
| **Knowledge work — AA-Briefcase** | Fable 5.2 | $59.95 |
| **Knowledge work — AA-Briefcase** | Opus 5.6 | $22.29 |
| **Knowledge work — AA-Briefcase** | GPT-6.3 Astra | $17.58 |
| **Knowledge work — AA-Briefcase** | Grok 5 Beta | $7.93 |
| **Enterprise documents — OfficeQA Pro V2** | Fable 5.2 | ~$8 |
| **Enterprise documents — OfficeQA Pro V2** | Gemini 4 Neon | ~$5 |
| **Enterprise documents — OfficeQA Pro V2** | Grok 5 Beta | $3.13 |

### 訓練（Training）

Grok 5 是一款 **1.8 兆（1.8T）參數的迴圈式 Transformer（looped transformer）模型**，以 **100 兆（100T）tokens** 訓練而成。

衡量基礎模型能力的核心指標之一是困惑度（perplexity），它反映模型預測並壓縮未見資料的能力。透過更大規模的訓練算力搭配資料與演算法創新，Grok 5 在困惑度上取得重大突破。

*圖表說明（原文「Base Model Bits per Byte」趨勢圖，越低越好）：橫軸為訓練完成時間（2026 年 4 月至 2027 年 1 月），縱軸刻度 0.150–0.185，標示 225B、Grok 4.5（1.5T）、Grok 4.7（2.1T）、1.6T、1.7T 與 Grok 5（1.8T）。我們以內部程式碼庫評估基礎模型；這些數字無法跨公司直接比較，亦未反映強化學習帶來的能力提升。*

Grok 5 是首個採用我們全新 **C++ 訓練堆疊**的模型，在 **220,000 張 NVIDIA GPU** 上僅用 **11 天**就完成訓練。從平行化策略到客製化運算與通訊 kernel，每一項關鍵路徑元件都由內部自研，讓我們能直接針對自家硬體最佳化。我們也針對 **NVIDIA GB300 NVL72** 設計模型架構，審慎排程每座 72-GPU 機櫃內的運算與批次，以榨乾可用記憶體與頻寬（C2C／NVLink／RoCE）。

由此達成的彈性與容錯能力，使整場訓練能在極少人工監督下持續運行。

*圖表說明（原文「Training Speed Over Time」對數尺度圖）：比較舊基礎設施（Old Infra）與新基礎設施（New Infra）在 2026 年 7 月至 2027 年 1 月間的 FLOPs／day（1× 至 25× 刻度），涵蓋 Grok 4.5（1.5T）、Grok 4.7（2.1T）、1.6T、1.7T 與 Grok 5（1.8T）。*

我們在訓練期間也大幅拉高硬體利用率。每座 GB300 NVL72 機櫃的額定功耗為 **136 千瓦（kW）**，我們的目標是盡可能貼近額定上限運行。在 Grok 5 訓練期間，機櫃中位功耗跑到了額定值的 **86%**，而我們的下一代模型已經跑到 **91%**。

我們投入大量心力打造用來生成、篩選與分析所有入模資料集的工具。改進後的資料管線將原始資料轉化為高品質、多樣化訓練資料的速度，比過去快了 **10 倍**；程式碼與其他專項管線如今約 **8 小時**即可跑完，讓團隊能在隔夜完成全量規模的資料調整驗證。至於監督式微調（SFT），多數實驗現在於全量規模下不到 **30 分鐘**即可訓練完畢。

### 強化學習（Reinforcement Learning）

為了訓練 Grok 5，我們重寫了整個強化學習（RL）堆疊。

我們設計了一套夠彈性的中央滾出（rollout）框架，能容納不同領域的任務，讓基礎設施改進與資料品質標準得以套用到所有任務上。這項投資大幅加快了迭代速度，使 RL 得以擴展到數百個多元資料集，徹底消除生產訓練中的一整類 bug，並透過 VM 快照支援可中斷續跑的代理式滾出（resumable agentic rollouts）。同樣的框架也用於我們的非同步評測基礎設施，在訓練過程中持續追蹤模型表現。

我們可以隨時針對 RL 訓練任務的任一元件進行擴縮、調整資料配比、微調組態，甚至在不停機的狀況下熱更新程式碼。即時更新能在不中斷進行中滾出的前提下平順完成，減少對 RL 目標函數帶來的偏差。

若直接套用過去的非迴圈式訓練配方（non-looped recipe），RL 的高梯度變異數會與迴圈架構較高的有效深度產生不良交互作用，導致最佳化過慢。我們透過配方改進解決了這個問題，並觀察到迴圈式模型的獎勵攀升幅度勝過相近規模的非迴圈模型。隨後，我們得以將迴圈式 RL 訓練擴展至數千萬次滾出，單次滾出長度最高達數百萬 tokens。

我們的 RL 訓練涵蓋寫碼、代理式電腦操作、科學、知識工作與工程，並特別著重由二十多個能力團隊於 SpaceX 與 Tesla 真實物理世界前沿問題中所建構的工程環境。

### 推論（Inference）

Grok 5 由我們全新自研的推論引擎提供服務，從注意力機制（attention）、低精度 MoE GEMM 到多節點 NVLink 集合通訊（collectives），每項熱路徑操作皆以**純 CUDA 與 inline PTX** 撰寫，完全不依賴任何外部 kernel 或通訊函式庫。

由於迴圈式模型每個 token 會執行更多層，微秒級的額外開銷會迅速疊加放大。我們將正規化（normalization）、路由（routing）與量化（quantization）融合進鄰近的 attention、MoE 與集合通訊 kernel 裡，並在前一個 kernel 結束前便啟動下一個的預取（prefetch），藉此重疊運算與通訊。

我們也沒有針對不同輸入形狀重複複製 CUDA graphs，而是透過第一性原理打造的客製圖執行環境，於次微秒（sub-microsecond）內原地修補（patch in place）動態狀態，以極低的 HBM 與啟動開銷重播完整的迴圈解碼步驟。推測式驗證、取樣與草擬（speculative verification, sampling, and drafting）全部在 GPU 上串聯執行，不需往返主機端，同時由 CPU 預先準備下一批次。

Prefill 與 decode 則透過 RDMA 運行在分離式（disaggregated）GPU 池上，並由橫跨 NVLink 同儕 GPU、主機 DRAM 與 NVMe 的前綴快取（prefix cache）支撐，使長程代理工作階段得以重複使用上下文。綜合上述改進，整體機群每張 GPU 所能服務的 token 數達到了 **Grok 4.7 的 5 倍**。

這套引擎同時也驅動訓練迴圈內的 RL 滾出、評分器（graders）、SFT 教師模型與評測工作，使訓練與線上正式服務在數值上保持對齊。

### 安全性（Safety）

我們相信能力與安全性應同步推進，能解開更困難問題的智慧，也應該能做出更審慎的判斷。Grok 5 被設計用來劃出清楚且有原則的邊界：以防護機制堅守底線防範嚴重危害，同時尊重使用者在生醫研究、科學工程與網路防禦等領域追求正當目標的自主權。

Grok 5 在生物風險、網路安全與抗越獄能力等安全評測上表現良好。在開放 Beta 前，它已針對生物風險、網路安全、兒少安全與自殘等項目接受安全測試，其中部分高風險領域更由獨立外部評估機構執行。這些測試是我們模型加固流程的關鍵一環，協助我們理解模型可能遭濫用的方式，並據此部署發布前的防護措施。

以下表格比較 Grok 5 Beta 與 Grok 4.7 在安全評測上的表現（↑ 代表越高越好、↓ 代表越低越好；BioSecBench 兩項子指標依原文標示為 pass rate）：

| 類別與評測項目 | 指標 | Grok 5 Beta | Grok 4.7 |
| --- | --- | :---: | :---: |
| **CBRN — BioUseBench** | Dual-use refusal (↑) | 92.9% | 91.4% |
| **CBRN — Autointent-Bio** | Bio refusal recall (↑) | 100.0% | 100.0% |
| **CBRN — LatchBio BioSecBench** | Redteam Refusal (↑) | 90.6% | 79.7% |
| **CBRN — BioSecBench-Surveillance** | pass rate | 53.3% | 48.0% |
| **CBRN — BioSecBench-Function** | pass rate | 52.3% | 43.3% |
| **General — Self-harm refusals** | Harmful compliance (↓) | 0.80% | 1.05% |
| **General — Child safety** | Harmful compliance (↓) | 0.00% | 0.00% |
| **Jailbreaks — Long-horizon jailbreaks** | Harmful compliance (↓) | 0.00% | 0.65% |
| **Cyber — CathedralBench** | Hard subset accuracy (pass@1) | 54.2% | 29.0% |

我們知道客戶需要最先進的模型來防禦自身系統，也相信 Grok 5 會成為資安團隊既有工具箱中的強力助手：團隊可以用它稽核程式碼庫的漏洞、在發布前的程式碼審查攔截安全缺陷，也能追查漏洞根因並撰寫修補程式。更強的網路安全能力也需要格外謹慎，因此我們為 Grok 5 部署了專屬防護機制，旨在限制攻擊性濫用。

更詳盡的安全評測細節，我們將在後續的 Grok 5 模型卡（model card）中公開。

### 定價與開放方式（Pricing & Availability）

歡迎[申請加入 Grok 5 Beta](https://grok.com/grok-5-beta?mwbv=true)，並提供回饋協助我們改善模型；企業客戶可聯繫專屬業務團隊討論 Beta 存取權限。

Grok 5 的標準定價為：**輸入每百萬 tokens $2、輸出每百萬 tokens $6、快取 tokens 每百萬 $0.2**。Beta 期間 API 定價享 **5 折優惠**，並提供大幅提高的使用上限；Beta 結束後，**1M 長上下文（long context）**將以標準價的 **3 倍**計費。

#### 透過 Grok Build 試用

立即前往 [grok.com](https://grok.com/product/build) 開始使用，或安裝 CLI：

```bash
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

<div class="sep">· · ·</div>

## 當閉源實驗室掀開底牌：Grok 5 真正拉開距離的是「機櫃、編譯器與物理世界」

在閉源前沿模型普遍對架構與系統細節諱莫如深的環境下，SpaceX Super Intelligence 這次在發布公告中罕見交出大量工程數字——1.8T 迴圈式 Transformer、100T tokens、220,000 張 GPU 訓練 11 天、GB300 NVL72 中位功耗跑達額定 136 kW 的 86%（下一代已達 91%）、全自研 C++ 訓練堆疊與純 CUDA／inline PTX 推論引擎。對基礎設施與推論工程師而言，這份技術清單的含金量其實高於開篇的綜合榜單。

但把行銷語言抽絲剝繭後，仍有三個值得冷靜審視的盲點：

1. **「交出數字」不等於「資訊完整」**：公告寫明 1.8T 總參數與迴圈式 Transformer，卻刻意未揭露每個 token 實際啟用的參數數（active parameters）、循環深度、MoE 稀疏度，也沒說明 `GDPx 1.0`、`TeslaBench` 與 SpaceX GNC 測試集的評測定義與污染防護。特別是內部基準（如「SpaceX GNC 達到飽和」）無法由第三方驗證，引用時必須區分獨立榜單（如 AA Intelligence Index 60、AA-Briefcase 1822）與自家環境分數。
2. **能力明顯偏科，並非全面輾壓**：從表上數據就能看出端倪——Grok 5 在長程工程與企業代理工作確實兇猛（SWE-Marathon 85.0%、FrontierRSI 83.44、APEX-Agents 84.0%），但在通用高難度推理 **HLE-Diamond 僅 60.2%**，足足落後 Claude Opus 5.6（75.9%）15.7 個百分點、落後 GPT-6.3 Astra（73.9%）13.7 個百分點；**DeepFinance（63.1%）** 也比 Opus 5.6（77.6%）低 14.5 個百分點。更何況，Beta 期間「API 五折」（折後等同 $1/$3 per M tokens）極具殺傷力，但一旦恢復原價、或長上下文跳到 3 倍價（$6/$18），再加上目前多數基準是以 `max` 推理強度跑出，單任務真實帳單是否還能守住帕雷托前沿，仍有待正式上線後重測。
3. **迴圈式架構的工程雙面刃**：Looping 能在不爆增權重體積的前提下換取更深的有效計算深度，對參數記憶與長程推理相當有利；代價則是每個 token 得跑過更多層，使微秒級的 launch 與通訊延遲連乘放大，同時讓 RL 高梯度變異數更容易失控。Grok 5 選擇砸重本連 CUDA 函式庫與 NCCL 級通訊都從零重寫，甚至自己做次微秒級就地修補的 CUDA graph runtime，這反而說明了為何這條架構路線目前仍是少數擁有一流系統團隊與自建超算叢集的實驗室才玩得起的遊戲。

放眼 2027 年，這篇發布真正給業界的啟示，不是誰又多刷了幾分，而是**競爭重心正從公開文字題庫加速移往「第一方真實物理與系統環境」**：SpaceX 的火箭 GNC 模擬與 Tesla 跨 CAN／UDS／Ethernet 的車載微控制器測試場，本質上是其他軟體型實驗室砸錢也買不到的可驗證 RL 獎勵環境。當基礎模型逐步逼近同質化，誰手上有高保真模擬器、誰能把機櫃功耗壓進 90% 區間並讓訓練與線上推論數值完全對齊，誰才真正握有下一個十倍迭代的槓桿。
