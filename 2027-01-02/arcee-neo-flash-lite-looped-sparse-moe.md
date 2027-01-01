---
title: "Arcee Neo 登場：144× 極致稀疏 MoE 結合迴圈式 Transformer，206B 模型狂吃 65T Tokens 挑戰開源規模紀錄"
description: "Arcee AI 發布開源 Neo-Lite 與 Neo-Flash-Base：稀疏度推上 128× 與 144×，以中段層迴圈倍增深度，並靠 65T tokens 與自動修復訓練刷新紀錄。"
date: 2027-01-02
author: The Arcee AI Team
layout: post
permalink: /2027-01-02/arcee-neo-flash-lite-looped-sparse-moe.html
image: /2027-01-02/og-arcee-neo-flash-lite-looped-sparse-moe.png
---

<div class="hero-badge">AI News · 2027-01-02</div>

![](/ai-articles/2027-01-02/og-arcee-neo-flash-lite-looped-sparse-moe.png)

**原文連結：** [Neo-Flash & Neo-Lite: Looped, Ultra-Sparse MoEs（Arcee AI）](https://www.arcee.ai/blog/introducing-neo-flash-base-and-neo-lite-base)

## 摘要

- **雙開源基礎模型亮相**：Arcee AI 推出第二代預訓練系列首發兩款模型——內部先行訓練的 **Neo-Lite-Base**（206B 總參數、每 token 啟用 4.07B，訓練達 **65T tokens**，據作者所知創下開源權重語言模型公開紀錄）與最新主力 **Neo-Flash-Base**（426B 總參數、單次通過啟用 7.04B、計入迴圈後達 13.19B 權重啟用，在 2,016 張 NVIDIA GB300 上耗時不到 19 天訓練 18T tokens，估算總算力約 1.04 × 10²⁴ FLOPs）。
- **極致稀疏 MoE 與負載平衡新解法**：從 Trinity Large 的 64× 專家稀疏度進一步推升，Neo-Lite 達到 **128×**、Neo-Flash 達到 **144×**（從 576 名路由專家中僅取 top-4）。為維持極高稀疏度下的穩定負載平衡，兩者分別採用自研的 **SMEBU** 與 Aleph Alpha 的 **Exact Quantile Balancing（EQB）**。
- **訓練後段才開啟迴圈式 Transformer**：Neo-Flash 將中段 24 層重複執行 3 次，使有效深度從 48 層倍增至 96 層。在五個尺寸的擴展階梯（scaling ladder）實測中，於預訓練約 **70%** 處才開啟迴圈（最後約 30%，對 Neo-Flash 而言為最後 7.5T tokens），就能讓 69 項內部基礎評測總分提升 **2.0 至 4.7 分**；加入逐 token 的零初始化寫入閘門（tokenwise write gate）更能壓低切換時的損失跳升並進一步推升分數。
- **算力效率顯著躍進**：在未針對最佳化的 Uncheatable Eval（10 月集）程式碼子集上，依擬合的擴展曲線推算，新配方僅需 **156× 更少的訓練算力**即可追平 Trinity Large 的程式碼損失（bits-per-byte）；在下游程式碼基準測試上，Neo-Flash-Base 則以少約 **24%** 的訓練算力，領先 Trinity Large **5.16 分**。
- **原生超長上下文與合成資料管線**：Neo-Flash 全程先以 64K 上下文預訓練 15T tokens，再於 512K 上下文進行 3T tokens 中段訓練（mid-training），全域層搭配 **NoPE**、偏置 **Scalable-Softmax** 與 Mistral Large 4 同款逐頭查詢縮放，並將 **40%** 訓練 tokens 分配給程式碼。網頁與 STEM 合成資料導入「主張帳本（claim ledger）」搭配同 KV cache 自審，強化對原文的忠實度。
- **軟硬協同與自動化故障修復**：團隊為 GB300 NVL72 的 72-way 專家平行（EP）自研原生 MXFP8 與 NVFP4 MoE megakernel，使 Neo-Flash 在 10.5T tokens 開啟迴圈後仍保留 **94%** 吞吐量、於 15T tokens 拉長至 512K 後仍保留 **89%**；訓練期間平均每天出現 7 次故障，靠訓練感知代理 **Astromech** 將平均修復時間從 **15 分鐘壓到 2 分鐘**，274 次復原事件中有 252 次（**92%**）達成無人介入自動修復。

<div class="sep">· · ·</div>

為了迎接新年，我們分享最新的預訓練成果，並介紹自 Trinity 系列發布以來，我們如何進一步改良訓練管線。這次我們釋出 Arcee 第二代預訓練模型的首發兩名成員：來自最新一輪訓練的基礎模型 [Neo-Flash-Base](https://huggingface.co/arcee-ai/Neo-Flash-Base)，以及我們先前為內部使用而訓練的 [Neo-Lite-Base](https://huggingface.co/arcee-ai/Neo-Lite-Base)。

Neo-Lite-Base 是一款總參數 206B、每個 token 啟用 4.07B 參數的模型，總訓練量高達 **65 兆（65T）tokens**——據我們所知，這是開源權重語言模型目前公開報告中最大規模的訓練 token 預算。Neo-Flash-Base 則是一款迴圈式 Transformer（looped transformer），總參數達 426B，單次通過（single pass）啟用 7.04B 參數；若把層迴圈（layer looping）計入，每個 token 則共啟用 13.19B 權重。該模型以大約 19 天完成 18T tokens 訓練，並在最後 7.5T tokens 啟用層迴圈。

下表整理 Trinity Large、Neo-Lite-Base 與 Neo-Flash-Base 三款模型在原文中揭露的核心架構與訓練規格比較：

| 規格項目 | Trinity Large（前代基準） | Neo-Lite-Base | Neo-Flash-Base |
| --- | --- | --- | --- |
| 總參數量 | 未於本文詳列 | 206B | 426B |
| 單次通過啟用參數 / token | 未於本文詳列 | 4.07B | 7.04B |
| 計入迴圈後啟用權重 / token | 無迴圈 | 無迴圈 | 13.19B |
| 專家稀疏度（sparsity ratio） | 64×（top-4 / 256） | 128× | 144×（top-4 / 576） |
| 專家負載平衡技術 | SMEBU | [SMEBU](https://arxiv.org/abs/2602.17004) | [EQB](https://arxiv.org/abs/2609.28053) |
| 訓練 token 總量 | 原文稱 Neo-Lite 約為其四倍 | 65T tokens | 18T tokens（最後 7.5T 啟用迴圈） |
| 層迴圈設計 | 無 | 無 | 中段 24 層重複 3 次（48 → 96 有效層） |
| 訓練上下文策略 | 未於本文詳列 | 原生長上下文（細節未詳列） | 15T @ 64K，接續 3T @ 512K 中段訓練 |
| 估算訓練時間與算力 | 未於本文詳列 | 未於本文詳列 | 約 19 天（2,016 張 GB300），1.04 × 10²⁴ FLOPs |

在 Trinity Large 的 64× 專家稀疏度基礎上，Neo-Lite 與 Neo-Flash 把稀疏度推向極端，分別達到 **128×** 與 **144×**。為了在如此高的稀疏度下維持穩定的專家負載平衡，我們在 Neo-Lite 沿用自家提出的 [SMEBU](https://arxiv.org/abs/2602.17004) 技術，而在 Neo-Flash 則導入 Aleph Alpha 的 [Exact Quantile Balancing](https://arxiv.org/abs/2609.28053)（EQB）技術。

Lite 與 Flash 之間最大的架構差異在於導入了**層迴圈（layer looping）**。透過讓模型中段的 24 層連續通過三次，我們把有效深度從 48 層倍增到 96 層。在擴展階梯（scaling ladder）的五種模型尺寸上，於預訓練約最後 30% 階段啟用迴圈，能讓四個評測類別全數進步，其中數學與推理的提升尤為顯著。我們也證明新的預訓練配方在寫程式能力上帶來龐大的算力乘數，Neo-Flash 更在 [Uncheatable Eval](https://arxiv.org/abs/2609.27510) 的程式碼損失上打進 Pareto 前沿（Pareto frontier）。

Arcee 把 Neo Flash 與 Neo Lite 都訓練成原生長上下文（natively long-context）模型。Neo-Flash 全程在 64K 上下文長度進行預訓練，接著進行 3T tokens 的 512K 中段訓練（mid-training）——這仰賴後文會說明的訓練效率工程突破。此外，全域層（global layers）採用 NoPE（No Positional Encoding，無位置編碼）與帶有偏置項的 [Scalable-Softmax](https://arxiv.org/abs/2501.19399)，並搭配與 [Mistral Large 4](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) 相同的逐頭查詢縮放（per-head query scaling），以改善長上下文表現。

長上下文訓練也讓 Arcee 得以在預訓練階段就明確鎖定代理式寫碼（agentic coding）能力。Neo-Flash 預訓練 tokens 中有 **40%** 為程式碼，包含依儲存庫打包（repo-packed）的程式碼，並以 Pull Request 或合成任務（例如撰寫導覽文件、針對儲存庫生成問答集）加以擴增。高品質合成資料生成是 Neo 研發的重點之一，也是我們能把訓練資料集擴展至 65T tokens 的關鍵推手。

在開發 Lite 與 Flash 的過程中，我們把代理式工具整合進模型開發的每一個環節——從提升訓練吞吐量、排解叢集故障，到最佳化合成資料生成的推論流程並審核輸出品質。這些改良加上我們打造的工具鏈，讓精簡的小團隊也能擁有一套能快速客製化、按比例放大模型且結果可預期的預訓練與中段訓練管線。

### 算力效率實測結果

Arcee 持續推動算力效率，在開源模型領域積極拉高混合專家（Mixture-of-Experts, MoE）的稀疏度。前代模型 Trinity Large 是從 256 名路由專家中啟用 top-4，而新模型 Neo Flash 則推進到從 **576 名路由專家中啟用 top-4**。這不僅讓預訓練效率更高，也使我們即便導入層迴圈，仍能把實際啟用的參數數量維持在低檔。

為了相較前代模型全面衡量預訓練的進步幅度，我們同時觀察困惑度（perplexity）指標與下游評測（downstream evals）。

我們選用 Uncheatable Eval（10 月集）的程式碼子集，並以每組位元組的位元數（bits-per-byte, bpb）繪製損失曲線，與多款其他開源模型並排比較。這能衡量模型壓縮程式碼的能力。由於我們並沒有針對這項指標做最佳化，因此非常適合用來檢驗模型配方本身的改進。對於未公開訓練算力的模型，我們改為估算其 token 數量並推估預訓練算力。除了 Neo-Flash 基礎模型之外，我們也同步評測了還沒進入中段訓練前的純預訓練檢查點（pre-train checkpoint）。

![圖 1：Uncheatable Eval 程式碼損失（bits per byte）對照訓練算力](https://arcee-vids.b-cdn.net/01-code-loss.gif)

*圖 1：Uncheatable Eval 程式碼損失（bits per byte）。星號（`*`）代表經過後訓練釋出的版本。訓練算力估算細節請見附錄。*

我們也評測了擴展階梯上的多個檢查點，記為 `L-N`（其中 `N` 代表模型的層數），藉此繪製新配方相對於 Trinity Large 舊配方的算力效率增益。根據擬合出的擴展曲線（scaling curve），**我們的新預訓練配方僅需少 156× 的訓練算力，就能在 Uncheatable Eval 上達到與 Trinity Large 相同的程式碼損失。**

![圖 2：迴圈階梯模型與 Trinity Large 的程式碼損失（bpb）對照訓練算力](https://arcee-vids.b-cdn.net/02-scaling-ladder.gif)

*圖 2：五個迴圈階梯模型（`L8 3×` 至 `L28 3×`）與 Trinity Large 的程式碼損失（bpb）對照訓練算力。虛線為對五個階梯模型擬合的冪律（power law）曲線。*

為了觀察這些進步如何轉化為下游寫碼能力，我們在預訓練評測套件的程式碼子集（見附錄）上評測了一批開源權重基礎模型。**Neo-Flash-Base 在該套件上以少約 24% 的訓練算力，比 Trinity Large 高出 5.16 分。**

![圖 3：精選開源權重基礎模型的綜合程式碼基準分數對照估算訓練算力](https://arcee-vids.b-cdn.net/03-code-benchmark.gif)

*圖 3：精選開源權重基礎模型的綜合程式碼基準分數對照估算訓練算力。算力以 6ND 估算，適用處皆已計入層迴圈。分數越高越好。Inkling 2 Mini-Base 的訓練算力為估算值。*

### 層迴圈（Layer Looping）實驗

Neo Flash 會讓中段一半的層針對每個 token 執行三次。在正式放大到最終訓練前，我們先在擴展階梯的五種不同規模上測試了這項變動，結果在下游評測上看到強勁提升，訓練損失也有小幅改善。一開始我們在擴展階梯的較小尺寸上從頭就開啟層迴圈，並發現開啟層迴圈並不會改變最佳學習率。接著，我們開始實驗「在訓練中途才啟用層迴圈」。

每組實驗都比較兩種分支：一組在訓練進度約 **70%** 時啟用層迴圈，另一組則維持原檢查點不開啟迴圈繼續訓練。起初我們測試的是最單純的迴圈（naive looping）——重複執行中段一半的層，直接把迴圈區塊尾端的殘差（residual）送回區塊開頭。儘管部分論文指出這種做法並不穩定，我們卻沒有遇到任何不穩定狀況。訓練損失在啟用迴圈的當下會短暫上升，隨後便迅速回落到先前水準，並很快低於非迴圈對照組的損失。

在此設定下，擴展階梯的每一個尺寸都觀察到更低的訓練損失，而且這些增益也延續到了下游評測。在我們的 **69 項任務基礎模型評測套件**（細節見附錄）上，層迴圈讓五個尺寸的整體分數提升 **2.0 至 4.7 分**（所有分數介於 0 到 100 之間，100 代表滿分）。每個尺寸的四個類別全數進步，其中規模越大的模型，在推理與數學類別的漲幅最為顯著。這些檢查點也正是前述用來和 Trinity Large 比較的同一批模型。

![圖 4：內部基準測試套件上重複三次帶來的各類別分數增益](https://arcee-vids.b-cdn.net/04-looping-by-category.gif)

*圖 4：在內部基準測試套件上，重複三次帶來的各類別增益。附錄詳列各類別的評測項目與彙總方式。*

此外，我們從同一個分岔點出發，訓練了中段層每次前向傳遞最多重複 **9 次**的模型。結果顯示重複次數越多，下游評測分數越好，而且模型越大，從額外重複次數中獲得的收益似乎也越大。所有訓練全程皆保持穩定，我們也沒有發現啟用迴圈時額外加入學習率暖身（learning rate warmup）能帶來任何下游評測或損失上的好處。

![圖 5：重複 3、5、7 或 9 次相較非迴圈模型的整體下游分數增益](https://arcee-vids.b-cdn.net/05-pass-count.gif)

*圖 5：針對訓練時採用 3、5、7 或 9 次通過（passes）的模型，其整體下游分數（四大評測類別平均）相較非迴圈模型的增益。*

我們也測試了不同的「迴圈啟用時點」。將訓練所需的額外 FLOPs 與預期能贏過非迴圈模型的下游評測增益一起繪製後，我們最終拍板：讓 Neo Flash 在訓練進度 **70%** 處啟用迴圈，並執行 **3 次**重複。

在 [GLM-5.4](https://z.ai/blog/glm-5.4) 發表時，其部落格曾提到使用一個寫入閘門（write gate）來控制額外迴圈對殘差流（residual stream）的貢獻。我們實驗了多種閘門設計，發現大多數形式都能推升下游評測表現。其中表現最佳的是**逐 token 的閘門設計（tokenwise gate）**，我們已在擴展階梯的 `L16` 上完成驗證：

```
λ_t^(p) = σ(w_p^⊤ · RMSNorm(x_t^(p-1)) + b_p)
x_t^(p) = x_t^(p-1) + λ_t^(p) · (h_t^(p) − x_t^(p-1))
```

我們將閘門參數初始化為零，讓每個 token 最初看到的閘門輸出值都是 **0.5**。由於這種初始化降低了後續迴圈通過對殘差流的干擾，切換至迴圈後的損失跳升幅度，遠小於單純迴圈所觀察到的跳升。

![圖 6：重複三次時各種閘門變體相較無閘門迴圈的整體下游分數增益](https://arcee-vids.b-cdn.net/06-gate-variants.gif)

*圖 6：重複三次時，各類閘門變體相較無閘門迴圈（ungated loop）的整體下游分數（四大評測類別平均）增益。*

我們也實驗了訓練「可在推論時調整迴圈次數」的模型策略。以固定通過次數訓練出來的模型，在原本訓練的次數上表現最好，但只要切換成其他次數，表現就會急遽下滑。反觀訓練時隨機均勻取樣通過次數的模型，就能在各種不同通過次數下進行評測，甚至能外推到超出訓練範圍的次數。我們認為這個方向相當具潛力，不過在目前的下游評測中，固定迴圈次數的檢查點表現仍領先可變迴圈版本。

![圖 7：測試時通過次數對整體下游分數的影響](https://arcee-vids.b-cdn.net/07-variable-looping.gif)

*圖 7：整體下游分數（四大評測類別平均）相較於測試時通過次數（passes at test time）的曲線。*

### 訓練資料

我們打造 Neo-Lite 的目標之一，是在不犧牲資料混合品質的前提下，測試能把訓練 token 預算推得多遠。若能做到這一點，我們便能在任何模型尺寸下進一步放大訓練規模，甚至支撐極長的訓練週期。到了訓練結束時，Neo-Lite 總共讀過 **65 兆（65T）tokens**，將近是 Trinity Large 訓練量的**四倍**。

我們在訓練 Neo-Lite 的同時仍在積極建置預訓練資料管線，這代表許多後來開發的資料集在前期並無法使用。等到組裝 Neo-Flash 的資料配方時，我們就擁有一開始就備齊所有資料集的優勢。從迴圈擴展階梯一直到最終的 Neo-Flash 預訓練，我們全程維持相同的資料比例。

![圖 8：精選語言模型依發布日期排列的公開訓練 token 數量](https://arcee-vids.b-cdn.net/08-training-tokens.gif)

*圖 8：精選語言模型依發布日期排列的公開訓練 token 數量。token 數依各開發商自行揭露的慣例計算，可能包含中段訓練。*

改良資料管線的關鍵一環，是在維持輸出品質的前提下放大合成資料生成規模。針對網頁與 STEM 資料，我們設計了一套**忠於來源的改寫流程（source-faithful rephrasing）**：模型會先建立一份*主張帳本（claim ledger）*，記錄原文提出的各項論述與彼此的相依關係；接著依據這份帳本，把同一份文件改寫成多種不同風格，從教科書解說到法庭交叉詰問皆有涵蓋。模型同時會在同一次生成中，自行稽核這些改寫是否忠於原文。由於原文與改寫內容都已經留在模型的 KV cache 裡，這等於是一種成本相對低廉的 LLM-as-a-judge 過濾機制。

受到 [synthetic megadocs](https://arxiv.org/abs/2603.18534) 研究的啟發，我們開發了數種將原始文件與多種合成變體組裝起來的策略，以打造長上下文訓練資料。只要調整納入了哪些生成版本與排列順序，就能從同一組合成結果生出多份彼此不同的訓練樣本。我們也會把改寫提示詞、推理軌跡（reasoning trace）與最終生成結果串接起來，用來建構展示合成資料生成過程的推理示範。

在程式碼資料方面，我們先對高品質的儲存庫進行多種不同打包，變換起始檔案與打包順序；再基於原始儲存庫程式碼生成各類合成擴增內容，例如說明文件、教學指南、問答集，以及附帶解說的建議單元測試。我們刻意將原始程式碼放在這些擴增內容之前，讓模型在預訓練階段就明確學習跨多檔案推理與執行任務。

### 訓練效率

為了 Neo，我們重寫了 Trinity Large 時期的大部分訓練堆疊，以便在長上下文條件下更有效率地訓練極致稀疏模型。其中一項最大改動，是導入**全原生低精度專家訓練（fully native low-precision expert training）**。這促使我們自研 **MXFP8** 與 **NVFP4 MoE megakernels**，並與其餘堆疊進行協同設計，以在 GB300 NVL72 上高效執行 72-way 專家平行（EP）。

不過，讓這些核心算子變快只是挑戰的一半；另一半是如何在如此極端的專家稀疏度下，依然讓 Blackwell GPU 保持忙碌。我們著重於 megakernel 內外的細粒度通訊排程與延遲隱藏（latency hiding），同時採用低精度權重與活化值（activation）通訊。在記憶體管理上，我們也採取更有創意的組合：結合記憶體生命週期預規劃（memory lifetime preplanning）、選擇性重算（selective recomputation）與 Grace 卸載（Grace offloading）。這讓我們得以從 64K 上下文一舉躍升至 512K，同時保留絕大多數的訓練效率。

![圖 9：Neo-Flash-Base 在累計訓練 tokens 上的單卡模型吞吐量](https://arcee-vids.b-cdn.net/09-training-throughput.gif)

*圖 9：Neo-Flash-Base 在 10.5T tokens 處啟用迴圈後，仍保留 **94%** 的中位數模型吞吐量；在 15T tokens 處把上下文延長至 512K 後，仍保留迴圈 64K 時期 **89%** 的吞吐量。折線為滾動中位數，陰影區間為觀察值的中間 50%。*

Neo Flash 在 **2,016 張 NVIDIA GB300 GPU** 上耗時**不到 19 天**完成 18T tokens 預訓練。其中前 15T tokens 以 64K 上下文處理，接著將上下文視窗拉長八倍，以 512K 上下文完成最後 3T tokens。

### 容錯訓練

Neo-Flash-Base 的訓練叢集由 **28 座 NVL72 機櫃**組成，合計 2,016 張 GB300。機櫃級協同設計的訓練對硬體穩定度要求極高，因為可供調度給訓練工作節點的配置組合非常有限。在低冗餘（low-overhead）環境下，單一運算托盤（tray）或後端網路故障都可能演變成代價高昂的復原事件，因此維持可靠性至關重要。我們的訓練基礎設施以極低冗餘度運作，必須隨需求重新配置算力並即時復原。

這段期間導致訓練中斷的主要根因，包括過熱事件（thermal events）、不可修正的記憶體錯誤，以及網路硬體的實體損壞，平均**每天出現 7 次**需要修正的訓練中斷。

為了提高可靠性並降低人為操作錯誤，我們開發了 **Astromech**——一款具備訓練感知能力（training-aware）的代理，能自動修復軟硬體問題並在必要時升級通報。在整段訓練期間，平均訓練復原時間（MTTR）從 **15 分鐘大幅降至 2 分鐘**。值得注意的是，有 **92%** 的案例（總計 274 次復原事件中的 **252 次**）在完全沒有任何操作員介入或廠商升級通報的情況下完成自我修復。

我們也特別留意讓訓練工作節點維持在鄰近的 NVLink 網域內，並盡可能壓低其他流量對網路軌道（rail）的佔用。除了持續改進 Astromech，我們未來的訓練可靠性與效能規劃還包括 Arcee 以 RDMA 最佳化的網路儲存引擎（**SluiceFS**）與自研排程器（**Arceeduler**），相關細節留待日後分享。

## 展望未來

Neo-Lite-Base 與 Neo-Flash-Base 是我們第二代模型的起點，我們很期待很快分享更多背後的科學細節，以及我們在它們之上打造的後續成果。

Arcee 全體團隊，敬開源模型與開放科學的又一年。

### 附錄：預訓練評測類別

受到 [MosaicML Eval Gauntlet](https://github.com/mosaicml/llm-foundry/blob/main/scripts/eval/local_data/EVAL_GAUNTLET.md) 的啟發，我們建立了一套內部評測套件，在預訓練全程追蹤基礎模型的能力。我們將基準測試分為以下四個類別（順序固定如下表）：

| 類別 | 基準測試項目 |
| --- | --- |
| 世界知識（World Knowledge） | MMLU-Redux 2.0、Jeopardy、PopQA、NQ-Open |
| 應用問答與理解（Applied QA and Comprehension） | DROP、HellaSwag、ARC-Easy、ARC-Challenge、WinoGrande、SQuAD 1.1 |
| 推理與數學（Reasoning and Math） | MMLU-Pro、GPQA Diamond、BIG-Bench Hard、MATH-500、GSM8K、AGIEval English |
| 程式碼（Code） | HumanEval+、MBPP+、Arcee MultiPL-E、DS-1000、CRUXEval-O |

與 Gauntlet 相同，我們將分數正規化（normalize），讓 0 對應隨機猜測、1 對應滿分表現。表中每項基準在各自類別內採等權重計算，每個類別則各佔 Gauntlet 總分的 **25%**。

若單一基準包含多種變體，我們會先合併分數再計算類別平均。針對 MMLU-Redux、MMLU-Pro、ARC-Easy 與 ARC-Challenge，我們取 zero-shot 與 five-shot 的平均值；針對 AGIEval English，我們依題數對 10 個子任務進行加權。

`Arcee MultiPL-E` 是我們修正版的 MultiPL-E（涵蓋 18 種程式語言的 HumanEval 與 MBPP 翻譯版本），修補了原始翻譯中的多項問題。我們會分別計算 HumanEval 與 MBPP 翻譯版跨語言的 `pass@1` 平均，再將兩個分數取平均。

### 訓練算力估算方法

我們以 `6 × N × D` 估算訓練算力（單位 FLOPs），其中 `N` 為每 token 的啟用參數數量，`D` 為訓練 token 數（包含中段訓練與退火階段 annealing）。對於後訓練釋出版，我們僅計算底層基礎模型的訓練算力。

針對迴圈式模型，每次套用重複層時我們都會將其權重重複計入。以 Neo-Flash 為例：前 10.5T tokens 每個 token 啟用 7.04B 權重，最後 7.5T tokens 則為 13.19B，得出估算總算力為 **1.04 × 10²⁴ FLOPs**。

只要開發商有公開 token 數，我們一律優先採用。圖 1 中的空心標記代表以下幾款由我們進行估算的模型：

- **Inkling 2 Mini**：假設其所有訓練階段的「每啟用參數訓練 tokens 比例」與 Inkling 2 Small 相同（12.55T / 17B ≈ 738），以 3.4B 啟用參數得出 2.51T tokens，再加上其公開的 1T-token 修復階段（healing phase，5.4B 啟用參數、三次通過），總計 **8.4 × 10²² FLOPs**（圖 3 亦採用此值）。
- **Mistral Large 4 與 Kimi K3 / Kimi K3.1 Pro**：採用 [Epoch AI](https://epoch.ai/data/ai-models) 對 Mistral Large 4 與 Kimi K3 的算力估算，並假設 Kimi K3.1 Pro 的訓練算力與 Kimi K3 相同。
- **Muse Spark Open**：假設採用 Meta 為 Muse Glimmer 報告的「每參數 550 個訓練 tokens」比例，套用到 42B 啟用參數上，得出 23.1T tokens 與 **5.8 × 10²⁴ FLOPs**。

<div class="sep">· · ·</div>

## 當開源模型競賽從「堆參數」轉向「壓榨每一分 FLOPs」

把 Arcee 這篇報告放回近期的開源與前沿模型脈絡來看，一個極為鮮明的架構收斂正在發生：**極致稀疏 MoE 搭配層迴圈（layer looping）**，幾乎已成為跨實驗室壓榨算力效率的共通答案。而且相較於單純發表旗艦數字，Arcee 這次最值得業界借鏡的，反而是三個非常務實的工程取捨——以及它們背後尚未解答的隱憂。

第一是「**在訓練進度 70% 處才開啟迴圈**」的經濟學。傳統論文常把迴圈式 Transformer 視為從零開始的架構賭注，風險高、試錯貴；Arcee 透過五階擴展階梯證明，晚啟動迴圈不會破壞學習率設定，用零初始化的 tokenwise write gate 甚至能把切換震盪壓平，在保留 94% 吞吐量的同時，讓推理與數學增益顯著放大。對預算受限的開源或企業團隊來說，這意味著可以在既有非迴圈基礎檢查點上「中途升級」深度。但要注意原文也揭露了固定迴圈次數的弱點：一旦偏離訓練時的通過次數，效能會急遽衰退；也就是說，它不像真正的「測試時動態算力分配」，無法依問題難度自由決定想 3 輪還是想 9 輪。若後續要走向自適應推理，隨機取樣迴圈次數與固定次數之間的效能落差，仍是得跨過去的門檻。

第二是「**65T tokens 的合成資料邊界**」。用主張帳本（claim ledger）先鎖住原文邏輯依賴、再藉 KV cache 復用做低成本自審，確實比粗暴改寫聰明得多，也能避免傳統 LLM-as-a-judge 的昂貴重算。不過，本文目前釋出的是 *base* 模型而非 post-trained 成品，也尚未公開完整技術報告。當訓練語料有越來越大的比例來自模型自己改寫自己，即便有主張帳本約束忠實度，跨 65T tokens 累積下來的語言風格同質化、長尾事實幻覺與「對已知模板過度擬合」問題，最終仍得等到獨立第三方在去污染基準與真實代理工作流上實測才能定案。至於文中提及「Uncheatable Eval 算力效率提升 156×」，讀者也應保持冷靜：這個數字衡量的是與前代配方在單一程式碼壓縮指標上擬合的冪律差距，並不等同於全面任務的真實算力節省——實際的綜合程式碼基準領先幅度，仍是務實的「少 24% 算力、多 5.16 分」。

第三，也是最容易被演算法討論忽略的一點：**Astromech 代理把平均故障復原時間從 15 分鐘壓到 2 分鐘、92% 事件自動修復**。在 2,016 張 GB300 NVL72、幾乎零冗餘且每天平均斷 7 次的現實下，訓練團隊的勝負手早已不只是注意力機制或負載平衡公式，而是誰能把「硬體除錯、通訊排程、合成資料品管」全部交給自動化的代理工作流接手。當開源小團隊也能透過這類工程閉環跑出 10²⁴ FLOPs 等級的訓練，未來真正拉開差距的護城河，恐怕會比想像中更快從演算法祕方轉向整套訓練與評測基礎設施的成熟度。
