---
title: "Marlin：零額外參數的迴圈式 KV 記憶體，讓 2.6 GB 的 4B 模型在 M4 Max 跑出 114.9 tok/s"
description: "Simeron 開源 Marlin 函式庫與 2.6 GB 的 Marlin-4B，以零額外參數的迴圈式 KV 記憶體在 M4 Max 跑出 114.9 tok/s，六項平均 66.0%。"
date: 2026-12-30
author: Konstantinos Sarantinos, Gregory Sarantinos (Simeron Technologies)
layout: post
permalink: /2026-12-30/marlin-recurrent-kv-memory-4b.html
image: /2026-12-30/og-marlin-recurrent-kv-memory-4b.png
---

<div class="hero-badge">AI News · 2026-12-30</div>

![](/ai-articles/2026-12-30/og-marlin-recurrent-kv-memory-4b.png)

**原文連結：** [Marlin: Recurrent KV Memory for Looped Language Models (GitHub)](https://github.com/simeronAI/marlin)

## 摘要

- **零額外參數的迴圈式記憶體架構**：Simeron Technologies（Konstantinos Sarantinos 與 Gregory Sarantinos）開源 `marlin-kv` PyTorch 函式庫、評測套件與模型家族（論文 [arXiv:2612.39723](https://arxiv.org/abs/2612.39723)），解決迴圈式語言模型（looped language models）中間隱藏狀態偏離輸入嵌入流形（input embedding manifold `E_in`）並原地覆寫同一個 token 位置的問題，不新增任何架構參數。
- **Marlin-4B（2.6 GB、Apache-2.0）**：基於 `Qwen3.5-4B` 訓練、支援 256K 上下文，在 Apple M4 Max 上可達 **114.9 tok/s**；在統一的 zero-shot greedy No-Think 六項基準測試中取得 **66.0%** 平均分，領先所有 4 GB 以下模型，並超越 `Devstral Small 2 24B`（65.1%）、`Ministral 3`（3B／8B／14B）、`Gemma 4 E2B`（61.7%）、`Phi-4 14B`、`Qwen3-8B` 與原版 `Qwen3.5-4B`。
- **純自我蒸餾的 Marlin-4B-Dory（零外部教師模型）**：基於 `NVIDIA Dory 2.0-4B` 進行 100% 純 NVIDIA 自我蒸餾，不更動 NVIDIA 原本無上限 20k-token 的 `K=4` 思考模式，即讓快速 `K=2` 模式的 MATH-500 從 21.4% 暴增至 **70.0%**（+48.6 個百分點），六項平均由 51.8% 升至 **61.1%**。
- **Marlin-9B（5.3 GB、Apache-2.0）**：基於 `Qwen3.5-9B` 訓練，可直接替換使用的 `k=1` 標準權重在 GPQA Diamond 達 **62.1%**（較原版 9B 提升 +12.6 個百分點）、HumanEval 達 **90.8%**、MBPP 達 **82.5%**、GSM8K 達 **93.2%**，且解碼速度提升 **2.6 倍**。
- **Paper 1 兩跳組合（two-hop composition）消融驗證**：在零實體外洩的未見兩跳測試集（`n = 243`）上，四款既有開源迴圈模型（`Ouro-1.4B`、`Ouro-2.6B`、`Huginn-3.5B`、`NVIDIA Dory 1.0-4B`）的原生做法搭配輔助損失均為 **0.0%**，導入 Marlin（`M=4`）後嚴格準確率全面躍升至 **98.4%–99.6%**。
- **完整可重現與本機一鍵部署**：所有表格與圖表皆直接對應儲存庫 `eval_results/` 下的原始 JSON 輸出，並提供 `Ollama`、`llama.cpp`（含 `--reasoning-budget 512` 與 n-gram speculative drafting）、`vLLM`、Google Colab 與 Hugging Face Space 執行方式。

<div class="sep">· · ·</div>

**相關連結：** [Live Demo](https://huggingface.co/spaces/SimeronAI/Marlin-4B-Demo) ｜ [Colab](https://colab.research.google.com/github/simeronAI/marlin/blob/main/examples/marlin_4b_colab.ipynb) ｜ [Paper（arXiv:2612.39723）](https://arxiv.org/abs/2612.39723) ｜ [Models（Hugging Face）](https://huggingface.co/SimeronAI) ｜ **授權：** Apache-2.0（`Marlin-4B-Dory` 為 OpenMDW-1.1）

**Marlin**（`marlin-kv`）是 Simeron Technologies 的 Konstantinos Sarantinos 與 Gregory Sarantinos 為論文〈[Marlin: Recurrent KV Memory for Looped Language Models](https://arxiv.org/abs/2612.39723)〉釋出的官方 PyTorch 函式庫、評測套件與開源權重模型家族。

- **Marlin-4B（2.6 GB，基於 `Qwen3.5-4B` 訓練，支援 256K 上下文）：** 在 Apple M4 Max 上以 **114.9 tok/s** 達到 **66.0%** 六項基準平均分，領先所有 `<= 4 GB` 的模型，並超越 `Devstral Small 2 24B`、`Ministral 3`（3B、8B、14B）、`Gemma 4 E2B`（總參數量 5B）、`Phi-4 14B`、`Qwen3-8B` 以及基礎版 `Qwen3.5-4B`。
- **Marlin-4B-Dory（基於 `NVIDIA Dory 2.0-4B` 訓練，零外部教師模型）：** 100% 純自我蒸餾（self-distillation），將快速 `K=2` 模式的 MATH-500 從 21.4% 提升至 **70.0%**（+48.6 個百分點），六項基準平均分從 51.8% 提升至 **61.1%**。
- **Marlin-9B（5.3 GB，基於 `Qwen3.5-9B` 訓練）：** 可直接替換使用的 `k=1` 權重，在 GPQA Diamond 達到 **62.1%**（較基礎版 9B 提升 +12.6 個百分點）、HumanEval **90.8%**、GSM8K **93.2%**，且解碼速度快 **2.6 倍**。
- **零額外參數且附完整原始日誌：** 每一張表格與圖表皆可直接追溯至 `eval_results/` 目錄下的原始 JSON 檔案。

## 模型一覽

下表依序比較三款 Marlin 模型的訓練基底、4-bit 量化體積、核心亮點與授權條款：

| 模型 | 訓練基底 | 4-bit 體積 | 亮點 | 授權 |
| :--- | :--- | :---: | :--- | :---: |
| **[Marlin-4B](https://huggingface.co/SimeronAI/Marlin-4B)** | `Qwen3.5-4B` | 2.6 GB（`Q4_K_M`） | 6 項平均 66.0%、M4 Max 114.9 tok/s、較 `Qwen3.5-9B` 快 3.6 倍 | Apache-2.0 |
| **[Marlin-9B](https://huggingface.co/SimeronAI/Marlin-9B)** | `Qwen3.5-9B` | 5.3 GB（`Q4_K_M`） | 直接替換 `k=1`：GPQA 62.1%（+12.6 pp）、HumanEval 90.8%、GSM8K 93.2% | Apache-2.0 |
| **[Marlin-4B-Dory](https://huggingface.co/SimeronAI/Marlin-4B-Dory)** | `NVIDIA Dory 2.0-4B` | 2.5 GB（預估） | 純零教師 `K=2`：平均 61.1%（較 NT +9.3 pp）、MATH-500 70.0%（+48.6 pp） | OpenMDW-1.1 |

## 基準測試（Benchmarks）

所有模型都在完全相同的 zero-shot greedy No-Think 評測設定下執行（`temperature=0.0`、`max_tokens=2048`、基準對照模型設為 `enable_thinking=False`、Marlin 使用 `B=512` 有界槽位上限，Mistral 3 與 Devstral 2 則採用原生的 `mistral_common` 對話格式），涵蓋六項基準：GPQA Diamond（`N=198`）、MATH-500（`N=500`）、HumanEval（`N=164`）、MBPP（`N=257`）、IFEval（`N=541`）與 LiveCodeBench v6（`N=175`）。由於 `Gemma 4 E2B`（9.4% 有 boxed 格式）與 `Gemma 4 E4B`（4.2% 有 boxed 格式）常省略 `\boxed{}` 標記，兩者在 MATH-500 上改採官方 `math_verify` 評分器，避免因格式問題遭扣分。原始 JSON 輸出皆已提交至 `eval_results/`，所有圖表皆採用線性座標軸。

### 1. `Marlin-4B` 與 2025–2026 年最新開源模型比較（3B 至 24B，線性尺度）

*（原頁面附速度與準確率 Pareto Frontier 圖表 `marlin_4b_pareto_speed_light.png` 及橫向對比圖 `benchmarks_light.png`，涵蓋 13 款最新 25B 以下開源模型。）*

為方便閱讀，以下將完整評測結果拆為兩張小表。第一張表依序比較 `Marlin-4B` 與六款對照模型在科學推理、數學與基礎寫碼基準上的表現（單位皆為 `%`）：

| 模型 | GPQA Diamond（Pass@1） | MATH-500（Pass@1） | HumanEval（Pass@1） | MBPP（Pass@1） |
| :--- | :---: | :---: | :---: | :---: |
| **Marlin-4B** | 54.0 | 71.8 | 86.6 | 77.8 |
| Gemma 4 12B | **63.6** | **87.4** | **98.2** | **89.5** |
| Gemma 4 E4B (8B) | 44.4 | 78.0 | 91.5 | 83.3 |
| Qwen3.5-9B | 49.5 | 78.4 | 88.4 | 82.1 |
| Devstral 2 24B | 52.5 | 71.0 | 84.8 | 79.0 |
| Ministral 3 14B | 52.5 | 69.4 | 82.3 | 76.6 |
| Gemma 4 E2B (5B) | 33.3 | 72.2 | 80.5 | 77.8 |

第二張表依序比較同一組七款模型在指令遵循、競賽寫碼、六項總平均、4-bit 體積與推估解碼時間（以 `100 GB/s` 記憶體頻寬估算）：

| 模型 | IFEval（Prompt Strict） | LiveCodeBench v6（Pass@1） | 6 項平均（%） | 4-bit 體積／預估解碼時間 |
| :--- | :---: | :---: | :---: | :---: |
| **Marlin-4B** | 78.4 | 27.4 | 66.0 | **2.6 GB / 11.2 s** |
| Gemma 4 12B | **85.8** | **43.4** | **78.0** | 7.5 GB / 45.8 s |
| Gemma 4 E4B (8B) | 83.0 | 34.9 | 69.2 | 5.3 GB / 43.1 s |
| Qwen3.5-9B | 81.9 | 32.6 | 68.8 | 5.3 GB / 40.8 s |
| Devstral 2 24B | 73.9 | 29.7 | 65.1 | 14.3 GB / 85.4 s |
| Ministral 3 14B | 68.2 | 27.4 | 62.7 | 8.7 GB / 58.2 s |
| Gemma 4 E2B (5B) | 77.5 | 29.1 | 61.7 | 3.1 GB / 27.1 s |

`Marlin-4B`（2.6 GB、11.2 s）仍是 4 GB 以下表現最強的模型，擊敗了全部四款最新 Mistral 25B 以下模型（`Ministral 3 3B` 54.8%、`Ministral 3 8B` 58.8%、`Ministral 3 14B` 62.7%、`Devstral Small 2 24B` 65.1%）以及 `Gemma 4 E2B`（61.7%、總參數 5.1B、3.1 GB）。總分更高的較大模型則需要 **2 到 3 倍記憶體**與 **3.6 到 4.1 倍更慢的解碼時間**：`Qwen3.5-9B`（68.8%、5.3 GB、40.8 s）、`Gemma 4 E4B`（69.2%、總參數 8.0B、5.3 GB、43.1 s）與 `Gemma 4 12B`（78.0%、7.5 GB、45.8 s）。

若改以相同 2,048-token 的 `math_verify` 評分器重評，`Marlin-4B` 在 MATH-500 上可達 **82.8%**（六項平均 **67.8%**）。規模更大的 **`Marlin-9B`**（`k=1` 標準權重、5.3 GB、15.5 s）則達到 **62.1% GPQA Diamond**、**90.8% HumanEval**、**82.5% MBPP** 與 **93.2% GSM8K**。

### 2. `Marlin-4B-Dory` 與初始版 NVIDIA Dory 2.0-4B 比較（快速 `K=2` 模式，零外部教師）

*（原頁面附線性準確率變化與 Token 效率圖 `dory_linear_gains_light.png`。）*

下表依序比較初始版 `NVIDIA Dory 2.0-4B`（No-Think 與 `B=256`）以及兩種設定下的 `Marlin-4B-Dory`（`k=8` 與 `k=1`）在快速 `K=2` 模式下的各項表現：

| 基準測試（`K=2` 快速模式） | 初始 Dory 2.0-4B（NT） | 初始 Dory 2.0-4B（`B=256`） | Marlin-4B-Dory（`k=8`） | Marlin-4B-Dory（`k=1`） |
| :--- | :---: | :---: | :---: | :---: |
| GPQA Diamond | 34.8 | 38.4 | 37.9 | **39.4** |
| MATH-500 | 21.4 | 46.8 | **70.0** | 68.2 |
| HumanEval | 81.7 | 60.4 | **88.4** | **88.4** |
| MBPP | 72.8 | 66.1 | 73.5 | **73.9** |
| IFEval | **74.5** | 57.3 | 71.2 | 70.8 |
| LiveCodeBench v6 | **25.7** | 21.7 | **25.7** | 25.1 |
| HMMT 25 | 0.0 | 0.0 | **10.0** | N/A |
| **6 項平均** | 51.8 | 48.4 | **61.1** | 61.0 |
| **平均總 Token 數（`K=2`）** | **256.2** | 503.5 | 442.4 | 444.2 |

此版本採用 100% 純 NVIDIA 自我蒸餾（零外部教師模型）；NVIDIA 原本無上限 20k-token 的 `K=4` 思考模式則完全保持原狀未動。

### 3. Paper 1：未見兩跳組合測試（`n = 243`，零實體外洩）

下表依序比較四款既有迴圈式模型各自採用原生方法加輔助損失（`Native + Aux`）與導入 `Marlin (M=4)` 後，在未見兩跳組合（unseen two-hop composition）任務上的表現：

| 模型 | 方法 | Prefill 次數 | 未見兩跳嚴格準確率（%） | 多 Token 橋接（%） | 未遮蔽交換翻轉率（%） |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Ouro-1.4B | Native + Aux | 96 | 0.0 | 0.0 | 0.0 |
| Ouro-1.4B | **Marlin（`M=4`）** | 96 | **98.8** | **96.7** | **97.0** |
| Ouro-2.6B | Native + Aux | 192 | 0.0 | 0.0 | 0.0 |
| Ouro-2.6B | **Marlin（`M=4`）** | 192 | **99.6** | **100.0** | **100.0** |
| Huginn-3.5B | Native + Aux | 68 | 0.0 | 0.0 | N/A |
| Huginn-3.5B | **Marlin（`M=4`）** | 72 | **99.2** | **97.4** | **99.0** |
| NVIDIA Dory 1.0-4B | Native + Aux（`R=4`） | 96 | 0.0 | 0.0 | 0.0 |
| NVIDIA Dory 1.0-4B | **Marlin（`M=4`，1+1）** | **72（-25%）** | **98.4** | **94.7** | **99.0** |

## 快速上手（Quick Start）

### 在本機執行 `Marlin-4B`（2.6 GB，Apple M4 Max 達 115 tok/s）

透過 **Ollama** 一行指令下載啟動（內附精簡 system prompt 與 `temperature=0.0`）：

```bash
ollama run hf.co/SimeronAI/Marlin-4B --hidethinking
```

或透過 **`llama.cpp`** 搭配完整疊加加速參數執行：

```bash
brew upgrade llama.cpp || brew install llama.cpp

llama-cli -hf SimeronAI/Marlin-4B:Q4_K_M \
  -ngl 99 -c 16384 -fa on -ctk q8_0 -ctv q8_0 \
  --reasoning-format deepseek --reasoning-budget 512 \
  --spec-type ngram-simple --temp 0 \
  -sys "Think concisely and directly inside <think>. Give a clear final answer." \
  -p "Write a thread-safe Python TokenBucket rate limiter with refill_rate and capacity."
```

> **注意事項：** `Qwen3.5` 系列 GGUF 需要 `llama.cpp >= 1.2.0`（build `13368` 以上）以支援融合的 `ssm_beta_alpha` 張量。上述指令同時疊加了 Flash Attention（`-fa on`）、8-bit KV cache（`-ctk q8_0 -ctv q8_0`）、Marlin 對應的 `B=512` 思考預算上限（`--reasoning-budget 512`），以及零額外 VRAM 開銷的 n-gram speculative drafting（`--spec-type ngram-simple`）。你也可以直接在瀏覽器透過 [Hugging Face Space](https://huggingface.co/spaces/SimeronAI/Marlin-4B-Demo) 試用 `Marlin-4B`、在免費 T4 GPU 的 [Google Colab](https://colab.research.google.com/github/simeronAI/marlin/blob/main/examples/marlin_4b_colab.ipynb) 上以 **60 tok/s** 執行，或下載 `Marlin-4B-Q4_K_M.gguf` 匯入 PocketPal AI（iOS／Android）與 LM Studio（若 LM Studio 回報 `llama-server` 在就緒前即退出，請將 Speculative Decoding 從 `MTP` 切換為 `Off`）。

### 安裝 `marlin-kv` PyTorch 原語

```bash
git clone https://github.com/simeronAI/marlin.git
cd marlin
pip install -e .
python -m unittest discover -s tests -v
```

核心使用範例（Phase 1 投影回 `E_in`、Phase 2 寫入 `BOS` 後方的虛擬前綴槽位，以及選用的 `O(1)` 長度多跳暫存器覆寫）：

```python
import torch
from marlin import (
    inject_virtual_prefix,
    overwrite_register_slots,
    soft_decode_topk_module,
)

# Phase 1: project intermediate post-norm loop state onto input embedding table E_in
z_slot, slot_logits = soft_decode_topk_module(
    hidden=h_p1[:, -1, :],
    lm_head=model.lm_head,
    embed_weight=embed_weight,
    k=128,
    tau=1.0,
    match_embed_rms=True,
)

# Phase 2: write M latent slots right after BOS -> [BOS, z_1..z_M, x_2..x_T]
phase2_embeds, phase2_mask = inject_virtual_prefix(
    prompt_embeds=prompt_embeds,
    memory_slots=z_slot.unsqueeze(1),
    attention_mask=attention_mask,
)

# Optional O(1)-length multi-hop register update
next_hop_embeds = overwrite_register_slots(
    seq_embeds=phase2_embeds,
    new_slots=next_z_slot.unsqueeze(1),
    n_prev_slots=1,
)
```

### 其他執行環境（Ollama 本地 Modelfile、vLLM 與 NVIDIA Automodel）

透過本地下載的 `Modelfile` 匯入 Ollama：

```bash
# One-line Ollama chat (auto-loads Q4_K_M + concise system prompt + temperature 0.0)
ollama run hf.co/SimeronAI/Marlin-4B --hidethinking

# Or download and import locally via the bundled Modelfile
hf download SimeronAI/Marlin-4B Marlin-4B-Q4_K_M.gguf Modelfile --local-dir .
ollama create marlin-4b -f Modelfile
ollama run marlin-4b --hidethinking
```

使用 **vLLM** 部署伺服：

```bash
vllm serve SimeronAI/Marlin-4B --dtype bfloat16 --max-model-len 32768 --reasoning-parser deepseek_r1
```

透過 **NVIDIA Automodel** 載入 `Marlin-4B-Dory`：

```python
import sys
import torch
from huggingface_hub import snapshot_download
from transformers import PreTrainedTokenizerFast

sys.path.insert(0, "Automodel")
from nemo_automodel.components.models.common import BackendConfig
from nemo_automodel.components.models.dory2 import Dory2Config, Dory2ForCausalLM

local_dir = snapshot_download("SimeronAI/Marlin-4B-Dory")
tok = PreTrainedTokenizerFast.from_pretrained(local_dir)
cfg = Dory2Config.from_pretrained(local_dir)
backend = BackendConfig(attn="sdpa", gated_delta_product="torch", linear="torch", rms_norm="torch", rope_fusion=False)
model = Dory2ForCausalLM.from_pretrained(local_dir, config=cfg, backend=backend, torch_dtype=torch.bfloat16).to("cuda")
```

## Marlin 的運作原理

在迴圈式語言模型（looped language models）中，中間隱藏狀態會逐漸偏離輸入嵌入流形 `E_in`，而且反覆原地覆寫同一個 token 位置。Marlin 完全不新增任何架構參數，僅透過兩個階段解決這個問題：

1. **輸入提示 tokens**：`x_1..x_T` 進入第一階段（Phase 1），產生中間迴圈隱藏狀態 `h_p1`。
2. **投影回 `E_in`（Phase 1）**：透過 `soft_decode_topk_module` 執行 top-k soft decoding，並搭配 RMS（均方根）尺度對齊，將中間隱藏狀態投影回輸入嵌入空間 `E_in`。
3. **寫入專用 KV 記憶體（Phase 2）**：將投影後的潛在槽位（latent slots）`z_1..z_M` 緊接在 `BOS` 之後寫入專用 KV 記憶體，搭配原本的提示 tokens 構成 `[BOS, z_1..z_M, x_2..x_T]`。
4. **有界靜默推理**：在最多 **512 個槽位**（`<= 512` slots）的邊界內進行內部推理。
5. **直接輸出答案**：完成內部運算後直接輸出精簡答案（在數學與科學題上，可見輸出僅約 **5 到 8 個 tokens**）。

## 重現 Paper 1 實驗

安裝 `requirements.txt`（`Ouro` 與 `Huginn` 需使用 `transformers==4.57.6`，`NVIDIA Dory 1.0-4B` 需使用 `transformers>=5.27.1`），接著依序執行以下指令：

```bash
pip install -r requirements.txt
python experiments/dory_and_huginn_fullft.py --stage dory --out-dir out/
python experiments/dory_and_huginn_fullft.py --stage huginn --out-dir out/
python experiments/balesni_ouro_huginn.py --work-dir out/ --arms t1_multislot_M4_bridgecommit,t2_ouro26b_bridgecommit_M4
python experiments/matched_1ep_controls.py --work-dir out/ --out-dir out/
python experiments/extrapolation_100hop_and_gsm8k.py --out-dir out/
python experiments/wikipedia_twohopfact.py --work-dir out/
python experiments/ablations_and_latency.py --out-dir out/
```

## 貢獻、引用與授權

PR 提交規範與漏洞通報方式分別見儲存庫中的 `CONTRIBUTING.md` 與 `SECURITY.md`。

```bibtex
@misc{sarantinos2026marlin,
  title={Marlin: Recurrent KV Memory for Looped Language Models},
  author={Sarantinos, Konstantinos and Sarantinos, Gregory},
  year={2026},
  eprint={2612.39723},
  archivePrefix={arXiv},
  primaryClass={cs.LG},
  url={https://arxiv.org/abs/2612.39723}
}
```

授權條款方面，`marlin-kv`、`Marlin-4B` 與 `Marlin-9B` 皆以 **Apache-2.0** 釋出；`Marlin-4B-Dory` 則沿用上游 `NVIDIA Dory 2.0-4B` 的 **OpenMDW-1.1** 授權。

<div class="sep">· · ·</div>

## 零參數巧思值得喝采，但「No-Think 橫評」與標題誤差仍得先看清

Marlin 最具技術含金量的部分，其實不在跑分排行榜，而在它精準打中了迴圈式語言模型（looped LLMs）一個容易被忽視的幾何病灶：**中間層的 hidden state 根本不在輸入嵌入流形 `E_in` 上**，反覆塞回同一個 token 位置只會互相覆寫。只靠 top-k soft decoding 加 RMS 尺度對齊，把潛在狀態投影回既有嵌入空間、再挪到 `BOS` 後方的 KV cache 當作「暫存器」，不加任何參數就把未見兩跳組合從 0.0% 拉到 98.4%–99.6%。對研究本機端側推理與潛在空間推理（latent reasoning）的團隊而言，這比單純靠超長 CoT 硬堆準確率要優雅得多，也更省頻寬與電量。

不過，在實際把 `Marlin-4B` 拿進日常工作流前，至少有三個常被社群熱度掩蓋的盲點值得冷靜檢視。

第一是 **「跨體量比較」的評測口徑落差**。該專案在 Hacker News 討論串以「擊敗 Mistral 24B 與 Gemma 12B」引爆關注，但攤開儲存庫自己的基準表就能發現，`Gemma 4 12B` 在六項平均拿下 78.0%，領先 `Marlin-4B`（66.0%）整整 12 個百分點，在 LiveCodeBench v6（43.4% 對比 27.4%）與 MATH-500（87.4% 對比 71.8%）的差距更為懸殊——`Marlin-4B` 贏的是體積（2.6 GB 對 7.5 GB）與解碼速度（11.2 s 對 45.8 s），並非絕對分數。此外，這組評測把所有對照模型都強制壓進 `enable_thinking=False` 的 No-Think 模式，並拿來與內建 `B=512` 有界思考槽位的 Marlin 對比；一旦讓 `Gemma 4 E4B` 等模型開啟正常思考模式，排名與差距都會大幅改寫。

第二是 **「基準特化」與通用泛化的距離**。Marlin-4B 雖然把數學與科學題壓縮成 5 到 8 個可見輸出 token，在窄域推理基準上極為亮眼，但 `LiveCodeBench v6` 的 27.4% 與 `IFEval` 的 78.4% 也提醒開發者：4B 小模型在面對開放式指令、長程除錯、工具呼叫穩定度與多模態任務時，依然有先天容量天花板。加上論文本身也坦言，固定槽位會在 GSM8K 與 CRUXEval 上飽和，第二階段在僅 60 筆希臘語低資源鏈上也會過擬合——「把思考藏進 KV cache」並不等於能免費獲得無限推論深度。

第三則是 **對照基準的新鮮度**。用來當標題焦點的 `Devstral Small 2 24B` 與 `Ministral 3` 系列，在迭代以月計的開源生態裡未必仍是各家最強代表；而在端側真正要落地時，除了模型大小與 tok/s，開發者更在意的是量化相容性（如 `Marlin-4B` 必須仰賴 `llama.cpp >= 1.2.0` build `13368+` 才支援融合張量，LM Studio 也得手動關掉 `MTP` 推測解碼）以及提示詞穩定性。

即便扣除行銷包裝，`Marlin-4B` 與 `marlin-kv` 依然是 2026 年底非常值得動手一試的開源作品：2.6 GB、Apache-2.0、完整公開 `eval_results/` 原始 JSON，再加上連 `NVIDIA Dory 2.0-4B` 都能靠零外部教師自我蒸餾把快速模式 MATH-500 拉高 48.6 個百分點——這證明「讓小模型學會整理自己的草稿空間」，很可能是 2027 年端側推理最具性價比的突破口。對多代理與邊緣架構師來說，它真正的啟發在於：**未來未必需要所有步驟都呼叫前沿雲端大模型，但前提是得用真實任務（而非只看 No-Think 單一表格）來驗證 4B 專家模型能否扛得住邊界案例。**
