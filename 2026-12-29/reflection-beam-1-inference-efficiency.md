---
title: "Reflection AI 拆解 Beam 1.0 推論效率優化：501B 開源 MoE 如何靠 NVFP4、DFlash2 與四大引擎砍半 GPU 門檻並提速 3 倍"
description: "Reflection AI 聯手 NVIDIA 與四大推論引擎，拆解 501B 模型 Beam 1.0 的 NVFP4 量化、kernel 融合、DFlash2 推測解碼與大規模部署實測。"
date: 2026-12-29
author: Reflection AI
layout: post
permalink: /2026-12-29/reflection-beam-1-inference-efficiency.html
image: /2026-12-29/og-reflection-beam-1-inference-efficiency.png
---

<div class="hero-badge">AI News · 2026-12-29</div>

![](/ai-articles/2026-12-29/og-reflection-beam-1-inference-efficiency.png)

**原文連結：** [Serving Beam 1.0 inference efficiency](https://reflection.ai/blog/beam-inference-efficiency)

## 摘要

- **硬體需求直接砍半，基準分數守住近 99%**：透過免重新訓練的後訓練量化（PTQ），Beam 1.0（501B 總參數／23B 啟用參數）的 FP8（469 GiB）與 NVFP4（約 274 GiB）權重檔把完整 1M token 上下文的最低硬體門檻從 8 張 NVIDIA B300 降到 4 張，在 22 項基準測試中分別保留 BF16 中位數的 99.93% 與 98.98%，且 4 卡 NVFP4 在每位使用者 50 tok/s 速度下可達到 8 卡 BF16 的 6.0 倍單卡吞吐量。
- **跨四大推論引擎的專屬 kernel 優化**：Reflection 與 NVIDIA、SGLang（RadixArk）、vLLM（Inferact）及 TokenSpeed（LightSeek Foundation）深度合作，針對 Beam 的混合注意力、49 層 FP32 MoE router（小批次用 tiny GEMM、大批次用 cuTile BF16×3 拆解）與層間通訊正規化進行 kernel 融合，其中 vLLM 在 8 張 GB200 上將 batch-1 decode 步時從 8.95 ms 壓到 3.30 ms（加速 2.7 倍）。
- **開源 DFlash2 區塊擴散草稿模型提速 2 至 3 倍**：1.93B 參數的 5 層 DFlash2 草稿模型（drafter）以 4,096 token 局部注意力搭配 Beam 的隱藏狀態，每步一次提出 7 個候選 token 並由目標模型單次前向驗證，在完全不改變輸出分佈的前提下，純解碼單請求加速 1.96 至 3.03 倍，32 併發仍維持 1.89 至 2.75 倍，跨 1,562 輪實測平均每次前向可產出超過 4 個 token。
- **Unified Memory 解決混合架構 KV 快取配置難題**：Beam 52 層中有 43 層採 512 token 滑動視窗、9 層採全域注意力，不同流量對兩者 KV 比例需求懸殊（寫碼代理僅需 9% 滑動視窗，預設切分卻占 79%）。SGLang 的 Unified Memory 讓兩者與草稿模型共用單一緩衝池，75K token 併發容量最高提升 4.7 倍（開啟草稿模型則從 44 增至 150 筆請求、達 3.4 倍），64 個代理工作階段重播的中位數 TTFT 降低 33%、P90 TTFT 大降 58%。
- **高併發與長上下文進階架構的實務權衡**：512 併發下，DEP（資料並行注意力＋專家並行）搭配 FlashInfer MegaMoE 比 TP4 提升 29% 單卡吞吐量（16K prefill 從 174 ms 降至 109 ms），但低併發或高快取命中率仍以 TP4 較佳；實驗性 NVFP4 KV 快取雖將容量放大至 FP8 的 1.78 倍、1M 上下文解碼峰值吞吐量提升 45%，卻在百輪 DeepSWE 任務掉分 5.3 個百分點，須改用 4over6 縮放搜尋與混合版（滑動視窗保留 FP8）才能把落差收斂至誤差範圍內。
- **PD 分離部署初測展現高吞吐與高互動性**：在 GB300 上結合 NVFP4 與 DFlash2 測試 Prefill/Decode（PD）分離架構，AgentX 峰值單卡吞吐量達 1,055 output tok/s（比最佳聚合 TP4 高 22%），P90 單一使用者速度提高 45%（64 對 44 tok/s），代價是 P90 首字延遲（TTFT）拉長至 8.9 秒（聚合 TP4 為 1.5 秒）。

<div class="sep">· · ·</div>

2026 年 12 月 28 日 · 作者：Reflection 團隊

- Beam 1.0 能在 vLLM、SGLang、TokenSpeed 與 TensorRT-LLM 上高效運行，因為各引擎的 kernel 與推論服務層皆已針對 Beam 的架構進行專屬優化。
- 開源的 FP8 與 NVFP4 權重檔（checkpoint）讓 Beam 1.0 能在 4 張 NVIDIA B300 GPU 上更快部署提供服務，同時保留約 99% 的基準測試品質。
- 開源的 DFlash2 草稿模型（drafter）可為 Beam 1.0 帶來 2 至 3 倍的單一使用者 token 生成加速，且四大引擎皆已支援。

我們在發布 [Beam 1.0](https://reflection.ai/blog/introducing-beam) 時，除了 BF16 版本外，也同步釋出可大幅降低記憶體需求的 FP8 與 NVFP4 權重檔，以及加速 token 生成的推測解碼（speculative decoding）草稿模型。Beam 1.0 自首日起就能在 SGLang、vLLM 與 TokenSpeed 上直接執行，這一切投入都是為了確保 Beam 1.0 具備高度的推論效率。

[Beam 1.0 模型技術報告](https://reflection.ai/documents/beam-model-tech-report)已分享量化與草稿模型的方法和成果。這篇文章將深入拆解這些成果背後的工程實作與合作歷程——我們攜手 NVIDIA，以及 SGLang（RadixArk）、vLLM（Inferact）和 TokenSpeed（LightSeek Foundation）的背後團隊，完整說明量化、kernel 優化、推測解碼與大規模部署的細節，並附上在各個現有引擎中啟動 Beam 1.0 的指令與設定。

## 量化：硬體砍半，跑同一顆模型

在 BF16 精度下，Beam 的權重占用 934 GiB，若要提供完整的 1M token 上下文服務，需要 8 張 B300 GPU。我們的 FP8 與 NVFP4 權重檔以更少位元儲存權重，讓同樣的完整上下文只需 4 張 B300 GPU 就能承載，且每一個解碼步驟從 GPU 記憶體讀取的資料量更少。這兩個版本皆直接由同一份 BF16 模型透過後訓練量化（post-training quantization，PTQ）製成，無須額外訓練，同時保留約 99% 的 BF16 基準測試品質。

下表比較 BF16、FP8 與 NVFP4 三種權重檔在工具、量化範圍、檔案大小、最小部署規模與基準分數保留率的差異（欄位依序為 BF16、FP8、NVFP4）：

| 項目 | BF16 | FP8 | NVFP4 |
| --- | --- | --- | --- |
| 建置工具 | — | [LLM Compressor](https://github.com/vllm-project/llm-compressor)（vLLM） | [Model Optimizer](https://github.com/NVIDIA/Model-Optimizer)（NVIDIA） |
| 量化範圍 | — | 注意力層、稠密 MLP、MoE 專家層（W8A8） | 僅路由 MoE 專家層（W4A4） |
| 權重檔大小 | 934 GiB | 469 GiB（−50%） | 約 274 GiB（−71%） |
| 支援 1M 上下文的最小 B300 副本 | 8 張 GPU | 4 張 GPU | 4 張 GPU |
| 相對 BF16 的基準測試中位數分數 | 100% | 99.93% | 98.98% |

*表 1：Beam 的 BF16、FP8 與 NVFP4 權重檔比較。基準測試分數為 22 項評測相對於 BF16 的中位數。*

### FP8：簡潔直接，不需校準資料

我們使用 vLLM 的 LLM Compressor，採用 `FP8_DYNAMIC` 方案建立 FP8 權重檔：

- **權重（Weights）**：採用 E4M3 格式，每個輸出通道（output channel）配置一組固定縮放因子（scale）。
- **啟用值（Activations）**：在推論時按每個 token 動態縮放。
- **方法**：採用最近捨入（round-to-nearest），因此完全不需要校準資料（calibration data）。

FP8 涵蓋注意力投影層（query、key、value、output 以及 attention gate）、稠密 MLP 與 MoE 專家層；詞嵌入層（embeddings）、語言模型輸出頭（LM head）、MoE 路由器（router）與正規化層（norms）則保留原始精度。只要 GPU 配備 FP8 Tensor Cores（包含 NVIDIA Hopper 與 Blackwell 架構），都能直接執行 FP8 版本。

### 為代理任務量身校準 NVFP4

NVFP4 以 4 位元 E2M1 數值儲存資料，每 16 個元素的區塊（block）配置一個 E4M3 縮放因子，整個張量再配一個 FP32 縮放因子。NVIDIA Blackwell GPU 可原生運算 NVFP4。我們以 NVIDIA Model Optimizer 建立這份權重檔，背後有三個關鍵設計決定了最終配方：

- **更精準的縮放因子**：針對每個 16 元素區塊，Model Optimizer 的 [Local Hessian](https://nvidia.github.io/Model-Optimizer/announcements/local-hessian.html) 演算法會挑出能最小化輸出誤差的縮放因子。在留出資料（held-out data）上，這項作法使相對於 BF16 的 KL 散度（KL divergence）比最大值縮放（max-value scaling）降低 8%，比 four-over-six 降低 6%。
- **代理任務校準資料**：Beam 1.0 是為長時程代理任務（long-horizon agentic work）所打造，因此我們也用同類型資料進行校準——共計 1,000 條、每條 32,768 tokens 的執行軌跡（總計 32.8M tokens），其中多數是以 Beam 對話格式記錄的軟體工程開發歷程。
- **只量化專家層**：我們僅量化占據 Beam 絕大多數參數的路由 MoE 專家層（routed MoE experts）；注意力層、稠密 MLP、詞嵌入層與 LM head 全數保留 BF16，路由器則維持 FP32。

### 守住基準測試品質

橫跨 22 項涵蓋程式設計、推理、工具呼叫與通用能力的基準測試，FP8 保留了 BF16 中位數分數的 99.93%，NVFP4 則保留了 98.98%。個別項目出現 1 至 2 分的差距，皆落在不同次執行間的取樣變異（sampling variance）範圍內。安全行為同樣維持穩定：面對有害請求的拒答率，BF16 為 88.9%、FP8 為 89.7%、NVFP4 為 88.5%。

### 推論服務實測：更少 GPU，更高吞吐量

我們在 B300 GPU 上使用 SGLang 實測三種權重檔，所有副本皆套用相同設定：

- 張量並行（tensor parallelism）
- FP8 KV 快取
- 前綴快取（prefix caching）
- CUDA graphs
- 關閉推測解碼

在相同併發請求數下，4 卡副本每張 GPU 承擔的負載是 8 卡副本的兩倍。為避免這點扭曲比較結果，我們以「相同的單一使用者生成速度」而非「相同併發數」作為基準來對照不同部署配置。

*圖 1（見原文）：8K 輸入／1K 輸出情境下，單卡輸出吞吐量與單一使用者速度對照曲線。*

- **GPU 用量減半**：FP8 與 NVFP4 皆能在 4 張 GPU 上提供完整 1M token 上下文。由於 NVFP4 權重更小，在 4 張 GPU 上能騰出高達 8.2M tokens 的 KV 快取空間，是 FP8 剩餘空間的 1.4 倍。
- **單卡吞吐量大幅躍升**：在 8K token 提示詞、1K token 輸出的測試中，維持每位使用者 50 tok/s 的生成速度時，4 卡 NVFP4 副本的單卡輸出吞吐量是 8 卡 BF16 的 6.0 倍，4 卡 FP8 則是 1.6 倍；若將門檻拉高至每位使用者 100 tok/s，兩者增幅仍分別達到 4.2 倍與 1.4 倍。
- **單一使用者體驗全面領先**：在我們測試的所有負載區間裡，NVFP4 都繳出最高的單一使用者生成速度。以 8 卡部署承載 8 筆併發請求時，NVFP4 每位使用者可達 199 tok/s，而 BF16 為 126 tok/s。

*圖 2（見原文）：AgentX 測試集（重播 393 場錄製的寫碼工作階段、8 至 64 個併發工作階段）上，單卡輸出吞吐量對單一使用者速度表現。左圖為各格式採最小部署規模（BF16 用 8 卡、FP8 與 NVFP4 用 4 卡）；右圖為所有格式皆採 8 卡部署。*

同樣的趨勢也出現在真實代理流量上。我們重播了 393 場真實錄製的寫碼工作階段，每場提示詞長度落在 80K 至 100K tokens。在 4 張 GPU 上，即便負載拉到我們測試上限的 64 個併發工作階段，NVFP4 每位使用者的速度依然維持在 50 tok/s 以上，此時其單卡吞吐量至少是 BF16 的 3.7 倍；4 卡 FP8 則達到 1.7 倍。

### 立即上手

- **Blackwell 架構 GPU**：優先選用 NVFP4，獲得最高吞吐量與最快單一使用者輸出。
- **Hopper 架構 GPU，或追求最貼近 BF16 的表現**：選用 FP8。

```bash
# SGLang: NVFP4 on 4 Blackwell GPUs
python -m sglang.launch_server \
  --model-path reflection/Beam-1.0-501B-A23B-NVFP4 \
  --tp 4 \
  --kv-cache-dtype fp8_e4m3
```

```bash
# vLLM: FP8 on 4 GPUs
vllm serve reflection/Beam-1.0-501B-A23B-FP8 \
  --tensor-parallel-size 4 \
  --kv-cache-dtype fp8
```

各推論引擎完整配方：[SGLang](https://docs.sglang.io/cookbook/autoregressive/Reflection/Beam-1_0#hw=b300&strategy=low-latency&quant=nvfp4) · [vLLM](https://recipes.vllm.ai/reflection/Beam-1.0-501B-A23B?hardware=b300) · [TokenSpeed](https://lightseek.org/tokenspeed/recipes/models#beam) · [TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/latest/deployment-guide/deployment-guide-for-beam-on-trtllm.html)

## Kernel 優化：讓每一個解碼步驟少做白工

量化雖然減少了每個解碼步驟必須讀取的權重量，但單一步驟中仍包含大量獨立運算；只要某個運算以單獨的 kernel 執行，就得再往返一次 GPU 記憶體。Beam 的架構在每一層的三個位置引入了這類額外開銷（見原文圖 3 標示）：

- **注意力機制（Attention）**：對 query 與 key 進行正規化、加入位置資訊，並對注意力輸出進行閘控（gating）。
- **專家路由（Routing）**：49 個 MoE 層各自配有一個 FP32 路由器。
- **子層之間（Between sublayers）**：每個子層邊界都要執行 all-reduce 通訊、三明治正規化（sandwich normalization）與按深度縮放的殘差連接（depth-scaled residual）。

*圖 3（見原文）：單一 Beam 1.0 MoE 層架構示意。各子層前後的 pre-norm 與 post-norm 構成三明治正規化；僅在層切分跨多張 GPU 時才需要執行 all-reduce。*

在與 NVIDIA 的合作下，各大引擎將上述步驟加以融合，並透過 FlashInfer 在 NVIDIA TensorRT-LLM 的 MoE kernel 上執行 Beam 的 NVFP4 專家運算。

### 注意力層

Query 與 key 的正規化已與位置處理合併進同一個 kernel：在滑動視窗層搭配 RoPE，在全域層則搭配可擴展 softmax（scalable softmax，SSMax）。輸出閘控（output gate）的偏置、sigmoid 與乘法也整合為單一 kernel。此外，SGLang 與 vLLM 還將 query、key、value 與 gate 的線性投影打包成單一次矩陣乘法。

### 橫跨不同批次大小的路由優化

在全部 49 個 MoE 層中，Beam 的 FP32 路由器會為每個 token 選出 8 個專家。若直接將 BF16 啟用值轉型成 FP32 再送進通用矩陣乘法，小批次解碼會承受沉重額外開銷，而大批次 prefill 又會卡在 FP32 乘法本身的瓶頸；因此我們針對這兩種區間分別打造專屬執行路徑。

對於 16 個 token 以下的適用小批次，我們擴充了 SGLang 既有的 [tiny GEMM kernel](https://github.com/sgl-project/sglang/pull/45361)，使其能直接同時接收 FP32 路由器權重與 BF16 啟用值。這省去了獨立的啟用值轉型步驟，並直接處理這類小型矩陣形狀。在 8 張 B300 GPU 上採 BF16 權重與 TP8 進行 batch-8 隔離對照時，僅這項改動就讓模型前向傳遞（forward）延遲下降 10.8%（該計時涵蓋模型本體與輸出 logits，但不含批次準備與取樣）。

*圖 4（見原文）：NVIDIA B300 上 tiny GEMM 在小批次顯著降低路由器延遲。採受控 CUDA-graph 量測，以訓練後權重與固定啟用值橫跨 49 層執行，不含 top-k 選取與編譯時間；此為純路由器計時，非端對端服務增幅。*

針對較大批次，我們轉向借力 BF16 Tensor Cores。若直接將路由器權重降轉成 BF16，會遺失決定專家挑選結果的關鍵數值資訊，因此我們改以三個 BF16 分量來表達每一個 FP32 權重：一個主導值加上兩個修正項。這種 BF16×3 拆解法在充分利用 Tensor Core 吞吐量的同時，保留了更多原始權重資訊。NVIDIA 以 cuTile 實作這支 kernel，預先準備好三個分量，並依批次大小動態調整計算策略。結合 tiny GEMM 與 cuTile 兩條路徑，路由器得以同時兼顧小批次解碼與大批次 prefill。

*圖 5（見原文）：NVIDIA GB300 上 32 至 16,896 tokens（K = 5,120；N = 256）區間內，cuTile BF16×3 與「轉型＋TF32」的效能對照。採輪換輸入 CUDA-graph 量測，包含執行期轉型與歸約，不含一次性權重拆解；此為純路由器計時，非端對端服務增幅。*

在另一套測試環境（4 張 GB300 GPU）中，cuTile 路由器依據併發請求數不同，讓 NVFP4 推論服務的整體吞吐量提升 2.9% 至 7.7%。我們也在 GB300 上與參考輸出核對數值精度：由於 BF16×3 會改變浮點數捨入方式，輸出本就不預期逐位元完全一致。另需注意，這項結果與前述 tiny GEMM 測試採用不同的基準線，不能直接相加計入總體增幅。

vLLM 與 TokenSpeed 同樣打造了專屬的 FP32 路由器 kernel：vLLM 將其小批次路由器 kernel 擴充以對應 Beam 的張量形狀；TokenSpeed 則依批次大小在三支 kernel 間動態切換，其中處理最大批次的那支也採用了專屬的三路 BF16 拆解策略。

### 減少層間搬運與重複運算

路由優化讓每個矩陣運算更貼合負載特性，而 kernel 融合則專門消除「運算與運算之間」的浪費。

當單一模型層切分到多張 GPU 上執行時，每張 GPU 會先算出局部結果，接著透過 all-reduce 彙整；之後 Beam 1.0 還要對結果做正規化、依模型深度縮放係數加回殘差流（residual stream），再為下一段運算做輸入正規化。若拆成各自獨立的運算，中間啟用值就會反覆進出記憶體。

我們的融合路徑把整串流程收攏在一起，一次產出更新後的殘差流與下一階段已正規化的輸入。對於適用的 BF16 MoE 路徑，它還會順手把 8 個被選中專家的本機輸出總和一併折疊進來。實作上必須嚴格遵循規定的縮放與捨入順序，且在專家後端已經完成加總時，避免重複合併結果。

這裡同樣需要看批次大小做取捨。NVFP4 路徑會在融合版與分離版的通訊及正規化實作之間動態挑選。在一組獨立的 4 張 GB300 GPU（TP4／EP1）NVFP4 服務對照測試中，於各併發等級下測得 0.6% 至 4.4% 的吞吐量提升（其中最小增幅已接近單次量測的自然波動）。

vLLM 與 TokenSpeed 也在同一處層間邊界進行融合：vLLM 透過 FlashInfer 的 multicast all-reduce，將兩次張量並行 all-reduce 直接折疊進正規化 kernel；TokenSpeed 則把 MNNVL all-reduce 與 SandwichNorm 融合成每個邊界僅需單次 kernel 啟動。

### 各引擎優化亮點

除了共用底層 kernel 外，四大推論引擎也各自為 Beam 打造了專屬強項。

#### SGLang

我們在 SGLang 中的優化聚焦於注意力投影、專家路由，以及層間通訊與正規化；藉由將 kernel 調整至符合 Beam 的張量形狀並融合運算，大幅減少重複記憶體存取。

我們在 SGLang 為 Beam 1.0 所做的多數工作，已分別詳述於本文各節：SGLang 完整搭載前述「橫跨不同批次大小的路由優化」與「減少層間搬運與重複運算」中的 FP32 路由器 kernel 與層間融合路徑，且皆已合併進上游主線（[#45254](https://github.com/sgl-project/sglang/pull/45254) 與 [#45256](https://github.com/sgl-project/sglang/pull/45256)）。SGLang 也支援讓草稿模型與注意力資料並行共同運作並與 Beam 共用 GPU 記憶體（詳見「推測解碼」一節）。在大規模部署上，SGLang 的 Unified Memory 讓單台伺服器能塞進更多請求，而 DEP＋MegaMoE 配置則拉高高併發吞吐量，再加上實驗性的 NVFP4 KV 快取，詳情都在「大規模部署 Beam 1.0」一節。更多細節亦可參考 [SGLang 發布文章](https://www.lmsys.org/blog/2026-10-16-beam)。

與早期實作相比，優化後的整套堆疊在 4 張 NVIDIA B300 GPU、32 筆併發請求下，輸出吞吐量提升了 27%，從每秒 2,238 提升到 2,850 tokens；單請求情境下的每輸出 token 中位數延遲（median time per output token）也從 5.43 毫秒降至 3.76 毫秒。

*圖 6（見原文）：採 NVFP4 權重、FP8 KV 快取與 mixed-chunk 排程的初步對照結果；隨機輸入約 6.5K–8K tokens、輸出 0.8K–1K tokens。圖表呈現單卡吞吐量與互動流暢度（1,000 / P90 每輸出 token 毫秒數），內文則報告總吞吐量與中位數延遲。優化前後各在同一權重檔上實測一次（與正式釋出權重檔的等價性尚未另行驗證），虛線僅連接實測點。*

上述前後對照量測的是整個整合堆疊（包含執行期改動）的綜合效果，而非單一 kernel 的獨立貢獻。

#### vLLM

我們與 vLLM 背後的 Inferact 團隊以及 NVIDIA 合作，讓 Beam 1.0 自首日起就能在 vLLM 中全速運行。Beam 的模型程式碼、DFlash2 草稿模型，以及 Beam 的推理與工具呼叫解析器皆已納入上游 vLLM。每一支 kernel 的細節可參閱 [vLLM 發布文章](https://vllm.ai/blog/2026-10-16-reflection-beam)。

##### 先求對，再求快

我們先將與內部堆疊完全對齊的參考版 Beam 1.0 移植到 vLLM，過程中重複使用 vLLM 既有的架構模組，或以純 PyTorch 實作新增元件。這階段多數心力都花在對齊數值捨入的位置——例如 Beam 1.0 是在 FP32 下完成正規化並捨入回 BF16 後，才乘上正規化權重，順序一旦顛倒就會導致輸出偏移。無論啟用張量並行、管線並行（pipeline parallelism）或專家並行，最差單一位置相對於參考實作的 KL 散度皆壓在 3e-3 以下，與單卡 eager 模式一致。

這份基線給了 Inferact 一個明確的優化對照基準。Inferact 團隊為 Beam 1.0 打造了一套代理式優化迴圈（agentic optimization loop）：由 AI 代理自動剖析模型瓶頸、撰寫融合 kernel，並針對團隊設定的驗收門檻逐一跑基準測試；唯有速度更快、且嚴格維持基線捨入行為的 kernel 才會被保留下來。

- **正規化邊界**：以單一 kernel 完成 post-norm、縮放殘差相加與下一個 pre-norm；啟用張量並行時，同一支 kernel 還一併包辦 all-reduce 與 MoE 最後的專家加總。
- **注意力層**：單一 kernel 一次完成 Q/K 正規化、RoPE 或 SSMax 以及寫入 KV 快取；QKV 與 attention-gate 投影則合併成單一矩陣乘法。
- **路由器**：以低延遲 FP32 GEMM 負責小批次路由計算。

NVIDIA 則另外補上了注意力輸出閘控與 MoE（見下段）的 CuTe DSL kernel。

下表比較 8 張 NVIDIA GB200（TP8）上，vLLM 純 PyTorch 基線與優化後的單步耗時（欄位依序為 PyTorch 基線、優化後）：

| 測試項目（8× NVIDIA GB200，TP8） | PyTorch 基線 | 優化後 |
| --- | --- | --- |
| Batch-1 解碼單步耗時 | 8.95 ms | 3.30 ms（2.7×） |
| Prefill（8 筆提示詞 × 2K tokens） | 328 ms | 176 ms（1.87×） |

*表 2：vLLM 上 PyTorch 基線與優化後模型的單步耗時比較（8× GB200，TP8）。*

##### vLLM 中的 DEP＋MegaMoE

後文「大規模部署 Beam 1.0」將詳述 DEP 配置與 MegaMoE。在 vLLM 中，NVIDIA 為 Beam 整合了 FlashInfer 的 NVFP4 MegaMoE，並將 MoE 最終歸約與跨卡通訊及下一個正規化層融合，使 DEP 模式下仍能完整保留上述正規化融合優勢。

在 4 張 GB300 GPU 上處理 32K token 提示詞時，DEP＋MegaMoE 的 prefill 吞吐量達到 TP4 的 1.71 倍（每秒 168.8K 輸入 tokens 對 98.7K）。與 SGLang 的選型原則相同：高併發、prefill 密集型流量選 DEP；追求低延遲則選 TP4。

##### vLLM 中的草稿模型

我們親手將草稿模型整合進 vLLM：

- 在正常前向傳遞期間，Beam 1.0 直接將草稿模型所需讀取的 5 層隱藏狀態交給它。
- 草稿模型直接共用 Beam 的詞嵌入層與 LM head，不必另行載入複本。
- 透過單一次矩陣乘法，一次算出草稿模型全部 5 層所需的上下文 keys 與 values。

接著 Inferact 融合了草稿模型每步的細碎運算，並把整個草擬步驟納入 CUDA graphs，讓起草成本相較於 Beam 1.0 的驗證前向微乎其微。草稿模型同時支援 FP8 KV 快取，可順暢搭配採用 FP8 KV 的目標模型。

vLLM 還為草稿模型加入了自適應驗證（adaptive verification）：它不再每步傻傻驗證全部 7 個草擬 token，而是根據草稿模型自身的機率分佈，預估哪些 token 較有機會被接受，只驗證值得花算力的部分。在 8 卡張量並行的 SPEED-Bench 上，低併發時表現持平，但在 32 筆併發請求時將吞吐量拉高 6.9%，128 筆併發時更提高 10.8%。其決策邏輯詳見 [vLLM 自適應驗證技術文](https://vllm.ai/blog/2026-10-14-adaptive-verification-online-estimator)。

在 AgentX 上，無論我們測試哪個負載等級，草稿模型都讓 Beam 1.0 變得更快。下表比較 1、32、96 個併發工作階段下，關閉與開啟草稿模型的表現（欄位依序為併發工作階段數、P90 單一使用者速度、單卡輸出吞吐量）：

| 併發工作階段數 | P90 單一使用者速度（tok/s） | 單卡輸出吞吐量（tok/s） |
| --- | --- | --- |
| 1 | 228 → 351（1.54×） | 41 → 53（1.30×） |
| 32 | 84 → 142（1.70×） | 287 → 370（1.29×） |
| 96 | 32 → 50（1.58×） | 578 → 913（1.58×） |

*表 3：vLLM 上草稿模型於 AgentX 1、32、96 個併發工作階段的表現；每格呈現「關閉 → 開啟」草稿模型。AgentX 包含提示詞處理，而草稿模型無法加速該階段。測試環境：Beam 1.0 NVFP4、4 張 GB300 GPU、TP4、FP8 KV 快取、每次草擬 7 個 tokens、temperature 1.0。*

#### TokenSpeed

在 NVIDIA 支援下，TokenSpeed（LightSeek Foundation）自首日起便在兩組 GB200 計算匣（tray，共 8 張 GPU）上以 NVFP4 權重檔提供 Beam 1.0 服務。其[發布文章](https://lightseek.org/blog/tokenspeed-reflection-beam.html)也重點展示了長上下文服務的優化成果：

- **KV 快取分組（KV cache groups）**：將 43 個滑動視窗層拆成較小的群組後，每張 GPU 每個 token 的 KV 記憶體占用從 21.5 KiB 驟降至 7.0 KiB，在開啟草稿模型的情況下，同一塊記憶體池可容納 3.07 倍的 token 數。
- **混合 prefill 與 decode**：讓長提示詞與進行中的解碼在同一步內並行處理。當 150K token 的長提示詞湧入時，輸出端出現的最長停頓時間從 21.4 秒銳減至 0.135 秒。
- **完整 1M token 上下文**：無論是否開啟草稿模型，最長達 1,045K tokens 的提示詞皆通過 Passkey 檢索測試。

#### TensorRT-LLM

我們與 NVIDIA 攜手將 Beam 1.0 帶上 TensorRT-LLM，在 4 張 NVIDIA GB300 GPU 上以 NVFP4 權重檔搭配 FP8 KV 快取提供完整 1M token 上下文服務。主要亮點包括：

- **全程駐留 GPU 的路由計算（GPU-resident routing）**：Beam 的 top-8 路由搭配分組 NVFP4 GEMM 完全在 GPU 內執行，並忠實保留模型的專家合併順序與捨入行為。這讓系統能啟用 CUDA graphs 與重疊排程（overlap scheduling）；搭配 DFlash2 開啟時，單請求吞吐量比基線實作暴增 4.2 倍。
- **DFlash2 草稿模型**：在 TensorRT-LLM 的推測解碼引擎中每步草擬 7 個 tokens。在輸出 128 tokens 的 GSM8K 測試上，單請求吞吐量從 56 躍升至 178 tok/s，batch size 32 時更從 1,171 拉升至 2,447 tok/s。

## 推測解碼

量化與 kernel 優化能讓每一步解碼更省資源，但每走一步依然只吐出一個 token。

解碼大型混合專家（MoE）模型本質上受限於記憶體頻寬（memory-bound），導致 GPU 絕大多數的運算能力都在空轉。推測解碼正是為了榨乾這些閒置算力：先由一顆小型草稿模型一次提出多個候選 token，再交給 Beam 1.0 在單一次前向傳遞中同時驗證。驗證階段採用拒絕取樣（rejection sampling），能精確保留 Beam 原本的輸出機率分佈，因此加速完全不損及生成品質。

我們隨 Beam 1.0 一併開源了基於 DFlash2 打造的草稿模型 [reflection/Beam-1.0-501B-A23B-DFlash2](https://huggingface.co/reflection/Beam-1.0-501B-A23B-DFlash2)，同時相容 BF16、FP8 與 NVFP4 權重檔。僅看解碼階段，它讓單請求生成加速 1.96 倍至 3.03 倍，在 32 筆併發請求下仍能加速 1.89 倍至 2.75 倍。

### Beam 1.0 的推測解碼運作流程

每一輪分為兩個步驟（見原文圖 7）：草稿模型在一次前向傳遞中提出 7 個候選 token；接著 Beam 1.0 在一次前向傳遞中全數檢查，保留直到第一個出現分歧之前的 token，並在該處補上一個自己生成的 token。這套作法帶來的額外開銷極小：草擬一次僅需 0.8 至 2.4 毫秒，相較之下 Beam 1.0 的單次驗證前向需要 11 至 35 毫秒。

*圖 7（見原文）：單輪草擬與驗證示意（以單字代表 token）。Beam 保留草稿模型在第一個分歧字（「known」）之前的所有字，並補上自己的字（「also」），讓單次 Beam 前向一次產出 5 個 tokens，而非原本的 1 個。*

### 圍繞 Beam 量身打造的草稿模型

這顆草稿模型是一顆 1.93B 參數的區塊擴散模型（block-diffusion model）。它不是逐個自回歸猜測 token，而是在單次前向傳遞中一次生成整個區塊，並直接讀取 Beam 自身的內部表徵：

- 內部 5 層 Transformer 在區塊內執行雙向注意力（bidirectional attention），同時關注來自 Beam 5 個層級（即 Beam 全域注意力層的輸入）的隱藏狀態。
- 直接沿用並凍結 Beam 原本的詞嵌入層與輸出頭。
- 上下文注意力上限鎖定在 4,096 token 視窗，確保無論對話上下文拉到多長，草擬成本都維持恆定。

*圖 8（見原文）：每輪由草稿模型以 Beam 的隱藏狀態作為上下文，一次填補 7 個遮罩位置；Beam 1.0 單次前向驗證草稿，並把已保留 token 對應的 Beam 隱藏狀態延伸進草稿模型上下文，供下一輪使用。*

### 訓練細節

鎖定 4,096 token 視窗自然引發訓練階段最核心的疑問：只看得到局部上下文的草稿模型，進入超長代理工作流深處時是否還能維持準確？開發實驗的答案是肯定的。一顆僅用 8K token 序列訓練的草稿模型，在 4K 至 8K 上下文處每個 16 token 區塊平均被接受 4.70 個 tokens，而在 64K 以上反倒微升至 5.02 個 tokens。額外加入專屬長上下文訓練階段僅帶來 1.6% 至 3.8% 的增益，因此我們讓該階段保持精簡。

由於草稿模型學習的是預測 Beam 自身的輸出，訓練資料全數來自 Beam 寫出的文本：包含正式釋出權重檔對開源 PerfectBlend 混合資料集全部 1.4M 條提示詞的回覆，以及產出 Beam 的線上策略蒸餾（on-policy distillation）階段中間權重檔的執行軌跡（rollouts）。這些 rollouts 雖僅屬「近似 on-policy」，卻完整覆蓋 Beam 1.0 上線後面臨的代理與推理任務。在早期固定資料預算的消融實驗中，混入 42% rollouts 的資料配方比單純使用 PerfectBlend 多接受 9.9% 的草擬 token，在代理軌跡上更躍升 21%。後續以正式釋出權重檔重新生成 rollouts 並未帶來額外幫助。整套草稿模型使用 SpecForge 分支，共花費約 3.4K B300 GPU 小時完成訓練。

### 為真實服務速度拿捏規模

更高的接受長度不必然等於更快的線上服務，因為每多草擬一個 token，驗證時都要多花算力。兩項實測結果定調了最終釋出規格：

- **層數深度**：將 5 層增至 8 層雖讓服務時的接受 token 數多出 1.2%，但參數膨脹 60% 換來的端對端加速卻只有 0.5%，幾乎落在雜訊範圍內。因此正式版採用 5 層。
- **區塊大小**：每次驗證 8 個位置而非 16 個，會使接受長度減少 5% 至 15%。然而靠後的位置本來就極少被接受，卻個個都在吃算力，因此在 12 組工作負載與併發設定中，服務區塊設為 8 在多達 11 組裡都更快。以對話場景為例，單請求加速比從 1.63 倍跳升至 1.93 倍，128 併發時更從 1.46 倍拉高至 2.00 倍。

因此，我們讓草稿模型以區塊大小 16 訓練、線上以區塊大小 8 提供服務。用大區塊訓練的草稿模型切到小區塊服務幾乎沒有損失，反之則不然，這也為日後依需求微調服務區塊大小保留了彈性。

### 實測成效

在 4 張 B300 GPU 上執行 Beam 1.0 NVFP4 並每步草擬 7 個 tokens，橫跨數學、程式、長上下文與對話共 1,562 輪實測，草稿模型在取樣模式下達到 4.38 的平均接受長度，貪婪解碼（greedy decoding）下更達 4.64（理論上限為 8）。換言之，Beam 1.0 平均每跑一次前向傳遞就能產出超過 4 個 tokens，而不是原本的 1 個。

*圖 9（見原文）：1 筆請求與 32 筆併發請求下，開啟草稿模型的解碼加速倍率對照。*

下表列出五項代表性基準測試的平均接受長度（欄位依序為基準測試、取樣平均接受長度、貪婪解碼平均接受長度）：

| 基準測試 | 平均接受長度（取樣） | 平均接受長度（貪婪解碼） |
| --- | --- | --- |
| GSM8K | 5.60 | 5.88 |
| MATH-500 | 5.05 | 5.39 |
| HumanEval | 4.58 | 4.68 |
| MBPP | 4.19 | 4.32 |
| MT-Bench | 3.93 | 4.11 |

*表 4：各基準測試的平均接受長度——亦即 Beam 1.0 單次前向傳遞平均產出的 token 數（上限為 8）。測試環境：Beam 1.0 NVFP4、4 張 B300 GPU 搭配正式版草稿模型、每步草擬 7 個 tokens、單請求最多生成 4,096 tokens；取樣執行採 temperature 1 與 top-p 0.99。*

接受長度與加速倍率在數學和程式任務表現最亮眼（後續 token 結構較可預測），在開放式閒聊則相對保守。即便進入長上下文代理任務，表現依然穩固：在 DeepSWE 寫碼軌跡上，從 16K 到 128K token 上下文區間，接受長度始終穩守在 4.2 至 4.6 之間。完整訓練配方與消融實驗見 Beam 1.0 技術報告第 4.6 節。

*圖 10（見原文）：DeepSWE 代理寫碼輪次中，接受長度隨提示詞長度的變化趨勢。*

原文圖 11 呈現更貼近真實上線場景的效果：在 4 張 GB300 GPU 上跑 AgentX 基準測試，端對端重播真實多輪寫碼代理工作階段（包含提示詞處理），比較開啟與關閉草稿模型的落差。

*圖 11（見原文）：AgentX 重播測試中，開啟與關閉草稿模型的單卡吞吐量對 P90 單一使用者速度比較（Beam 1.0 NVFP4、4 張 GB300 GPU、7 個草擬 tokens、FP8 KV 快取）。*

從 1 到 96 個併發工作階段，在我們量測的每一個併發等級上，單一使用者速度與單卡吞吐量雙雙提升。

### 在你的引擎中啟用草稿模型

vLLM、SGLang、TokenSpeed 與 TensorRT-LLM 皆已支援將草稿模型與 Beam 並行部署。只要在各引擎配方的啟動指令加上以下參數即可開啟，也可關閉以在自家流量上做 A/B 對照。

#### vLLM

下方參數可同時開啟 DFlash2 草稿模型與 vLLM 的自適應驗證：

```bash
--speculative-config '{"method": "dflash", "model": "reflection/Beam-1.0-501B-A23B-DFlash2", "num_speculative_tokens": 7, "attention_backend": "FLASH_ATTN", "enable_adaptive_verification": true}'
```

完整配方：[vLLM Beam 配方](https://recipes.vllm.ai/reflection/Beam-1.0-501B-A23B)

#### SGLang

SGLang（RadixArk）支援讓草稿模型與 Beam 共用 GPU 記憶體，並可與注意力資料並行同時啟用：

```bash
--enable-unified-memory \
  --speculative-algorithm DFLASH \
  --speculative-draft-model-path reflection/Beam-1.0-501B-A23B-DFlash2 \
  --speculative-draft-attention-backend trtllm_mha \
  --speculative-num-draft-tokens 8
```

完整配方：[SGLang Beam 實戰手冊](https://docs.sglang.io/cookbook/autoregressive/Reflection/Beam-1_0#hw=b300&strategy=low-latency&quant=nvfp4)

#### TokenSpeed

TokenSpeed（LightSeek Foundation）將整套草擬與驗證區塊作為單一 CUDA graph 重播執行，其配方會把 Beam 部署在兩台 4 卡 GB200 節點上，組成單一 TP8 副本：

```bash
--speculative-algorithm DFLASH \
  --speculative-draft-model-path <drafter-checkpoint-dir> \
  --drafter-attention-backend trtllm
```

完整配方：[TokenSpeed Beam 配方](https://lightseek.org/tokenspeed/recipes/models#beam)

#### TensorRT-LLM

TensorRT-LLM 在推測解碼引擎中結合 decode CUDA graphs 與重疊排程運行草稿模型；其配方在 4 張 GB300 GPU 上以單一 TP4 副本部署 Beam，並於 YAML 設定檔配置草稿模型（目前驗證僅支援貪婪解碼）：

```yaml
speculative_config:
  decoding_type: DFlash
  max_draft_len: 7
  speculative_model: <drafter-checkpoint-dir>
  attention_backend: TRTLLM
```

完整配方：[TensorRT-LLM Beam 部署指南](https://nvidia.github.io/TensorRT-LLM/latest/deployment-guide/deployment-guide-for-beam-on-trtllm.html)

#### 實務建議

- **每步草擬 7 個 tokens**：vLLM 與 SGLang 配方皆採此設定（即區塊大小 8），實測速度優於完整 16 token 區塊。
- **務必用真實提示詞跑壓測**：許多推論壓測工具預設灌入隨機 token，沒有任何草稿模型猜得中隨機字串，只會暴露草稿開銷、看不到加速紅利。
- **預留些許記憶體空間**：TP4 部署下，草稿模型每張 GPU 約額外占用 1.7 GB，再加上本身的小型快取。
- **微調版 Beam 變體的遷移性**：因為草稿模型讀取的是目標模型的隱藏狀態，在同源權重檔之間遷移效果極佳——在同基礎模型衍生的兩個 RL 權重檔之間切換，取樣接受長度僅下降 1%。若是大幅度微調的模型，建議以該模型的輸出接續訓練草稿模型。

草稿模型已公開於 [Hugging Face](https://huggingface.co/reflection/Beam-1.0-501B-A23B-DFlash2)，更多訓練配方與消融細節請參閱 [Beam 模型技術報告](https://reflection.ai/documents/beam-model-tech-report)。

## 大規模部署 Beam 1.0

更省算力的 kernel 與草稿模型讓單筆請求跑得更快；但要服務大量使用者，還取決於單台伺服器能同時塞進多少請求，以及負載劇烈變化時系統扛不扛得住。Beam 的兩項架構設計在此至關重要：

- **混合注意力（Hybrid attention）**：Beam 共 52 層中，有 43 層採用 512 token 滑動視窗，其餘 9 層才是需要保留整段上下文 KV 的全域層。
- **稀疏混合專家（Sparse MoE）**：每個 MoE 層包含 256 個專家，每個 token 僅啟用其中 8 個。

本節介紹我們與 SGLang 團隊（RadixArk）及 NVIDIA 合作的三項大規模部署工程：讓兩種 KV 快取共用單一記憶體池的 Unified Memory、面向高吞吐量的 DEP＋MegaMoE 並行配置，以及仍處實驗階段、以 4 位元儲存 KV 的 NVFP4 KV 快取。除非特別註明，以下數據皆測自 B300 GPU 上的 SGLang；vLLM 與 TokenSpeed 各自的部署優化已詳述於前述「各引擎優化亮點」。

若要搭配 KV 感知路由（KV-aware routing）與 Prefill/Decode 分離進行大規模部署，可參考 [NVIDIA Dynamo 配方](https://docs.nvidia.com/dynamo/dev/recipes/beam-1-0-501b)。

### Unified Memory：用單一 KV 池應對所有流量型態

同一筆請求在兩種注意力層消耗的記憶體天差地遠：在滑動視窗層，它最多只需要 576 個 tokens 的 KV（最後 512 tokens 向上對齊 64 token 分頁）；在全域層卻必須存下整段上下文。因此，兩者各自的記憶體需求比例完全取決於流量型態。

在 Unified Memory 問世前，SGLang 會替混合架構模型切出兩個固定大小的 KV 池，由 `--swa-full-tokens-ratio` 決定比例，預設值會把 79% 的 KV 記憶體劃給滑動視窗層。但真實流量的需求差異極大，下表比較三種典型流量與預設切分（欄位依序為流量類型、上下文型態、滑動視窗層實際所需 KV 占比）：

| 流量類型 | 上下文型態 | 滑動視窗層所需 KV 記憶體占比 |
| --- | --- | --- |
| 數學推理 | 約 400 tokens 輸入、約 4K 輸出 | 約 53% |
| 基準測試 | 8K 輸入、1K 輸出 | 28% |
| 寫碼代理 | 每輪約 60K 輸入、約 100 輸出 | 9% |
| 預設切分 | — | 79% |

*表 5：三種流量型態下滑動視窗層實際所需的 KV 記憶體占比，對照 SGLang 預設切分。*

線上流量的組成無法事先預知，任何固定比例終究是在盲猜；一旦其中一池塞滿，就算另一池還空著大半記憶體，新請求也完全借用不到。

SGLang 的 [Unified Memory](https://www.lmsys.org/blog/2026-11-11-unified-memory) 將兩個獨立池整合成單一緩衝區：全域層 KV 從一端往內長，滑動視窗 KV 從另一端往內長，彼此按當下流量彈性取用。草稿模型的 KV 也直接存放在全域層 KV 的同一格位中，連草稿模型都不必再單獨估算池容量。既有的比例參數如今僅用於啟動時計算緩衝區總大小；只要加上 `--enable-unified-memory` 即可啟用（前述 SGLang 草稿模型參數已內含此選項）。

*圖 12（見原文）：不同上下文長度下，單台伺服器 KV 記憶體可容納的最大併發請求數（4× B300、TP4、BF16 KV 快取、關閉草稿模型）。*

人工調校出來的固定比例，只有在當初鎖定的上下文長度才表現得宜；Unified Memory 則完全無需調參，就能在每一個長度都追平甚至超越最佳固定比例。與預設切分相比，它能塞進 4.7 倍的 75K token 請求；即便開啟 DFlash2 草稿模型，75K token 請求容量也從獨立池的 44 筆大幅拉升至 Unified Memory 的 150 筆（達 3.4 倍）——草稿模型本身約消耗三分之一的容量，因為每個 token 同時也得保存草稿 KV。

回到真實流量，這份容量餘裕會直接兌現成延遲下降。我們重播 64 場真實錄製的寫碼代理工作階段，完整保留各輪之間等待工具呼叫的停頓時間，在相同 GPU 記憶體預算下比較「預設比例的獨立池」與「Unified Memory」（欄位依序為指標、獨立池、Unified Memory、變化幅度）：

| 代理重播指標（64 個工作階段） | 獨立池 | Unified Memory | 變化 |
| --- | --- | --- | --- |
| 中位數首字延遲（TTFT） | 688 ms | 462 ms | −33% |
| P90 首字延遲（TTFT） | 2.8 s | 1.2 s | −58% |
| 前綴快取命中率 | 87% | 95% | +8 個百分點 |

*表 6：相同 GPU 記憶體下，以預設比例獨立池與 Unified Memory 重播 64 場錄製寫碼代理工作階段的實測對照。*

採獨立池時，只要遇上一波高峰把全域層池塞爆，正在等待工具回傳的工作階段上下文就會被驅逐，下一輪回來只得把整段提示詞重算一遍；換成單一共用池後，這些上下文就能穩穩留在快取裡。

Unified Memory 在 SGLang 中仍標示為實驗性功能，尚有少數組合未支援，例如同時啟用 PD 分離與推測解碼。其設計架構與目前限制詳見 [LMSYS 技術文章](https://www.lmsys.org/blog/2026-11-11-unified-memory)。

### DEP＋MegaMoE：為高吞吐量而生的並行配置

手上有 4 張 GPU 時，Beam 的每一層有兩種切法：

- **TP4（張量並行）**：每一層均切四份，每張 GPU 負責四分之一的注意力頭與每個專家的四分之一，因此每筆請求都在全部 4 張 GPU 上共同執行；注意力與 MoE 結束後各做一次 all-reduce 彙整結果。
- **DEP（資料並行注意力＋專家並行）**：注意力依請求切分，每張 GPU 獨立跑完四分之一請求的完整注意力，完全零通訊；MoE 則依專家切分，每張 GPU 完整持有 64 個專家，每個 token 依路由派送給持有其 8 個專家的 GPU，算完再送回。

這段跨 GPU 的 token 派送與回傳，正是 MegaMoE 發揮威力的地方。由 NVIDIA 在 [FlashInfer](https://github.com/flashinfer-ai/flashinfer) 中實作的 MegaMoE，將 token 派送（dispatch）、專家運算與結果合併（combine）全部融合進單一 kernel，讓 token 透過 NVLink 傳輸的同時，專家運算也能同步推進。

*圖 13（見原文）：相同 4 張 GPU 上 TP4 與 DEP 的運作差異。TP4 讓每張 GPU 承擔每筆請求的四分之一；DEP 讓每張 GPU 負責自家請求的完整注意力，並為所有人的 token 執行完整專家運算。*

為看清效能紅利究竟從何而來，我們在 512 筆併發請求（8K 輸入／1K 輸出）下逐項疊加元件進行消融測試（欄位依序為配置、單卡輸出吞吐量、相對 TP4 增幅）：

| 配置（512 併發請求，8K 輸入／1K 輸出） | 單卡吞吐量（tok/s） | 相對 TP4 |
| --- | --- | --- |
| TP4 | 1,817 | — |
| ＋資料並行注意力 | 1,870 | +3% |
| ＋單卡完整專家（all-gather 交換） | 2,012 | +11% |
| ＋MegaMoE 融合 all-to-all（DEP＋MegaMoE） | 2,345 | +29% |

*表 7：在 512 併發請求（8K 輸入／1K 輸出）下，逐步加入 DEP＋MegaMoE 各元件後的單卡吞吐量變化。*

超過一半的增幅都來自 MegaMoE，而且紅利主要體現在提示詞處理階段：單次 16K token 的 prefill 步驟，TP4 需耗時 174 毫秒，DEP＋MegaMoE 只要 109 毫秒；至於解碼步驟，兩種配置的耗時則相差無幾。

*圖 14（見原文）：4 張 B300 上 8K 輸入／1K 輸出情境下，單卡輸出吞吐量隨併發請求數的變化曲線；虛線代表改用 all-gather 交換而非 MegaMoE 的專家並行配置。*

哪種配置比較快，完全看負載決定：約 64 筆併發請求以下由 TP4 領先，128 筆以上則由 DEP＋MegaMoE 超車。若只有單筆請求，DEP 在注意力階段會讓 4 張 GPU 中的 3 張閒置，單卡吞吐量直接腰斬。另外，若代理流量的提示詞幾乎都已命中快取，沒有太多 prefill 工作可供 MegaMoE 加速，TP4 依然會保持優勢。

正因如此，[SGLang Beam 1.0 實戰手冊](https://docs.sglang.io/cookbook/autoregressive/Reflection/Beam-1_0)提供了兩套配方：低延遲用「TP4＋DFlash2 草稿模型」，高吞吐用「DEP＋MegaMoE」。SGLang 也已打通草稿模型與資料並行注意力的整合，兩者亦可搭配併用。

#### 實務建議

- **依負載挑選配方**：互動式服務以及高前綴快取命中率的代理流量選 TP4；高併發且以提示詞處理為主的服務選 DEP＋MegaMoE。
- **依個別注意力節點（attention rank）規劃 CUDA graphs 尺寸**：啟用資料並行注意力後，每張 GPU 只會看到整台伺服器約四分之一的請求；批次一旦超過 `--cuda-graph-max-bs-decode`，就會退回無 CUDA graphs 模式而大幅掉速。
- **留意長提示詞的首字延遲上升**：資料並行注意力會縮減每張 GPU 分配到的分段預填（chunked-prefill）大小，導致長提示詞的 TTFT 略高。

### 實驗性功能：NVFP4 KV 快取

面對超長上下文，真正卡住伺服器併發上限的往往不是算力，而是 KV 快取容量。因此我們實測將 KV 快取存成 NVFP4 格式：4 位元數值加上每 16 個數值共用一個 FP8 縮放因子，平均每個值僅占 0.5625 位元組（相較 FP8 為 1 位元組），讓相同記憶體可多塞進 1.78 倍的 tokens。

要讓混合架構模型用上這套技術，我們在 SGLang 實作了三項改動：

- **讓混合池支援 NVFP4（[#49928](https://github.com/sgl-project/sglang/pull/49928)）**：修正先前混合滑動視窗模型加上 `--kv-cache-dtype nvfp4` 啟動即崩潰的問題。
- **4over6 縮放搜尋（[#51031](https://github.com/sgl-project/sglang/pull/51031)）**：預設量化器固定把每個區塊的最大值對應到 4 位元網格頂端的 6；加上 `--nvfp4-kv-scale-search 4over6` 後，系統也會嘗試對應到 4，並保留重建誤差較低的那組結果。
- **滑動視窗層維持 FP8（[#51638](https://github.com/sgl-project/sglang/pull/51638)）**：透過 `--swa-kv-cache-dtype fp8_e4m3`，讓 43 個滑動視窗層維持 FP8，僅把承載長上下文的 9 個全域層壓成 NVFP4——我們稱之為「混合配置（mixed layout）」。

**精度實測。** 我們在開啟 1M token 上下文的 Beam 1.0 上，橫跨從短到長共五項基準測試，比較五種 KV 快取配置（其中 Mixed 在全域層套用 4over6）。下表呈現各配置相對於 FP8 的全域層容量倍數與各項評測分數（%），欄位依序為 KV 快取、容量倍數、GSM8K、LiveCodeBench v6（LCB v6）、LongBench v2、Terminal-Bench 2.1（TB 2.1）與 DeepSWE：

| KV 快取 | 容量（相對 FP8） | GSM8K | LCB v6 | LongBench v2 | TB 2.1 | DeepSWE |
| --- | --- | --- | --- | --- | --- | --- |
| BF16 | 0.5× | 96.5 | 88.3 | 67.2 | 78.4 | 42.7 |
| FP8 | 1.0× | 96.2 | 87.5 | 67.2 | 79.4 | 41.8 |
| Mixed | 1.42× | 96.6 | 87.8 | 67.0 | 78.4 | 40.5 |
| NVFP4＋4over6 | 1.78× | 96.2 | 87.7 | 66.8 | 76.5 | 39.2 |
| NVFP4 | 1.78× | 96.5 | 87.3 | 66.5 | 77.7 | 36.4 |

*表 8：Beam 1.0 於 1M token 上下文下五種 KV 快取配置的基準分數（%）；容量欄為各配置相對 FP8 可容納的全域層 token 倍數。除 GSM8K 外，其餘皆於滑動視窗比例 0.1 的 TP4 伺服器執行（BF16 為早期跑分，FP8 與各 NVFP4 配置為並排實測）。題量與取樣數：GSM8K 1,319 題（貪婪解碼）、LiveCodeBench v6 454 題（各取樣 8 次）、LongBench v2 503 題、Terminal-Bench 2.1 89 項任務、DeepSWE 113 項任務（後三者各取樣 16 次）。*

前四項基準測試幾乎拉不開各格式差距：GSM8K 差距落在貪婪解碼約 ±4 題的雜訊範圍內；LiveCodeBench v6 與 LongBench v2 各配置與 BF16 皆在約 1 分以內，沒有任何信賴區間排除零；Terminal-Bench 2.1 分數落在 76.5 至 79.4 之間，且看不出與精度高低有關的排序。即便 LongBench v2 的提示詞動輒數十萬 tokens，光靠單次超長提示詞也測不出 NVFP4 的破綻。

真正照出落差的是 DeepSWE——它的任務動輒連續跑約 100 輪，模型必須不斷根據自己先前的輸出採取下一步行動。我們逐題比對各配置，並透過任務層級拔靴法（bootstrap）計算相對於 FP8 的 95% 信賴區間（欄位依序為 KV 快取、DeepSWE 相對 FP8 分數與 95% 信賴區間、DeepSWE 相對底線的 KL 散度）：

| KV 快取 | DeepSWE 相對 FP8（95% CI） | DeepSWE 超出底線的 KL 散度 |
| --- | --- | --- |
| FP8 | — | 0.004 |
| Mixed | −1.3［−4.9, +2.2］ | 0.012 |
| NVFP4＋4over6 | −2.5［−5.9, +0.8］ | 0.023 |
| NVFP4 | −5.3［−9.1, −1.7］ | 0.028 |

*表 9：各 KV 快取配置於 DeepSWE 相對於 FP8 的分數落差，附 95% 拔靴法信賴區間。*

純 NVFP4 比 FP8 少了 5.3 個百分點，而 FP8 仍穩穩落在與 BF16 的雜訊範圍內。這種掉分並非系統崩潰型的失誤模式：NVFP4 的軌跡長度與停止原因都和 BF16 一致，只是在漫長多輪工作階段裡，模型接連做出稍微遜色一點的決策。加上 4over6 與改採混合配置後，絕大多數分數落差便按精度高低依序收復。

**多出來的空間何時派上用場。** 我們在 4 張 B300 的單台 TP4 伺服器上，以預設滑動視窗比例 0.8、隨機輸入、1,024 輸出 tokens 並關閉 radix 快取進行壓測（因 NVFP4 尚未支援 Unified Memory，此處使用獨立池）。每台伺服器在 FP8 下可容納 7.57M 個全域層 tokens，NVFP4 則高達 13.46M——換算成請求數，32K 長度為 224 筆對 398 筆、160K 為 45 筆對 81 筆、1M 為 7 筆對 12 筆。讓兩種格式各自塞滿最大可承載的請求數後，實測總解碼吞吐量如下（欄位依序為輸入長度、FP8、NVFP4、變化幅度）：

| 輸入長度 | FP8 | NVFP4 | 變化 |
| --- | --- | --- | --- |
| 32K | 11,903 tok/s（224 筆請求） | 17,234 tok/s（398 筆請求） | +45% |
| 160K | 3,102 tok/s（45 筆請求） | 3,609 tok/s（81 筆請求） | +16% |
| 1M | 669 tok/s（7 筆請求） | 971 tok/s（12 筆請求） | +45% |

*表 10：單台 TP4 伺服器（4× B300、1,024 輸出 tokens）在 FP8 與 NVFP4 KV 快取各自塞滿最大請求數時的峰值總解碼吞吐量。*

*圖 15（見原文）：NVFP4 額外容量換來的實質紅利（單台 TP4 伺服器 4× B300、1,024 輸出 tokens）；長條呈現 NVFP4 相較 FP8 在同時運行請求數與解碼吞吐量上的增幅。*

吞吐量的增幅小於請求數的增幅，因為批次變大後每筆請求各自的解碼速度會變慢。在超長上下文情境下，調小滑動視窗比例更能放大效益：把比例設成 0.1 時，FP8 可塞下 23 筆 1M token 請求，NVFP4 則能容納 42 筆。

NVFP4 同時大幅壓縮存放在 GPU 外部的工作階段體積。在叢集級 KV 儲存庫中，一筆 512K token 工作階段在 FP8 下需占 10.1 GB，改用混合配置後驟降至 5.85 GB——每 TB 可多存 1.7 倍工作階段，重新載入時要搬運的位元組數也少了 1.7 倍。由於滑動視窗層本來只存一個視窗大小，混合配置幾乎完整守住了全 NVFP4 所帶來的 4.42 GB 省空間效益（註：這些容量為依 KV 佈局推算之理論大小，非實測儲存系統數據）。

**代價是什麼。** 若把同時執行的請求數固定在相同水準，NVFP4 並不比較快。單請求情境下，它比 FP8 慢 1% 至 7%，TTFT 略高 1.0% 至 2.7%；在 FP8 的最大併發數下，速度則落在比 FP8 慢 4% 到快 9% 之間。原因在於 Beam 52 層裡有 43 層無論上下文多長都只讀 512 個 tokens，KV 位元組減半對單步讀取省下的時間有限。唯一例外是「大量超長請求」：在 1M token 長度、滑動視窗比例 0.1、與 FP8 同樣承載 23 筆請求時，NVFP4 解碼反倒快了 23.6%（1,146 對 927 tok/s），因為此時每一步都得把每筆請求的整段全域 KV 全部讀過一遍。至於 4over6 縮放搜尋，則未帶來任何可量測的效能損耗。

#### 實務建議

- **用 NVFP4 KV 是為了換容量，不是為了求快**：如果 KV 池不是你的瓶頸，FP8 一樣快甚至更快。
- **跑代理任務請選混合配置＋4over6＋低滑動視窗比例**：混合配置在比例 0.1 時能保留 FP8 1.42 倍的容量，若留在預設 0.8 則只剩 1.10 倍。這套配置須搭配 `trtllm_mha` 注意力後端：

```bash
--kv-cache-dtype nvfp4 --nvfp4-kv-scale-search 4over6 \
  --swa-kv-cache-dtype fp8_e4m3 --swa-full-tokens-ratio 0.1 \
  --attention-backend trtllm_mha
```

**還有哪些拼圖未完成。** 要讓 NVFP4 KV 正式走進生產環境，它必須在今日 FP8 KV 能跑的每一個環節都無縫運作。由於每 16 個數值都帶著專屬縮放因子，這些縮放因子必須跟著 KV 一起到處移動：

- **Unified Memory**：在共用池中納入 NVFP4 區域，如此滑動視窗層就能按每筆請求只占一個視窗，混合配置不必手動調比例也能逼近全 NVFP4 的容量。
- **HiCache**：將 KV 連同縮放因子一併卸載至主機記憶體或外部儲存，並能完整載回。
- **PD 分離（PD disaggregation）**：將縮放因子緩衝區連同不同形狀的 KV 分頁，從 prefill 節點傳輸至 decode 節點。
- **DFlash2**：為草稿模型被接受的 token 寫入對應 NVFP4 縮放因子，讓 NVFP4 KV 與 DFlash2 能同時啟用。
- **底層 kernel**：讓解碼直接輸出 BF16 以省下每層一次轉型，並支援讀取「FP8 key 搭配 NVFP4 value」的注意力運算。

我們正與 NVIDIA 和 SGLang 團隊合作將上述功能全數推回上游，目標是與 FP8 KV 達到完全對等的功能支援。

### PD 分離部署：初步實測結果

我們也攜手 NVIDIA，在 GB300 GPU 上透過 SGLang 結合 NVFP4 與 DFlash2，在 AgentX 上對 Prefill/Decode（PD）分離架構進行基準測試。在峰值吞吐量下，PD 分離達到每張 GPU 每秒 1,055 個輸出 tokens，比表現最好的聚合式 TP4 結果高出 22%；P90 單一使用者速度更是大幅提升 45%，來到 64 tok/s（聚合 TP4 為 44 tok/s，見原文圖 16）。其代價則是較長的 P90 首字延遲：8.9 秒對比 1.5 秒。

*圖 16（見原文）：AgentX 上 PD 分離與聚合式 TP4 的單卡輸出吞吐量對 P90 單一使用者速度實測結果；標註顯示併發請求數，以及 PD 架構下的 prefill＋decode 節點配比。*

## 總結

靠著 FP8 與 NVFP4 權重檔，每個解碼步驟需要讀取的資料量大幅下降，讓 Beam 1.0 在 4 張 B300 GPU 上就能提供完整 1M token 上下文服務；各推論引擎的 kernel 優化刪去了資料讀取周邊的多餘開銷；而草稿模型則把原本每步只吐 1 個 token 的流程，放大成單步產出多個 tokens。這三層優化現已能在 SGLang、vLLM、TokenSpeed 與 TensorRT-LLM 中一併啟用，完整啟動指令見各引擎配方：[SGLang](https://docs.sglang.io/cookbook/autoregressive/Reflection/Beam-1_0#hw=b300&strategy=low-latency&quant=nvfp4) · [vLLM](https://recipes.vllm.ai/reflection/Beam-1.0-501B-A23B?hardware=b300) · [TokenSpeed](https://lightseek.org/tokenspeed/recipes/models#beam) · [TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/latest/deployment-guide/deployment-guide-for-beam-on-trtllm.html)。所有權重檔與草稿模型皆已上架 [Hugging Face](https://huggingface.co/reflection)。與此同時，我們也正全力打造 Beam 2.0——正如我們在 [Beam 2 預訓練文章](https://reflection.ai/blog/pretraining-beam2)中分享的，它從架構設計之初就是為了極速推論而生。

## 致謝

本項工作由 Reflection 與 NVIDIA、RadixArk、Inferact 及 LightSeek Foundation 團隊共同協力完成。

<div class="sep">· · ·</div>

## 從「發模型」到「發推論堆疊」：開源前沿 MoE 的真正分水嶺

這篇文章最值得所有正在做 AI 基礎設施與代理系統的工程師反覆細讀的地方，不只是 Reflection AI 把 501B 參數模型塞進 4 張 B300 GPU 的帳面數字，而是它赤裸裸地攤開了 2026 年底開源大型模型競爭的真正門檻：**單靠開源權重已經遠遠不夠，沒有同步交付「量化校準配方＋跨引擎 fused kernel＋同源區塊擴散草稿模型＋記憶體池排程」的開源模型，在生產環境裡根本跑不動、也養不起。**

特別值得注意的，是文中幾個直接戳破業界常見迷思的實證細節。第一是**單輪長文基準測試測不出量化失真，只有百輪代理任務照得出來**：在表 8 的 NVFP4 KV 快取實驗中，動輒數十萬 token 的 LongBench v2 幾乎看不出 BF16 與純 NVFP4 的差距，但換到平均執行百輪、不斷根據自己先前輸出做決策的 DeepSWE，純 NVFP4 立刻掉分 5.3 個百分點。對正在把 AI 代理推向長時程自主執行的團隊來說，這是一記極具實務價值的警鐘——誤差會在多輪自我回饋迴圈裡滾雪球，任何壓縮策略（無論是權重量化、KV 量化或上下文摘要）如果沒放進多輪真實代理軌跡做逐題拔靴法檢驗，都很容易在單輪基準測試裡過關、上線後卻默默變笨。

第二個關鍵訊號是**推論優化正在從固定參數走向流量自適應，且 AI 代理已經開始替 AI 模型自己寫 kernel**。無論是 SGLang 的 Unified Memory 徹底淘汰人工猜測 `--swa-full-tokens-ratio`（代理流量只需要 9% 滑動視窗，預設卻給了 79%）、vLLM 的自適應驗證動態決定要驗證幾個草擬 token，還是 Inferact 用「代理式優化迴圈」自動 profile 並撰寫嚴守捨入精度的 fused kernel，都指向同一個趨勢：大型混合架構 MoE 的硬體調校空間已經複雜到超出人腦直覺，唯有把精確數值等價性（例如把 KL 散度釘死在 3e-3 以下）做成自動化閘門，才能安全釋放底層算力。

當然，讀這份報告時仍須保持一份冷靜的工程判讀。全篇最亮眼的數字——4 卡 NVFP4 達 6.0 倍單卡吞吐、Unified Memory 撐起 150 筆 75K 請求、PD 分離衝破 1,055 tok/s——幾乎清一色建立在 **NVIDIA Blackwell（B300 / GB300）與 NVLink／MNNVL 生態系**的原生硬體紅利之上；對於還在 Hopper 甚至更舊世代卡池裡掙扎的團隊，不僅吃不到原生 NVFP4 加速，FP8 4 卡的單卡吞吐增幅也會從 6.0 倍收斂回 1.6 倍。此外，文末誠實列出的 NVFP4 KV 五項待補拼圖（尚未相容 Unified Memory、HiCache、PD 分離與 DFlash2）也再次提醒基礎設施團隊：推論堆疊裡各項單點突破往往彼此互斥，上線規劃絕不能把各節的加速倍率直接相乘，而是必須回到自家真實的提示詞長度、前綴快取命中率與併發曲線，把整條管線串起來重測一次，才能知道哪些優化是真正的成本殺手、哪些還只是實驗室裡各自漂亮的拼圖。
