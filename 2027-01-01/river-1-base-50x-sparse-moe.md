---
title: "River-1-Base 登場：4 人團隊 60 天、約 750 萬美元練出 2.66T 參數 50× 稀疏開源模型，GB300 實測 57.3% MFU"
description: "River AI 4 人團隊 60 天以約 750 萬美元預訓練出 2.66T 參數、50.4× 稀疏度的開源模型 River-1-Base，在 2,304 張 GB300 維持 57.3% MFU。"
date: 2027-01-01
author: River AI
layout: post
permalink: /2027-01-01/river-1-base-50x-sparse-moe.html
image: /2027-01-01/og-river-1-base-50x-sparse-moe.png
---

<div class="hero-badge">AI News · 2027-01-01</div>

![](/ai-articles/2027-01-01/og-river-1-base-50x-sparse-moe.png)

**原文連結：** [Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency（River AI）](https://river.ai/river-1-base)

## 摘要

- **史上最高稀疏度公開自迴歸模型**：River-1-Base 總參數達 2.66T、每個 token 僅啟用 52.8B 參數（50.4× 稀疏度），全 62 層採無稠密層 Latent MoE（每層 1,536 名專家取 top-16），並搭配 234.98B 參數的 Engram 條件式記憶查表與原生 1M tokens 上下文。
- **極致預訓練效率與成本**：在 2,304 張 NVIDIA GB300 GPU 上訓練 15.42T tokens（4.88 × 10²⁴ FLOPs），仍維持 57.3% BF16 等效 MFU（262K 峰值達 57.7%）與 97.7% 穩態 24 小時 goodput；全案耗時約 138 萬 GB300 GPU 小時，依每小時 5.45 美元市場參考價計總成本約 750 萬美元（穩態速度約 600 萬美元）。
- **4 人團隊、60 天全自研系統堆疊**：以 Rust 與 CUDA 從零打造靜態圖編譯引擎 Cork 與低爭用通訊庫 RuCCL（較 NCCL 2.29 跨機櫃 AllReduce 快 1.30×、延遲低 1.92×），並結合動態專家複製（負載偏斜從 1.38× 壓到 1.08×）、NVFP4/MXFP8 混合精度、Grace-Blackwell C2C 卸載與 ~500 ms 夥伴機櫃記憶體快照。
- **零污染評測領先多款強敵**：在所有模型訓練截止日後的 Private Eval Set（Dec 2026）上，River-1-Base 於 4K 視窗橫掃全部 12 種程式語言最低 BPB 損失；在 OSS NewFiles（n=444）達 0.1856 BPB，優於 Kimi K3.1 Pro*（0.2071）與 DeepSeek-V4-Pro-Base（0.2413）。
- **基礎模型對決全面勝出**：僅用 33T-token DeepSeek-V4-Pro-Base 一半的算力，River-1-Base 在 SWE-bench Verified Func 達 59.91%（+15.52 pp）、MATH 4-shot 達 82.18%（+10.94 pp）、GPQA Diamond Base 達 57.07%（+5.56 pp）、LongBench-v2 超長文本（>256K）達 58.33%（+12.50 pp）。
- **明確的取捨與寬鬆開源授權**：為了聚焦程式、數學與科學推理，冷門常識（SimpleQA／TriviaQA）與廣泛非英語網頁記憶落後 33T token 的 DeepSeek-V4-Pro-Base，前 20 層仍有 25.5% SwiGLU 休眠；權重以寬鬆的 River Open Model License 釋出於 Hugging Face，僅要求衍生模型保留「River」名稱。

<div class="sep">· · ·</div>

今天我們正式釋出 **River-1-Base**——一款總參數量達 **2.66 兆（2.66T）**、每個 token 僅啟用 **52.8B 參數（50× 稀疏度）**，並支援原生 **1M-token 上下文**的開源權重基礎模型（open-weight foundation model）。本專案由 **4 人團隊在約 60 天內**從頭到尾完成，運行於 NVIDIA GB300 GPU 上並創下前所未有的訓練效率（**57% MFU**）；River-1-Base 的表現勝過許多投入 **2× 至 10×** 預訓練算力的基礎模型與後訓練模型。

在美國研發的 River-1-Base，推進了 River 的兩大核心目標：

- 在美國打造全球最強的開源權重模型。
- 打造能與前沿閉源模型抗衡的開源權重模型。

我們的使命，是讓各組織能完全擁有自己日常使用的模型，並且有能力持續改進它們。我們正全力讓這件事成真。

- **核心訓練數據一覽：** 15.42T tokens（4.88 × 10²⁴ FLOPs，原生 1M 上下文）｜57.3% sustained BF16 等效 MFU（2,304 張 GB300，峰值 57.7%）｜97.7% 穩態 24 小時 goodput 中位數（夥伴機櫃快照重載約 500 ms）

*開篇圖表說明（原文互動圖表摘要）：比較 Private Eval Set（Dec 2026）上各模型預訓練算力（`6 × N_active × D` FLOPs，對數尺度，不含後訓練與 recovery）與原始 UTF-8 bits per byte（BPB，越低越好）。實線連接 `River-0-Base`（23.35B active，6.50T tokens）與 `River-1-Base`（52.80B active，15.42T tokens）；星號標記後訓練釋出版，其配對的「rec.」點則代表在 56 MB 網頁文字、程式碼與 LaTeX 上微調 rank-16 LoRA adapter 後的同一模型（兩點採用相同預訓練算力估算）。針對未公開 token 數的外部模型（空心菱形），原文以假設性的 500-TPP 預算估算（Amazon Ergo 約 27.5T、Kimi K3.1 Pro 約 52.0T）。*

### 在 57% MFU 下訓練 50× 稀疏模型

要讓前沿級開源權重模型變得切實可行，預訓練期間有兩個彼此相乘的數字至關重要：

#### 1. 每個 token 學到更多（樣本效率）

稠密模型與中度稀疏模型通常需要 **30 兆（30T）以上**的 tokens，才能達到前沿的寫碼與推理品質。在固定啟用算力（active compute）的前提下擴張總參數容量，能讓模型在每個 token 上學得快得多。

#### 2. 高稀疏度下的 MFU × goodput（硬體效率）

公開的開源權重 MoE（Mixture-of-Experts）稀疏度多半落在 **10× 至 35×** 之間。把稀疏度進一步推高，會縮小個別專家的矩陣乘法規模並暴增 all-to-all 分派流量，通常會把 GPU 利用率一路拖垮到 **20%–35% MFU**。

在 **River-1-Base** 中，我們決定同時拉滿這兩項效率。每一層 Transformer 都會從 **1,536 名細粒度專家**中僅啟用 **16 名**處理每個 token，並搭配 **Engram 條件式記憶（conditional memory）**，達到 **2.66T 總參數、52.8B 啟用參數（50.4× 稀疏度）**——這是目前所有公開自迴歸基礎模型中最高的稀疏度。

即便在 50× 稀疏度下，我們的 Rust 與 CUDA 預訓練堆疊仍在 **2,304 張 NVIDIA GB300 GPU** 上維持了 **57% MFU** 與 **97.7% 滾動 24 小時 goodput**，超過先前公開 MoE 模型在 Blackwell 機櫃上 MFU 的兩倍。River-1-Base 僅以 **15.42 兆 tokens**訓練（算力是 33T-token DeepSeek-V4-Pro-Base 的一半，估計比 Kimi K3.1 Pro 少 **7×–13×**），就在我們測試過的所有開源模型中取得最低的留出程式碼與科學論文損失。

**極致的成本效率。** 將 50× 樣本效率與 57% MFU 及高 goodput 結合，大幅壓低了前沿預訓練的門檻：整個訓練任務約消耗 **138 萬（1.38M）GB300 GPU 小時**，以每小時 **$5.45** 的市場參考價計算，總成本約 **$7.5M**（以穩態速度計約 **$6M**）。成本效率對我們至關重要，因為我們希望 River AI 能成為一家獲利穩健的公司，推動由使用者自主掌控的 AI 模型廣泛普及。

**River 的 4 人團隊**在**約 60 天**內完成了整個專案：跑完數十組架構消融實驗（ablations）、從零撰寫 Rust 與 CUDA 訓練引擎及集合通訊函式庫、校準 zero-shot μP 縮放規則、策展訓練課程資料，並執行完整的 GB300 大規模訓練。

下表依總參數與啟用參數比值（稀疏度）由高至低排序，比較公開自迴歸開源權重 MoE 模型的原始規格（取自官方釋出的 `config.json` 與技術報告）：

| 模型 | 總參數 / 啟用參數 | 總參數：啟用比 | 每層路由專家數 | 稠密層數 | 公開 MFU |
| --- | --- | --- | --- | --- | --- |
| River-1-Base | 2.66T / 52.8B | 50.4× | 1,536（top-16 · 96:1） | 0 / 62 | 57.3%（GB300） |
| DeepSeek-V4.1 Flash | 749B / 16B | 46.8×（神經網路部分 34.5×） | 384（top-6 · 64:1） | 0 / 40 | — |
| Inkling-2-Small | 594B / 17B | 34.9× | 384（top-8 · 48:1） | 0 / 48 | — |
| DeepSeek-V4 Pro | 1.60T / 49B | 32.7× | 384（top-6 · 64:1） | 0 / 61 | — |
| Kimi K3.1 Pro | 2.78T / 104B | 26.9× | 896（top-16 · 56:1） | 1 / 93 | — |
| Qwen3.8-Max（2.4T-A95B） | 2.40T / 95B | 25.3× | 512（top-10 · 51:1） | 0 / 92 | — |
| Marin Mochi 535B-A23B | 535B / 22.8B | 23.5× | 384（top-8 · 48:1） | 0 / 48 | 21%–24%（GB200） |
| Muse Spark Open | 816B / 42B | 19.4× | 256（top-8 · 32:1） | 0 / 62 | — |
| Qwen4-35B-A3B | 55.5B / 3B | 18.5×（神經網路部分 11.7×） | 256（top-8 · 32:1） | 0 / 40 | — |
| DeepSeek-V3 | 671B / 37B | 18.1× | 256（top-8 · 32:1） | 3 / 61 | 約 35% 估計值（H800） |
| Nemotron 3 Ultra | 550B / 55B | 10.0× | 512（top-22 · 23:1） | 0 / 48 MoE | — |

我們正於 Hugging Face 釋出 **River-1-Base** 的完整開源權重，採用寬鬆授權，唯一條件是衍生模型須在名稱中保留「River」。準備好以自家資料、工具與領域獎勵來客製化開源權重的團隊，歡迎透過 **River API** [與我們合作後訓練](https://river.ai/?interest=both#contact)。

### 模型架構：2.66T 容量、52.8B 啟用算力

River-1-Base 將模型容量與每 token 算力及 KV cache 大小解耦。全部 62 層皆在 4 條平行殘差高速公路（4-stream residual highway）上採用相同的稀疏 Latent MoE 區塊，並以 3:1 比例混搭局部與全域注意力，再結合約 235B 參數的 **Engram 條件式記憶**。

*架構圖說明（[查看原架構 SVG](https://river.ai/assets/river-1-architecture.svg?v=2)）：62 層 Latent MoE（`H = 8,192`）、4 通道 Doubly-Stochastic Hyper-Connections（`DS-mHC`，20 步 Sinkhorn）、3:1 局部滑動視窗 GQA 與全域 Projected MLA（`576 B/token` FP8 KV cache），以及位於第 1 層與第 30 層的 `234.7B` Engram 條件式記憶查表（註：下方匯出檢查點精算表合計為 `234.98B`，含 `wkv` 投影與平滑閘門）。*

下表彙整 River-1-Base 匯出之 4.96 TiB（254 個 shard）檢查點的各元件規格、總參數與每 token 啟用參數：

| 元件 | 配置 | 總參數 | 每 Token 啟用參數 |
| --- | --- | --- | --- |
| 完整檢查點 | 62 層 Latent MoE · H = 8,192 · 原生 1,048,576 上下文 | 2,661.50B | 52.80B\* |
| 路由 Latent MoE | 全 62 層 · 8,192 → 4,096 瓶頸 · 1,536 個 SwiGLU 專家（`d_ff = 2,048`），top-16 | 2,401.53B | 29.91B |
| 共享專家（Shared Experts） | 每層 2 個全寬 SwiGLU 專家（全 62 層 `d_ff = 4,096`） | 12.48B | 12.48B |
| 局部注意力（46×） | 滑動視窗 GQA（`W = 2,048`）· 64 Q / 16 KV heads（`d_h = 128`）· half-RoPE + XSA | 7.72B | 7.72B |
| 全域注意力（16×） | Projected MLA（`d_c = 512`，32 個邏輯 KV heads）· NoPE + Clipped 10th-root SSMax + XSA | 2.28B | 2.28B |
| Engram 記憶（L1, L30） | 2-、3- 與 4-gram 質數雜湊表（2 × 733.3M 列 × 160 維）+ `wkv` 投影 · 平滑閘門 | 234.98B | 0.31B |
| 殘差、正規化與詞表 | 4 通道 DS-mHC（20 步 Sinkhorn）· rank-128 Gated RMSNorm · `k = 4` 短卷積 · `V = 128,256` | 2.50B | 0.40B + head |

*\*註：52.80B 為標準的非詞嵌入矩陣乘法縮放口徑（`6 × 52.80B = 316.8 GFLOP/token`）。若計入 gated norms、gates 與短卷積，非詞嵌入啟用參數為 53.10B；若再計入未綁定權重（untied）的 128,256 詞表 LM head，則為 54.15B。*

#### 全層 Latent MoE 與無輔助損失路由

全部 62 層皆採用同一套稀疏 Latent MoE 區塊，完全沒有稠密層，讓架構從輸入到輸出保持一致。路由器（router）會讀取完整的 `8,192` 維狀態，從 **1,536 個 SwiGLU 專家中挑出 top-16**；另一方面，獨立的投影層會先把 token 壓縮進 `4,096` 維的潛在空間（latent space）供專家執行，再投影回原維度並加上兩個共享專家。在半寬潛在空間運行專家，直接將 NVLink 的分派流量砍半。

當專家數量超過一千個時，傳統的輔助負載平衡損失（auxiliary load-balancing losses）會傷害語言建模品質。River-1-Base 採用**零輔助損失（zero auxiliary loss）**訓練：每步結束後依據全域 FP32 負載直方圖更新專家選擇偏置，同時將第 0 層的路由器維持在完整 FP32 精度，以防止 BF16 平手破除（tie-breaking）造成的偏差。

#### 3:1 混合注意力與原生 1M 上下文

River-1-Base 以三層局部滑動視窗 GQA（`W = 2,048`）搭配一層全域完整上下文注意力交替排列（每四層一個區塊，加上最後一層，總計 16 個全域層）。局部層負責限制長上下文的算力與 KV 記憶體，全域層則負責承載完整的軌跡狀態。

每個全域層都採用 **Projected Multi-Head Latent Attention（MLA）**[1]，共用一條 `512` 維的潛在向量。在 FP8 推論服務中，每個全域層每個 token 僅需快取 **576 bytes**（`512 B` 潛在向量 + `64 B` FP16 norm scales），相較於 32-KV-head FP8 或 16-KV-head BF16 GQA 大幅縮減了 **14.2×**。為了在不靠 YaRN 頻率扭曲的情況下直達 **1M tokens**，全域層移除旋轉位置編碼（`NoPE`），改以 **Clipped Scalable Softmax（SSMax）** 隨長度平滑縮放 query logits：

`s(p) = max(1, ((1 + (p + 1) / 2048) / 3)^0.1)` —— 在 4,096 tokens 以內維持 `1.0`，之後在 262K 與 1M 上下文區間平滑放大。

每一層注意力同時套用 **Exclusive Self-Attention（XSA）**，把每個 head 自身的 value 向量投影出去，迫使注意力頭專注於跨 token 檢索而非複製當前 token，並搭配 gated norms 與短因果卷積（short causal convolutions）。

#### 多通道殘差與 Engram 記憶

單通道殘差會迫使深層 MoE 不斷覆寫共用特徵，而毫無約束的多通道連線又可能在大規模訓練中發散。River-1-Base 維護 **4 條平行殘差通道**，並以 **Doubly-Stochastic Hyper-Connections（DS-mHC）**[2] 加以穩定——在 FP32 下執行 20 步 Sinkhorn-Knopp 迭代，讓通道混合權重跨深度時維持範數守恆（norm-preserving）。

為了在不增加啟用 FLOPs 的情況下強化詞彙與 API 召回能力，第 1 層與第 30 層前置了 **Engram 條件式記憶**[3]：兩組合計約 **235B 參數**的查詢表，以正規化 2-、3- 與 4-gram 雜湊值為索引，並與該層隱藏狀態進行閘門運算。Engram 查表存放於 Grace 主機記憶體，透過 NVLink-C2C 串流讀取，算力開銷幾乎可忽略不計。

### Zero-Shot 超參數遷移與縮放

在 2.66 兆參數規模下，沒有任何預算能拿來做全規模超參數搜尋。每一組學習率、範數半徑與排程規則，都在小型代理模型上調好後，以 zero-shot 方式直接遷移到全規模。

#### 1. Hyperball μP：Zero-shot 寬度遷移

將固定半徑的 Frobenius 球面最佳化器（**MuonH** 與 **AdamH**）[4] 搭配 **μP**[5]，可在無需 softcaps 限制 readout 與 router logits 的情況下，讓隱藏層步長具備寬度不變性。在寬度 `512` 到 `3,072` 的代理掃描中，最佳學習率幾乎完全持平（漂移指數 **−0.0035**），因此直接套用到寬度 `8,192`。

#### 2. Polar Express：逐頭正交化（Per-head orthogonalization）

注意力投影層以 **6 步 Polar Express** 多項式[6]（取代標準的 5 步五次迭代）為每個注意力頭獨立正交化更新量。在訓練中途即時啟用後，SwiGLU 神經元休眠率大降 **40× 至 70×**，幾乎所有領域的驗證損失也都隨之改善。

#### 3. 四波喚醒 269.6B 參數

在球面約束更新下，較少被觸發的 SwiGLU 單元會逐漸萎縮至零範數，訓練初期一度佔據 FFN 容量的 **18.0%**。透過四次檢查點介入，我們以「精確函數守恆分裂（exact function-preserving splits）」將高利用率神經元分裂進休眠槽位，四波合計喚醒 **269.6B 參數**，將最終休眠率壓降至 **8.8%**，且損失曲線完全沒有跳升。

#### 4. 長上下文課程：16K → 262K → 1M 原生上下文

River-1-Base 先在 **16K** 上下文訓練 **14.05T tokens**（針對 Git 歷史中的重複樣板碼保留在上下文中但遮罩其損失），接著以 **1.19T** 筆長程式碼、STEM 與書籍 tokens 延伸至 **262K**，最後在原生 **1M** 上下文進行 **178B-token** 的線性冷卻收尾。

### 在 2,304 張 GB300 上跑出 57% MFU 與 97.7% Goodput

要高效訓練一個 2.66T、每層 1,536 名專家的模型，必須同時解決 kernel 啟動開銷、集合通訊爭用、記憶體壓力與頻繁重啟等問題。我們用 Rust 與 CUDA 為 NVIDIA GB300 NVL72 機櫃量身共同設計了分散式訓練引擎（**Cork**）與集合通訊函式庫（**RuCCL**）。

River-1-Base 在 2,304 張 GB300 上（16K 上下文）維持了 **57.3% BF16 等效 MFU**（約 `4,000 tokens/GPU/s`），262K 上下文穩態維持 **52.3% MFU**、長文件批次峰值更達 **57.7%**。穩態訓練的滾動 24 小時 goodput 中位數為 **97.7%**（峰值 **99.7%**；262K 長上下文 24 小時中位數為 **98.1%**、峰值 **99.2%**；最後 6.21T tokens 端到端穩態 wall-clock goodput 為 **94.9%**；包含即時 kernel 升級與神經元喚醒在內的所有活躍階段合計為 **89.7%**）。

下表整理原文互動圖表中各訓練任務的持續 BF16 等效 MFU（GB300 單卡稠密峰值以 2.5 PFLOP/s 計算）：

| 模型／階段 | 硬體規模與型態 | 持續 BF16 等效 MFU |
| --- | --- | --- |
| River-1-Base（16K） | 2,304 張 GB300 · 2.66T MoE | 57.3%（峰值 57.7%） |
| River-1-Base（262K 長上下文） | 2,304 張 GB300 · 262K 上下文 | 52.3%（長文件批次峰值 57.7%） |
| Llama 3.1 405B | 16,384 張 H100 · Dense | 38%–43%（中點 40.0%） |
| DeepSeek-V3 | 2,048 張 H800 · 671B MoE | 35.0% |
| River-0-Base | 2,048 張 GB300 · 6.5T run | 29.2% |
| Marin Mochi 535B-A23B | 768 張 GB200 · 535B MoE | 21%–24% |
| 早期未最佳化基準 | 512 張 GB300 | 24.4%（較最終版差 2.35×） |

#### 支撐這套堆疊的五大工程支柱

1. **Ahead-of-time Rust 編譯器與 CUDA graph 重播（Cork）：** Cork 會將 62 層的前向傳播、反向傳播、最佳化器與集合通訊排程，預先編譯成每張 GPU 的靜態 CUDA graph，並由單一預先配置的記憶體區（memory arena）支撐，訓練迴圈內**完全沒有 Python**。
2. **受控預算的 RuCCL 集合通訊：** 標準 NCCL 集合通訊會佔用數十個 SM，並與同時執行的矩陣乘法爭奪資源。RuCCL 將通訊上限鎖在 1–16 個 thread blocks，在 CUDA graph 內部執行零主機同步（zero host sync）的裝置端 All-to-All，並透過 NVLink 與每節點 4 條 RDMA 通道管線化歸約，較 NCCL 2.29 實現 **1.30× 更快的跨機櫃 AllReduce** 與 **1.92× 更低的延遲**。
3. **常駐式 MoE megakernel 與動態專家複製：** 單一常駐式（persistent）Blackwell MoE megakernel 會重疊 Tensor Core 累加、同儕結果回傳與融合式 SwiGLU 量化。每一步中，動態複製機制會把熱門專家的尾端 tokens 借調給同一 NVLink 網域內較閒置的 GPU，將專家負載偏斜從 `1.38×` 壓降至 `1.08×`。
4. **NVFP4／MXFP8 精度與 Grace C2C 卸載：** 第 0–50 層的稠密層與路由 gate/up 投影採用逐列（per-row）**NVFP4** 搭配隨機捨入（stochastic rounding）；第 51–61 層以及 down／梯度投影則在 FP32 主權重上切換至 **MXFP8**。融合式啟動梯度裁剪（Fused Activation Gradient Clipping）耗時從未融合的 `1.55 s` 壓縮至 `51 ms/step`，且 Grace-Blackwell C2C 主機卸載讓 1M 上下文階段得以在 1,728 張 GPU 上以**零重算（zero recomputation）**跑完。
5. **夥伴機櫃記憶體快照與位元翻轉隔離：** 歸約後的梯度檢查在 **544,577 步中抓到了兩次硬體 BF16 位元翻轉（bit-flips）**，並透過自動重播該步確認數值乾淨。每隔數步，各 rank 也會將記憶體快照鏡像到夥伴機櫃：重新載入 **22.3 TB** 僅需約 **500 ms**（從物件儲存體讀取則需超過 3 分鐘），同時非同步儲存檢查點每步成本不到 **300 ms**。

### 零污染預訓練評測

要公平評估基礎模型，必須徹底排除預訓練資料洩漏——包括重新命名的檔案、vendored 程式碼，以及在截止日期後才合併進來的舊 commit。我們的 **Private Eval Set（Dec 2026）** 收錄了 **2,000 份**於所有受測模型訓練截止日後才新撰寫的開源程式碼檔案與 arXiv 論文，經過 12 月前 Git 歷史與 n-gram 重疊過濾，統一以 UTF-8 bits per byte（BPB，越低越好）計分。

在 4K 視窗下，**River-1-Base 在兩組對照的 12 種程式語言中全都拿下最低損失**。在 arXiv 論文方面，對比官方釋出檢查點時領先全部四個學科，在進行 LoRA 恢復後仍領先其中三個（恢復後的 Kimi 在數學領域以 `0.3758` 些微領先 River-1-Base 的 `0.3762` BPB）。我們也針對相同的 43 個多檔程式碼組、28 個大型原始碼檔與 60 篇長篇 arXiv 論文，分別在 4K、16K 與 64K 最大視窗（stride 為視窗一半）計分；River-1-Base 在九組比較中全數取得最低整體 BPB。主要增益集中在 4K 到 16K 之間，因為該對照集中最長的輸入為 41,095 個 River-1 tokens。

以下兩張表比較 River-1-Base 與官方釋出版 Kimi K3.1 Pro*、Inkling-2-Small* 及 DeepSeek-V4-Pro-Base 的多模型預訓練 NLL（`NLL / (ln 2 · utf8_bytes)`，單位 UTF-8 BPB，越低越好；負值 Δ 代表 River-1-Base 領先）。先看單一視窗基準：

| 基準 / 子集 | River-1-Base | Kimi K3.1\* | Inkling-2\* | DSv4 Base | Δ vs. Kimi\* | Δ vs. DSv4 |
| --- | --- | --- | --- | --- | --- | --- |
| OSS NewFiles（≥12/23，4K，n=444） | 0.1856 | 0.2071 | 0.2208 | 0.2413 | −0.0215 | −0.0557 |
| OSS NewFiles（12 語言，≥12/5，4K，n=814） | 0.1850 | 0.2077 | 0.2227 | 0.2463 | −0.0227 | −0.0613 |
| arXiv LaTeX 2612.\*v1（≥12/23，4K，n=500） | 0.3924 | 0.4037 | 0.4319 | 0.4439 | −0.0114 | −0.0515 |
| UncheatableEval-2026-10 · Track A 內容（4K/2K） | 0.2028 | 0.2271 | 0.2336 | 0.2849 | −0.0242 | −0.0820 |
| UncheatableEval-2026-10 · Track B 全檔（16K/8K） | 0.1684 | 0.1859 | 0.2006 | 0.2288 | −0.0174 | −0.0603 |
| July-Uncheatable Python（4K，n=500） | 0.2029 | 0.2197 | 0.2120 | 0.2862 | −0.0168 | −0.0833 |
| July-Uncheatable C++（4K，n=500） | 0.1751 | 0.1757 | 0.1935 | 0.2086 | −0.0006 | −0.0335 |
| July-Uncheatable arXiv CS（4K，n=500） | 0.3779 | 0.4379 | 0.4331 | 0.4775 | −0.0600 | −0.0996 |
| Paloma100 Micro（100 語言，8,123 篇） | 0.2256 | 0.2070 | 0.2963 | 0.2237 | +0.0186 | +0.0019 |
| Paloma100len >64 KB（n=42） | 0.2618 | 0.2631 | 0.3215 | 0.2705 | −0.0013 | −0.0087 |

再看多視窗（4K / 16K / 64K）的長文本 BPB 比較，依序為 River-1-Base、Kimi K3.1\*、Inkling-2\*、DSv4 Base 與領先幅度：

| 多視窗基準 / 視窗 | River-1-Base | Kimi K3.1\* | Inkling-2\* | DSv4 Base | Δ vs. Kimi\* | Δ vs. DSv4 |
| --- | --- | --- | --- | --- | --- | --- |
| OSS 多檔 Repo（n=43）· 4K | 0.1601 | 0.1773 | 0.1943 | 0.2117 | −0.0171 | −0.0515 |
| OSS 多檔 Repo（n=43）· 16K | 0.1433 | 0.1566 | 0.1684 | 0.1833 | −0.0133 | −0.0400 |
| OSS 多檔 Repo（n=43）· 64K | 0.1407 | 0.1538 | 0.1635 | 0.1791 | −0.0130 | −0.0384 |
| OSS 大檔 ≥48 KiB（n=28）· 4K | 0.1664 | 0.1946 | 0.2099 | 0.2369 | −0.0282 | −0.0705 |
| OSS 大檔 ≥48 KiB（n=28）· 16K | 0.1400 | 0.1623 | 0.1707 | 0.1949 | −0.0223 | −0.0549 |
| OSS 大檔 ≥48 KiB（n=28）· 64K | 0.1380 | 0.1598 | 0.1648 | 0.1908 | −0.0218 | −0.0528 |
| arXiv 論文 ≥48 KiB（n=60）· 4K | 0.3848 | 0.3934 | 0.4213 | 0.4294 | −0.0086 | −0.0446 |
| arXiv 論文 ≥48 KiB（n=60）· 16K | 0.3528 | 0.3579 | 0.3817 | 0.3896 | −0.0051 | −0.0368 |
| arXiv 論文 ≥48 KiB（n=60）· 64K | 0.3513 | 0.3563 | 0.3774 | 0.3878 | −0.0050 | −0.0365 |

*\*註：Kimi K3.1 Pro 與 Inkling-2-Small 僅有後訓練釋出版（無公開基礎檢查點）。在 Paloma100len 上，River-1-Base 隨文件變長單調縮小 Kimi 的短片段優勢（≤1 KB 時 `+0.0766` → 1–4 KB `+0.0358` → 4–16 KB `+0.0245` → 16–64 KB `+0.0026` → >64 KB 逆轉為 `−0.0013`）。若改用原文「Recovered」口徑（在相同 56 MB 網頁文字、程式碼與 LaTeX 上訓練 rank-16 LoRA 還原），River 減去 Kimi 的 BPB 則為 `+0.0833`（≤1 KB）→ `+0.0387`（1–4 KB）→ `+0.0261`（4–16 KB）→ `+0.0038`（16–64 KB）→ `−0.0003`（>64 KB）。此外，原文圖表資料也補充指出，在 12 種語言細項中，River-1-Base 對 DeepSeek-V4-Pro-Base 在每種語言皆領先（例如 CUDA 為 `0.1072` vs. `0.1678` BPB，TypeScript 為 `0.2478` vs. `0.3296` BPB）。*

#### 從 River-0-Base 擴展至 River-1-Base

開篇圖表中的前沿連線橫跨同一架構家族的兩次訓練。我們早先的 **River-0-Base**（`23.4B` 啟用參數、`6.5T` tokens）在算力少 **10.6×** 的情況下，就已在四個 Private Eval Set 子集與 SWE-bench Verified Func 上打平 33T-token 的 **DeepSeek-V4-Pro-Base**。將算力放大 **5.4×** 來到 **River-1-Base**（仍只有 DeepSeek-V4-Pro-Base 預算的一半）後，下游表現迎來大幅躍升：SWE-bench Verified Func **+16.0 pp**、Aider Polyglot **+20.4 pp**、GPQA Diamond **+8.6 pp**，以及 MATH **+6.6 pp**。

### 下游能力：推理、軟體工程與長上下文

為了檢驗更低的預訓練損失在指令微調或強化學習（RL）之前，能多大程度轉化為下游解題能力，我們在完全相同的評測框架下、採 greedy decoding（`temperature = 0`），讓 **River-1-Base** 正面對決 **DeepSeek-V4-Pro-Base**（33T tokens）與 **River-0-Base**（6.5T tokens）；LongBench-v2 統一於 256K 評測以對齊 DeepSeek-V4-Pro-Base。

下表依序比較軟體工程／程式碼執行、數學與科學推理、長上下文三大領域（Δ 為相較 DSv4 Pro Base 的百分點差；有兩項指標者以第一項計算）：

| 基準測試（軟體工程與程式碼執行） | River-1-Base（15.42T） | DSv4 Pro Base（33T） | River-0-Base（6.50T） | Δ vs. DSv4 Pro Base |
| --- | --- | --- | --- | --- |
| SWE-bench Verified Func（執行，n=232） | 59.91% | 44.40% | 43.97% | +15.52 pp |
| SWE-bench Verified Func（非記憶題，n=210） | 57.14% | 42.86% | 42.38% | +14.29 pp |
| Aider Polyglot（6 語言，n=225） | 50.22% | 48.44% | 29.78% | +1.78 pp |
| LiveCodeBench Base（raw / Python prefill，n=454） | 43.17% / 46.04% | 39.43% / — | 37.44% / — | +3.74 pp |
| SciCode v3（子題 / 完整題，n=288 / 65）\* | 30.90% / 10.77% | 30.21% / 6.15% | 26.04% / 10.77% | +0.69 / +4.62 pp |
| CRUXEval-I（2-shot 輸入預測，n=800） | 66.25% | 60.88% | 64.38% | +5.38 pp |
| HumanEval+（raw / 1-shot + BOS，n=164） | 64.63% / 78.66% | 58.54% / — | 67.07% / — | +6.09 pp |
| MBPP+（raw / 3-shot + BOS，n=378） | 65.08% / 77.51% | 59.26% / — | 62.43% / — | +5.82 pp |
| BigCodeBench Hard（raw / 2-shot + BOS，n=148） | 34.46% / 40.54% | 31.08% / — | 35.14% / — | +3.38 pp |

*\*註：SciCode v3 上述 `30.90% / 10.77%` 為開啟 prefix-cache radix batching 的結果；若在無 batching 抖動的單串流評測下，則達 `34.72% / 12.31%`（完整題解決率為 DSv4 Pro Base 的 2.0×）。*

| 基準測試（數學、研究所科學與長上下文） | River-1-Base（15.42T） | DSv4 Pro Base（33T） | River-0-Base（6.50T） | Δ vs. DSv4 Pro Base |
| --- | --- | --- | --- | --- |
| MATH 4-shot（Math-Verify，n=5,000） | 82.18% | 71.24% | 75.58% | +10.94 pp |
| GPQA Diamond Base（n=198） | 57.07% | 51.52% | 48.48% | +5.56 pp |
| MMLU-Pro 5-shot（n=12,032） | 74.34% | 71.98% | 73.19% | +2.36 pp |
| SuperGPQA CoT Hard（n=706） | 30.17% | 24.93% | — | +5.24 pp |
| GSM-Symbolic P2（最難組合題，n=2,500） | 52.28% | 49.40% | — | +2.88 pp |
| GSM8K 8-shot（BOS Wei / boxed 4-shot，n=1,319） | 86.13% / 91.05% | 80.29% / 74.75% | — / — | +5.84 / +16.30 pp |
| LongBench-v2 Base 1-shot 256K（全部，n=503） | 50.50% | 47.71% | — | +2.78 pp |
| LongBench-v2 256K（超長 >256K 文件，n=96） | 58.33% | 45.83% | — | +12.50 pp |

#### 限制與取捨

River-1-Base 是一款專注於程式碼、數學、科學推理與長上下文的純基礎模型。仍有兩項取捨留待後訓練與下一次訓練改善：

- **前層休眠容量：** 即時神經元喚醒將整體休眠 FFN 容量從 `18.0%` 壓降至 `8.8%`，第 `20–61` 層也都維持在 `2.2%` 以下，但前 20 層仍有 `25.5%` 的 SwiGLU 單元維持休眠狀態。
- **冷門常識召回與多語言網頁：** 把 `15.4T` tokens 預算集中於程式碼、STEM 與長文件，自然犧牲了閉卷冷門常識（closed-book trivia）與廣泛的非英語網頁記憶（在 SimpleQA 與 TriviaQA 上落後 33T 的 DeepSeek-V4-Pro-Base，但在高難度組合推理上居於領先）。

### 開源權重、寬鬆授權與 River API 後訓練

我們在 [Hugging Face](https://huggingface.co/riverai-org/River-1-Base) 以寬鬆的 **River Open Model License** 釋出 **River-1-Base**：任何規模的組織皆可無限制商用、研究、微調、RL、蒸餾與再分發，唯一要求是**任何對外分發的衍生模型或下游模型，必須在名稱中清楚保留「River」**。

強大的基礎模型只是起點。在 **River API** 上，工程團隊可以直接透過 Python，使用 **SFT**、**非同步強化學習（`AsyncTrainer`）**、**on-policy 蒸餾**與[自訂損失函數](https://river.ai/custom-losses)，針對自家程式碼庫、schema、工具與領域獎勵來客製化開源權重模型：

```python
import os
import river_client as river
from river_client import rl
from river_client.renderers import get_renderer

BASE_MODEL = "riverai-org/river-1-base"
renderer = get_renderer(BASE_MODEL)

client = river.Client(api_key=os.environ["RIVER_API_KEY"])
with client.session(experiment="domain-specialist") as session:
    model = session.create_model(
        base_model=BASE_MODEL,
        tokenizer=renderer.tokenizer,
        lora=river.LoraConfig(rank=32, seed=0),
    )
    # DomainEnv 繼承自 rl.Env，實作你的工具、沙盒與 reward()
    engine = rl.RolloutEngine(
        model,
        env=DomainEnv,
        renderer=renderer,
        budget=rl.Budget(max_turns=8, max_generated_tokens=16384, max_context_tokens=65536),
        schedule=rl.Schedule(concurrency=64),
    )
    trainer = rl.AsyncTrainer(
        engine=engine,
        optimizer=rl.Adam(lr=1e-5),
        advantage=rl.GroupCentered(),
        completion=rl.GroupCompletion(mode="wait"),
        normalize="token",
        loss="cispo",
        groups_per_step=16,
        group_size=8,
        max_staleness=4,
    )
    rl.run(trainer, task_rows, steps=200)
    checkpoint = model.save_weights("specialist-v1", mode="inference")

deployment = client.create_deployment(
    checkpoint=checkpoint.path,
    unified_replicas=1,
    idempotency_key="specialist-v1",
    wait=True,
)
```

無論是運行於 **River Cloud**（依 token 計費的訓練與專屬 OpenAI 相容部署，可自由匯出並下載訓練完成的權重），或是 **River Cluster**（把相同的 API、工作流與 River Console 部署進自家 GPU 叢集，讓權重與資料完全不離開內部環境），建置出來的每一款模型都保有完整主權。

最後，我們要感謝開源的 [Marin 專案](https://marin.community/)[7] 提供透明的預訓練技術紀錄與開放研究社群。透過釋出 River-1-Base 並分享我們在縮放、最佳化與 GB300 系統上的工程實踐，我們希望能為開放且協作的 AI 生態系盡一份心力。

### 參考文獻

1. DeepSeek-AI. [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)（Multi-Head Latent Attention 與無輔助損失負載平衡）。
2. Defa Zhu et al. [Hyper-Connections](https://arxiv.org/abs/2409.19606)，延伸加入 Doubly-Stochastic Birkhoff / Sinkhorn-Knopp 投影（DS-mHC）。
3. Xin Cheng et al.（DeepSeek-AI）. [Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models](https://arxiv.org/abs/2601.07372)（Engram），2026。
4. Keller Jordan et al. [Muon: An optimizer for hidden layers in neural networks](https://kellerjordan.github.io/posts/muon/)，延伸加入固定半徑 Frobenius Hyperball 投影（MuonH / AdamH）。
5. Greg Yang, Edward J. Hu, Igor Babuschkin, et al. [Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer](https://arxiv.org/abs/2203.03466)（μP），2022。
6. Noah Amsel et al. [The Polar Express: Optimal Matrix Sign Methods and Their Application to the Muon Algorithm](https://arxiv.org/abs/2505.16932)，2025。
7. The Marin Project（Open Athena、Stanford CRFM 與貢獻者）. [Marin: An Open Lab for Building Foundation Models](https://marin.community/)（[marin-community/marin](https://github.com/marin-community/marin)，Apache-2.0）。

<div class="sep">· · ·</div>

## 系統工程的勝利，還是基準設計的局部最優？

River-1-Base 最值得反覆咀嚼的數字，其實不是 2.66T 總參數，而是「4 人團隊、60 天、約 750 萬美元，加上 57.3% GB300 MFU」。對長期觀察開源模型的人來說，這代表前沿預訓練的壁壘正在從「堆人與堆卡」轉向「垂直堆疊的系統工程密度」：捨棄 Python 訓練迴圈、以 Rust 靜態編譯 CUDA graph、自寫低 SM 佔用的 RuCCL 通訊層、把 235B 條件式記憶查表丟到 Grace 主機記憶體走 NVLink-C2C——每一項都不靠魔法演算法，而是對 Blackwell 硬體邊界的極限壓榨。這也直接揭露為何同樣跑在 GB200 上的開源專案 MFU 只有 21%–24%：當 MoE 稀疏度跨過 35×，瓶頸早已不在模型數學式，而在通訊爭用與專家負載偏斜。

然而，若拉開濾鏡審視這份亮眼報告，至少有三個問題不能被 57.3% 的光芒掩蓋。第一是「**預訓練很便宜，但推論與部署誰買單？**」整個檢查點匯出高達 **4.96 TiB（254 個 shard）**。就算每 token 僅啟用 52.8B 參數、KV cache 壓到 576 B/token，要在生產環境把 2.66T 權重塞進記憶體並維持低延遲，依舊得仰賴多機櫃叢集或極激進的卸載與量化方案；這對有企業叢集的人極具吸引力，但對個人開發者或中小型團隊而言，並不像 4B–35B 開源模型那樣拿下來就能跑。第二是「**零污染與資料配比的雙面刃**」。River 團隊坦承為了把 15.42T token 預算壓榨出最強的程式、數學與 STEM 表現，選擇大幅犧牲 SimpleQA、TriviaQA 與非英語網頁（連 Paloma100 Micro 也小輸 DeepSeek-V4-Pro-Base `0.0019` BPB、輸 Kimi `0.0186` BPB）。這證明「專科化預訓練」確實能在相同算力下暴打通才，但也意味著一旦拿去做泛用多語言對話、繁體中文寫作或企業內部知識問答，後訓練所要補的洞恐怕比基準表格暗示的更大。第三則是**外部可重現性**：Cork 與 RuCCL 的實測威力令人驚豔，但目前釋出的是模型權重而非完整訓練引擎；加上「所有衍生模型必須保留 River 名稱」的授權條款雖屬寬鬆，某種程度仍帶有品牌綁定色彩。真正決定 River-1-Base 能否成為 2027 年開源生態支柱的關鍵，接下來得看獨立社群實測它微調與量化後的實際推理成本、繁中／多語言退化幅度，以及後訓練完成後的真實代理任務表現——而不是只停留在基礎模型的 BPB 勝利。
