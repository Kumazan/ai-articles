---
title: "決策模型的推論工程：如何讓純 Prefill 模型在百毫秒內大規模運行"
description: "Baseten 解析決策模型的推論工程：拿掉 decode、混用區塊雙向注意力，並以單請求多問題平行處理與水平擴展，將生產延遲壓到百毫秒內。"
date: 2026-12-24
author: Philip Kiely, Michael Feil (Baseten)
layout: post
permalink: /2026-12-24/baseten-inference-engineering-for-decision-models.html
image: /2026-12-24/og-baseten-inference-engineering-for-decision-models.png
---

<div class="hero-badge">AI News · 2026-12-24</div>

![](/ai-articles/2026-12-24/og-baseten-inference-engineering-for-decision-models.png)

**原文連結：** [Inference engineering for decision models](https://www.baseten.co/blog/inference-engineering-for-decision-models/)

## 摘要

- 決策模型（decision models）是一種新興 AI 模型型態，根據輸入的狀態（state）、問題清單與候選選項快速做出低成本判斷，廣泛應用於模型路由、網頁操作代理與資料標註。
- 與傳統 LLM 最大的推論差異在於「只有 prefill、沒有 decode 階段」：決策結果與各選項機率直接由 prefill 產出，大幅改變底層服務設計。
- Baseten 旗下 Base Labs 已訓練並開源 5 款 2B 至 31B 的決策模型（基於 Gemma 4 與 Qwen3.5），架構上在標準因果注意力（causal attention）之間定期混入區塊雙向注意力層（block-bidirectional attention），讓模型能綜觀完整狀態再作答。
- 雙向注意力會破壞跨請求的前綴 KV Cache 重用，因此決策模型 API 不提供 cached token 折扣；但因為雙向注意力僅作用於單一狀態區塊、問題序列仍採因果注意力，單次請求可一次夾帶數百個問題而只處理一次狀態，將消耗從 `(state_tokens * question_count) + question_tokens` 降至 `state_tokens + question_tokens`。
- 生產環境的延遲目標往往低於 100 毫秒（最小模型可達 30 至 50 毫秒），因此不採用多卡模型平行化，而是以 FP8 跑在單張 H100 或 B200 上，改靠大量副本水平擴展、低批次大小與極速冷啟動（最大模型小於 60 秒，`elephant` 過去一週 1,200 次冷啟動平均初始化僅 2 秒、執行環境啟動 11 秒）來撐住流量。

<div class="sep">· · ·</div>

本文詳細說明如何在生產環境中，以極低延遲與大規模吞吐部署並運行決策模型（decision models）的推論工程實作。

決策模型是一種新的 AI 模型型態，能根據給定的狀態（state）、一組問題清單，以及每個問題對應的候選選項，快速且低成本地做出判斷。這類模型目前廣泛用於模型路由（model routing）、網頁瀏覽操作（web navigation）與資料標註（data labeling）等各種場景。

雖然決策模型建立在大型語言模型（LLM）骨幹之上，但它們嶄新的架構、輸入結構與嚴苛的延遲目標，為推論工程師帶來了全新的挑戰。其中最大的變化在於：決策模型的推論過程**只使用 prefill，沒有 decode 階段**，決策結果會直接從 prefill 階段產生。

截至本文撰寫時，Baseten 旗下的 Base Labs 團隊已訓練並開源了五款決策模型。下表依序整理這五款模型的名稱、參數量與架構規格，以及所採用的基礎模型：

| 模型 | 參數量與架構 | 基礎模型 |
| --- | --- | --- |
| [bison-1](https://www.baseten.co/library/bison-1/) | 31B | Gemma 4 31B IT |
| [mammoth-1](https://www.baseten.co/library/mammoth-1/) | 27B | Qwen3.5-27B |
| [groundhog-1](https://www.baseten.co/library/groundhog-1/) | 26B A4B MoE | Gemma 4 26B A4B IT |
| [elephant-1](https://www.baseten.co/library/elephant-1/) | 9B | Qwen3.5-9B |
| [joey-1](https://www.baseten.co/library/joey-1/) | 2B | Qwen3.5-2B |

接下來將深入拆解，要在生產環境中以超低延遲大規模提供這些模型的服務，背後需要哪些推論工程設計。

## 決策模型的推論呼叫範例

送往決策模型的單次請求包含兩個部分：

- **狀態（State）**：模型用來理解當前世界狀況所需的完整脈絡。
- **問題（Questions）**：交給模型判斷的決策清單，以及每個問題可供挑選的選項。

其中，狀態可以是多模態的，能同時接受圖片與文字。

舉例來說，假設有一個代理程式正使用決策模型來操作網頁，目標是購買兩本《Inference Engineering》。在執行流程的某個時間點，決策模型會收到一張網頁截圖與文字提示作為狀態，接著被詢問下一步該點擊哪一個按鈕。

寫成程式碼時，這會是一組包含完整請求上下文的字典結構：

```python
import base64, os, requests

screenshot = base64.b64encode(open("product_page.png", "rb").read()).decode()

resp = requests.post(
    "https://inference.baseten.co/v1/systemone",
    headers={"Authorization": f"Bearer {os.environ['BASETEN_API_KEY']}"},
    json={
        "model": "decision-models/baseten-bison-latest",
        "state": {"messages": [{"role": "user", "content": [
            {"type": "text", "text": "Goal: buy 2 copies of Inference Engineering."},
            {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{screenshot}"}},
            {"type": "text", "text": "[1] button '+'\n[2] button 'Add to cart'\n"
                                     "[3] button 'Buy with Shop Pay'\n[4] link 'Cart'"},
        ]}]},
        "questions": {"next_action": {
            "type": "choice",
            "instructions": "Which element should the agent interact with next?",
            "criteria": {
                "1": "Increase the quantity",
                "2": "Add the item to the cart",
                "3": "Check out immediately with Shop Pay",
                "4": "Open the cart",
            },
        }},
    },
)
print(resp.json())
```

模型會回傳它選定的結果，以及它分配給其他選項的機率值。這份 JSON 回應會針對每一個問題給出一組結果：

```json
{
  "next_action": {
    "choice": "1",
    "probabilities": { "1": 0.984, "2": 0.010, "3": 0.005, "4": 0.001 }
  }
}
```

對決策模型發出的單次請求，也可以針對同一份狀態同時詢問多個問題。在這個例子裡，我們還能順便詢問書籍是否有庫存、支援哪些幣別，以及可寄送到哪些國家。模型會在同一份回應裡，一次給出所有查詢的資訊或對應的點擊指示。

## 決策模型架構

就跟 embedding 與 reranking 模型一樣，決策模型通常體型精巧。Baseten 的決策模型參數量落在 20 億（2B）到 310 億（31B）之間，較小的模型規模有助於實現高速且具成本效益的推論。

決策模型同樣能受惠於混合專家（mixture of experts，MoE）架構，例如 `groundhog-1`：它具備相當於自身四分之一大小密集模型的效能表現，同時保留了總參數量一半大小密集模型的智慧水準。

儘管決策模型以 LLM 為基礎，但兩者在架構上有一個關鍵差異。

決策模型會在特定層套用**雙向注意力遮罩（bidirectional attention masks）**。傳統 LLM 只使用因果注意力（causal attention），每個 token 只能關注序列中位於它之前的 token。而基於 Gemma 4 31B 打造的 `bison-1`，則在每五層標準因果注意力層之後，混入一層**區塊雙向注意力層（block-bidirectional attention layer）**。這些雙向層會關注整個區塊，而不只是前面的 token。許多同樣改編自 LLM 骨幹的主流 embedding 與 reranking 模型，也採用了類似的雙向注意力層設計。

區塊雙向注意力能讓決策模型在回答問題時綜觀整個狀態的完整上下文；而且因為沒有 decode 階段、不需要逐步生成輸出序列，原本必須全程維持因果注意力的限制也隨之解除。

這些注意力層的實際數量與排列方式，取決於背後的基礎模型架構。舉例來說，`groundhog-1` 共有 30 層，其中包含 5 層均勻分布的區塊雙向注意力層。

## KV Cache 重用

在一般 LLM 推論中，KV Cache 重用（KV cache re-use）透過跳過跨請求共享前綴的 prefill 計算來加速推論。如果一筆請求的前一萬個 token，與近期另一筆請求的前一萬個 token 完全相同，推論引擎就能直接讀取先前請求的 KV Cache 結果、免去重算 prefill。這類快取命中的 token，在成本與延遲上都只有標準輸入 token 的一小部分。

KV Cache 之所以能夠跨請求重用，仰賴的正是因果注意力：前綴中的 token 只會關注比自己更早出現的 token，不會受到後方 token 影響，因此無論後面接著什麼內容，共享前綴算出的 KV Cache 數值都完全一致。

然而，雙向注意力打破了這個前提。由於注意力計算必須涵蓋整個序列，前綴無法在不同請求之間重複使用。也因此，決策模型 API 並不提供 cached token 計價，因為它無法受益於跨請求的 KV Cache 重用。

不過，決策模型架構內部仍保留了一項關鍵最佳化，能避免不必要的重複運算。

區塊雙向注意力只作用於**特定區塊內部**的 token——這正好對應到輸入的「狀態（state）」，而後續的問題序列仍採用因果注意力處理。正因如此，即使單筆請求包含數百個問題，系統也只需要在該次請求中處理一次狀態即可。

這讓實際消耗的 token 計算量變成 `state_tokens + question_tokens`，而不是 `(state_tokens * question_count) + question_tokens`，使輸入序列的處理速度大幅提升、成本顯著下降。

這項特性也改變了開發者與決策模型的互動模式：傳統語言模型適合反覆來回的迭代式呼叫，但決策模型則更適合在單次請求中**平行提出多個問題**，而非逐題循序詢問。

## 低延遲基礎設施

在生產環境中運行決策模型有極為嚴格的延遲要求——目標往往要壓在 100 毫秒以下，最小的模型甚至低至 30 到 50 毫秒。如此明確的延遲門檻，直接決定了整套技術堆疊的基礎設施設計取捨。

在推論服務層面，這類模型不需要模型平行化（model parallelism）。較小的決策模型單靠一張 H100 GPU 就裝得下，較大的模型則受惠於 B200 的餘裕空間。搭配 FP8 格式運行時，即使面對極長的輸入序列，也不需要拆到多張晶片執行。

多出來的算力資源，反而應該用來做**水平擴展（scale horizontally）**。決策模型通常以低批次大小（low batch sizes）運行；只要輸入序列夠長（達到數千個 token 的等級），單一請求就足以打滿一張 GPU。透過部署大量副本（replicas），再搭配簡潔的路由器與負載平衡器，就能有效壓低排隊等候時間。

為了讓自動擴展（autoscaling）在這種架構下真正可行，冷啟動（cold starts）速度必須極快。受惠於 Baseten Delivery Network、快取映像檔與快速啟動機制，即使是體型最大的模型，團隊也能在不到 60 秒內把推論服務拉起來。在自家 model-apis 服務上，根據過去一週共 1,200 次冷啟動的實測數據，`elephant` 決策模型的映像檔與權重初始化平均僅需約 2 秒，執行環境啟動時間則為 11 秒。

## 在 Baseten 上使用決策模型

Baseten 的研究部門 Base Labs 已打造出五款不同規模的前沿級決策模型；根據 Artificial Analysis 等獨立評測機構的測試，這些模型在同級規模中展現出領先的智慧、效能與成本表現。

目前決策模型在 Baseten 上同時提供按 token 計費的 model APIs 與專屬部署（dedicated deployments）兩種方案，兩者底層皆採用支援自助部署的 [Baseten Embedding Inference (BEI)](https://docs.baseten.co/engines/bei/overview) 執行環境，針對這套新架構提供最先進的推論效能。開發者可以[直接試用 bison-1 等決策模型](https://www.baseten.co/library/bison-1/)、設定[決策模型專屬部署](https://docs.baseten.co/engines/bei/decision-models)，或是[下載模型權重](https://huggingface.co/baselabs/bison-1)自行展開推論工程調校。

<div class="sep">· · ·</div>

## 把「做選擇」從生成任務拆出來，推論架構才開始回到正軌

這篇文章點出了一個在 AI 代理系統裡長期被忽略的結構性浪費：實務上大量呼叫——像是模型路由、網頁操作挑按鈕、內容護欄判定、或是批次資料標註——本質上都只是「在有限選項裡做分類與排序」，而不是開放式寫作。過去工程團隊習慣直接丟給通用 LLM，再硬套 Structured Outputs 或讓模型先生成一串推理文字，結果把時間全花在受記憶體頻寬綁死的自回歸 decode 階段。把任務拆成「純 prefill 決策模型」後，不只延遲能壓到 30 至 100 毫秒，直接回傳的機率分布（probabilities）也讓系統多了一層實用的工程槓桿：高信心直接放行，低信心或邊界案例再升級交給昂貴的前沿推理模型。

但這套設計並不是沒有代價，最大的取捨就寫在 KV Cache 這一節。因為區塊雙向注意力會讓跨請求前綴快取失效，決策模型 API 沒有 cached token 折扣。這意味著使用模式必須跟著徹底改寫：如果是「同一份長文件或同一張截圖，一次要問幾十個結構化問題」（例如商品頁多欄位抽取、多條合規規則同時檢查），`state_tokens + question_tokens` 的架構優勢會非常明顯；反過來說，如果是在多輪對話或高頻操作網頁的代理迴圈裡，每一輪只微調一點狀態卻得重跑整個 state prefill，它與「吃得到 90% 以上前綴快取折扣的小型自回歸模型」之間的成本與延遲消長，就必須靠實際流量壓測來驗證，不能直接假設純 prefill 永遠最省。

另外，從第一方工程部落格的角度來看，文中仍有幾項上線評估時不可或缺的關鍵指標尚未揭露：其一，文章提到 30 至 100 毫秒的目標與 `elephant` 的 2 秒／11 秒冷啟動數據，但缺少附帶高解析度截圖或長文本時的 P95／P99 尾端延遲分布；其二，在 FP8 量化下，選項機率分布的校準度（calibration）會不會出現過度自信，直接影響系統拿機率設閾值的可靠度；其三，當單次請求塞入數百個問題時，長序列注意力是否會造成準確率衰減。對正在最佳化代理工作流的工程團隊而言，最務實的做法不是全面汰換現有 LLM，而是先盤點系統內「高頻、選項封閉、且能把多個檢查點合併成單次請求」的節點（如前置路由與批次審查），用真實資料集對比延遲、成本與校準準確度，再決定要不要把決策層獨立出來。
