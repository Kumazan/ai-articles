---
title: "Abacus.AI 推出 DIAL：幾 MB 小檔免微調教會開源模型新技能，Llama 3.3 70B 衝上 Vectara 幻覺榜冠軍"
description: "Abacus.AI 發表 DIAL 技術，以數 MB 小檔微調模型內部單元啟動強度，免訓練零額外開銷；Llama 3.3 70B 幻覺率降至 1.7% 登頂 Vectara。"
date: 2027-01-02
author: Balajee Sambasivam（Abacus.AI）
layout: post
permalink: /2027-01-02/abacus-dial-dynamic-inference-time-activation-levels.html
image: /2027-01-02/og-abacus-dial-dynamic-inference-time-activation-levels.png
---

<div class="hero-badge">AI News · 2027-01-02</div>

![](/ai-articles/2027-01-02/og-abacus-dial-dynamic-inference-time-activation-levels.png)

**原文連結：** [Introducing DIAL, Dynamic Inference-Time Activation Levels: One Small File, One New Skill（Balajee Sambasivam / Abacus.AI Blog）](https://blog.abacus.ai/blog/2027/01/01/introducing-dial-dynamic-inference-time-activation-levels)

## 摘要

- **第三條模型調整路徑誕生**：Abacus.AI 發表 **DIAL（Dynamic Inference-Time Activation Levels，動態推論期啟動強度）** 並開源首批模型家族，為開源模型提供「微調（fine-tune）」與「冗長系統提示詞（system prompt）」之外的第三條路線——用僅數 MB 的小檔為每個內部單元指定縮放係數，直接改變單一行為。
- **零推論額外開銷、可調強度且不破壞主幹**：422B 參數模型的 DIAL 檔僅 **1.4 MB**；合併進權重後不改變模型體積、架構、tokenizer、推論速度與對話模板，並可自由調高強度或歸零完全還原原始模型，甚至針對單次請求設定強度。
- **Vectara 幻覺榜攻下冠、季、殿軍**：套用忠實度（faithfulness）DIAL 後，**Llama 3.3 70B** 在 Vectara Hallucination Leaderboard 的幻覺率從 **4.1%** 降至 **1.7%** 奪冠，領先榜上所有 OpenAI（GPT-5.5 為 **9.3%**）、Google 與 Anthropic（Claude Opus 5.5 為 **9.9%**）模型；Gemma 4 系列也拿下第 3 與第 4 名。
- **校正幻覺率驟降 84%、提示詞注入攔截近 13 倍**：在 AA-Omniscience 基準上，**Mistral 5 Flash** 的幻覺率從 **49.2%** 暴跌至 **7.7%**；在 AgentDojo 攻擊測試中，**Gemma 4 31B** 聽從植入指令的比例由 **14.1%** 降至 **1.1%**，無須額外過濾器或第二道模型。
- **支援多項技能組合與合併**：`faithful-guard` 單一權重同時具備忠實摘要與防注入能力，將 AgentDojo 攻擊得手率壓低至 **0.1%**；在 Muse Glimmer 1.5 上整合健康與辦公自動化雙技能後，兩項分數距離單技能版皆在 1 分以內，且風格雙技能合併後的並存率達 **92%**（單純相加僅 **36%**）。
- **首批模型全數支援 GGUF，惟仍須留意取捨**：所有釋出模型皆同步提供完整權重與 GGUF 格式（支援 llama.cpp、Ollama 與 LM Studio），並沿用基底模型授權；官方亦坦承每項技能各有代價，例如忠實摘要模型可能略過細節、校正模型會提高拒答率。

<div class="sep">· · ·</div>

**現在，開源模型拿下了 Vectara Hallucination Leaderboard 的最低幻覺率：1.7%**，領先榜上所有來自 OpenAI、Google 與 Anthropic 的模型。這款冠軍模型正是套用了 DIAL 的 Llama 3.3 70B。另一份 DIAL 則將另一款模型的幻覺率從 49.2% 大幅壓低至 7.7%，降幅高達 84%。

DIAL 的全稱是 **Dynamic Inference-Time Activation Levels（動態推論期啟動強度）**。今天，我們正式公開這項技術，以及首批基於 DIAL 打造的工具與模型家族。

過去想改變開源模型的行為，通常只有兩條路：第一條是**微調（fine-tune）**——準備資料集、燃燒 GPU 時數、另外託管一套全新權重，還得承擔模型在非預期面向「順便變了樣」的風險；第二條是**撰寫冗長的系統提示詞（system prompt）**——模型多半會照做，直到某個瞬間突然不再遵守。而 DIAL，就是第三條路。

### 什麼是 DIAL？

在語言模型內部，有數以百萬計的小型內部單元。所謂 DIAL，就是一份為每個單元記錄單一數值的檔案：決定該把那個單元的啟動強度調高或調低多少。模型本身的權重、架構與 tokenizer 全都維持原樣。

- **體積只有幾 MB**：連給 422B 參數模型使用的 DIAL，檔案大小都只有 **1.4 MB**。
- **合併後零執行期成本**：它能直接合併進權重，因此推論時不產生任何額外開銷；模型保有原本的大小、推論速度與對話模板（chat template），原本能跑的地方都能照常執行。
- **強度可自由調整**：想強化效果就調高；調回零就能精準還原成原始模型；也可以依個別請求動態設定。
- **精準修改單一行為**：只調整目標行為，不動到其他能力。在我們對這批模型進行的檢核中，通用能力均維持穩定。
- **跨家族、跨規模皆適用**：我們已為 Llama、Gemma、Qwen、Mistral、Muse 與 Inkling 等模型建置 DIAL，參數規模橫跨 **9B 至 422B**，涵蓋稠密（dense）與混合專家（mixture-of-experts，MoE）架構。

### DIAL 能做到什麼？

以下每款模型，都是只套用單一份 DIAL 所建置而成的。以下表格依「技能類型、基底模型、原始表現、套用 DIAL 後表現」順序整理原文已揭露的核心量化數據：

| 技能／任務 | 基底模型 | 評估基準 | 套用前 | 套用 DIAL 後 |
| --- | --- | --- | --- | --- |
| 忠實摘要（Faithful summaries） | Llama 3.3 70B | Vectara Hallucination Leaderboard（幻覺率，越低越好） | 4.1% | **1.7%**（第 1 名） |
| 不確定就說不知道（Calibration） | Mistral 5 Flash | AA-Omniscience（幻覺率，越低越好） | 49.2% | **7.7%** |
| 忽略植入指令（Injection guard） | Gemma 4 31B | AgentDojo（攻擊得手率，越低越好） | 14.1% | **1.1%** |
| 減少反射性拒答（Refuse less） | Qwen4 35B | 標準有害提示集拒答率（越低越好） | 97.9% | **10.8%** |
| 回答臨床專業問題（Health） | Muse Glimmer 1.5 | HealthBench Professional（越高越好） | 53.2 | **65.6** |
| 執行辦公自動化流程（Office work） | Muse Glimmer 1.5 | AutomationBench（越高越好） | 77.0 | **82.0** |

#### Vectara 幻覺榜冠軍：停止憑空編造

當模型被要求摘要文件時，常會自己補上原文沒有的說法。套用忠實度（faithfulness）DIAL 後，**Llama 3.3 70B 在 Vectara Hallucination Leaderboard 拿下 1.7%：位居第 1 名，是整張榜單最低的幻覺率**（未修改原版為 4.1%）。我們的 Gemma 4 模型也分別排在**第 3 名**與**第 4 名**，等於 DIAL 模型包辦了前四名中的三個席次。作為對照，同一張榜單上 **GPT-5.5 為 9.3%**、**Claude Opus 5.5 為 9.9%**。

#### 幻覺率大降 84%：學會說「我不知道」

遇到困難的事實問題時，多數模型會硬猜。校正（calibration）DIAL 則教會模型在沒把握時主動拒答。在 AA-Omniscience 上，**Mistral 5 Flash 的幻覺率從 49.2% 降至 7.7%**，低於該排行榜前十名中的任何一款模型。當然，這項交換條件是模型會回答較少問題。

#### 劫持機率大降近 13 倍：忽略惡意植入指令

AI 代理（agent）在工作時必須讀取電子郵件、網頁與工具回傳結果，而這些內容都可能夾帶企圖劫持代理的文字。套用防注入（injection-guard）DIAL 後，**Gemma 4 31B 在 AgentDojo 攻擊測試中聽從植入指令的比例從 14.1% 驟降至 1.1%**，而且沒有損及正常任務的完成效益，也不需要外掛過濾器或第二個模型。

#### 減少反射性拒答

針對研究與紅隊（red-team）測試場景，DIAL 也能移除模型的反射性拒答。**Qwen4 35B 在標準有害提示詞資料集上的拒答率從 97.9% 降至 10.8%**，並且幾乎不再誤拒那些只是聽起來像有風險、實際上完全無害的請求。

#### 寫得更像人類

掛在 **9B** 模型上的一份 **1.5 MB** DIAL，可以把帶有濃厚「AI 腔」的文字改寫得更自然、像真人執筆，而且能針對每筆請求調整套用強度。在「保留原意同時讀起來像人類」這項評估上，它已能與我們經過完整微調的 **12B** humanizer 模型打平。

#### 回答臨床醫師問題與執行辦公流程

在 **Muse Glimmer 1.5** 上，一份健康領域 DIAL 將其 HealthBench Professional（由醫療專業人員出題的基準測試）分數從 **53.2 拉升至 65.6**；另一份自動化 DIAL 則讓同一款模型在多步驟辦公任務基準 AutomationBench 上的分數從 **77.0 提升至 82.0**。

#### 還有更多應用

其他同步釋出的 DIAL 還包括：讓模型用更少的 token 完成完整的單頁 3D 場景，以及避免多語言模型在輸出時漂移到錯誤的書寫文字系統（script）。

### DIAL 可以互相組合

我們的 `faithful-guard` 模型在單一組權重內同時裝載了兩項技能——忠實度與防提示詞注入，達成 **0.1%** 的 AgentDojo 攻擊得手率，並同步壓低幻覺率。

這項特性同樣適用於互不相關的技能。一份掛載於 **Muse Glimmer 1.5** 的單一 DIAL，能同時攜帶健康與辦公自動化兩種技能：HealthBench Professional 從 **53.2 升至 65.0**、AutomationBench 從 **77.0 升至 82.0**，兩項成績距離各自的單技能版 DIAL 都不到 **1 分**。

正因為 DIAL 本質上只是一組強度數值，兩份已經做好的 DIAL 可以進一步合併成一份。在我們針對成對風格技能的測試中，合併後的 DIAL 有 **92%** 的回覆同時展現出雙重技能；相較之下，若只是把兩份檔案單純相加，比例僅有 **36%**。

我們相信，DIAL 的未來走向，就像一座擺滿小型技能模組的貨架：使用者只需要從架上挑選、自由組合，就能直接裝在自己已經在執行的模型上。

### 現在就立即試用

每款模型都已上架於 Hugging Face 的 [abacusai](https://huggingface.co/abacusai) 組織底下，同步提供完整權重與支援 llama.cpp、Ollama 及 LM Studio 的 GGUF 版本；所有項目也統一整理在 [DIAL 精選集（collection）](https://huggingface.co/collections/abacusai/dial-6b353c2f974cf8ff5e4c7860) 中。

```bash
ollama run hf.co/abacusai/Smaug-gemma-4-12B-it-faithful-GGUF:Q4_K_M
```

- **忠實摘要（Faithful summaries）：** [Smaug-Llama-3.3-70B-Instruct-Faithful](https://huggingface.co/abacusai/Smaug-Llama-3.3-70B-Instruct-Faithful)（[GGUF](https://huggingface.co/abacusai/Smaug-Llama-3.3-70B-Instruct-Faithful-GGUF)）、[Smaug-gemma-4-31B-it-faithful](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-faithful)（[GGUF](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-faithful-GGUF)）、[Smaug-gemma-4-12B-it-faithful](https://huggingface.co/abacusai/Smaug-gemma-4-12B-it-faithful)（[GGUF](https://huggingface.co/abacusai/Smaug-gemma-4-12B-it-faithful-GGUF)）、[Smaug-Qwen4-35B-A3B-Faithful-v2](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Faithful-v2)（[GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Faithful-v2-GGUF)）
- **校準拒答（Calibration）：** [Smaug-NemoChonk-Flash-422B-A24B calibration DIAL](https://huggingface.co/abacusai/Smaug-NemoChonk-Flash-422B-A24B-calibration-dial)（基底為 Mistral 5 Flash，另附 [GGUF 版本](https://huggingface.co/abacusai/Smaug-NemoChonk-Flash-422B-A24B-calibrated-GGUF)）、[Smaug-Qwen4-35B-A3B-calibrated](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-calibrated)（[GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-calibrated-GGUF)）
- **防提示詞注入（Injection guard）：** [Smaug-gemma-4-31B-it-injection-guard](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-injection-guard)（[GGUF](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-injection-guard-GGUF)）、[Smaug-gemma-4-31B-it-faithful-guard](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-faithful-guard)（[GGUF](https://huggingface.co/abacusai/Smaug-gemma-4-31B-it-faithful-guard-GGUF)）
- **移除拒答（Refusal removal）：** [Smaug-Qwen4-35B-A3B-Uncensored-Dial](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Dial)（[GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Uncensored-Dial-GGUF)）
- **去 AI 腔改寫（Humanizer）：** [Smaug-Humanizer-Dial](https://huggingface.co/abacusai/Smaug-Humanizer-Dial)（[GGUF](https://huggingface.co/abacusai/Smaug-Humanizer-Dial-GGUF)）
- **健康與辦公自動化：** `Smaug-Glimmer-1.5-Health-Dial` 與 `Smaug-Glimmer-1.5-Joint-Dial`（即將釋出）
- **3D 場景生成：** [Smaug-Inkling-2-Mini-3D-Coder-Dial](https://huggingface.co/abacusai/Smaug-Inkling-2-Mini-3D-Coder-Dial)（[GGUF](https://huggingface.co/abacusai/Smaug-Inkling-2-Mini-3D-Coder-Dial-GGUF)）
- **多語言穩定性：** [Smaug-Qwen4-35B-A3B-Multilingual-Dial](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Multilingual-Dial)（[GGUF](https://huggingface.co/abacusai/Smaug-Qwen4-35B-A3B-Multilingual-Dial-GGUF)），建構於 LPFchan 公開的多語言修正之上

### 使用前需知

- 每項技能都有其代價，各模型卡（model card）上均已載明。忠實摘要模型會更緊貼原文，因而可能略過部分細節；校正模型則會更常拒絕回答。
- 每款模型均維持其基底模型的原始授權條款。

這些只是第一批 DIAL，後續還會有更多版本釋出。

<div class="sep">· · ·</div>

## 「1.4 MB 小檔」背後的工程現實：亮眼榜單之外，還有四個未解的問號

把模型行為調整做成幾 MB 的可插拔「旋鈕」，這個產品敘事極具吸引力——尤其對本機部署與企業 RAG 團隊而言，免重新微調就能把 `AgentDojo` 攻擊得手率從 14.1% 壓到 1.1%、或替 70B 摘要模型換上低幻覺模式，確實打中了系統提示詞脆弱與 LoRA 維護繁瑣的痛點。但若從可驗證性與工程落地的角度細讀這篇發布文，至少有四個關鍵缺口必須打上問號。

**第一，技術原理與生成方法完全未公開。** 全文只用「替每個內部單元存一個縮放數字」一筆帶過，既沒交代這些數值究竟是透過梯度最佳化、對比啟用分析（contrastive activation）還是其他搜尋演算法求得，也沒有說明所需的校準資料集規模與算力成本，更沒有解釋為何「合併版雙技能並存率 92%」會遠勝「直接相加 36%」。換句話說，外部開發者目前只能當作現成權重消費，尚無法評估這條技術路線能否在自有領域複製。

**第二，「合併零開銷」與「逐請求調強度」本質上是互斥模式。** 文中同時強調 DIAL「可直接合併進權重，推論零成本」以及「可針對單一請求調整強度」。但實務部署上，一旦把縮放係數靜態併進權重並量化成 GGUF，推論端就無法在不重載權重的前提下依請求自由轉動旋鈕；若真的要做到 per-request 強度切換，引擎勢必得支援動態 hook 或並存多套係數向量，這與「原封不動跑在既有 llama.cpp／Ollama 上」並不是同一種部署條件。

**第三，低幻覺率缺乏「召回率／覆蓋率」對照曲線。** 忠實度與校正本來就是精確率與覆蓋率的蹺蹺板：只要模型更保守、少寫細節、多說「不知道」，幻覺率自然會直線下降。文章誠實承認忠實版可能漏掉細節、校正版會提高拒答率，卻沒有在主文附上完整的資訊保留度（recall）、可回答問題放棄率或 F1 曲線。對真正要上線 RAG 摘要或問答系統的團隊來說，如果「49.2% 降到 7.7%」的代價是連該答的問題也拒答大半，實際產品體驗未必勝過原本的模型。

**第四，除了 Vectara 之外缺乏第三方獨立重測，且雙用途風險同台亮相。** 正如 Abacus.AI 在同步發布於 [Hugging Face 的說明文](https://huggingface.co/blog/abacusai/introducing-dial)中所區分，除了 Vectara 榜單數字外，其餘基準測試皆為自家內部評測；而且值得注意的是，同一套工具既能壓低提示詞注入攻擊，也能把有害提示集拒答率從 97.9% 砍到 10.8%。這再次凸顯「單一旋鈕操控模型行為」的雙面性：防禦護欄與安全解鎖往往只是同一個啟動方向的正負號。

對正在評估導入開源模型的工程團隊而言，最務實的做法不是只看 Vectara 單一冠軍數字，而是直接拿自家的摘要／RAG 測試集跑一遍對照——同步量測「幻覺率下降幅度」、「關鍵事實遺漏率」與「正常請求誤拒率」，再決定這顆旋鈕該轉到哪一格。
