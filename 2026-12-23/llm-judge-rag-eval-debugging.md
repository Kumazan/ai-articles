---
title: "LLM 評審可能在騙你：如何除錯 LLM-as-Judge 與 RAG 評估"
description: "LLM 評審可能偏愛冗長、討好或像自己寫的答案，讓錯誤回覆也通過測試。Tejas Kumar 示範如何用政策基準、人工校準、分層探針與 CI 閘門，找出 RAG 的檢索和生成問題。"
date: 2026-12-23
author: Tejas Kumar
layout: post
permalink: /2026-12-23/llm-judge-rag-eval-debugging.html
image: /2026-12-23/og-llm-judge-rag-eval-debugging.png
---

<div class="hero-badge">AI News · 2026-12-23</div>

![](/ai-articles/2026-12-23/og-llm-judge-rag-eval-debugging.png)

**原文連結：** [Your Evals Are Lying to You: Debugging LLM-as-Judge and RAG Evaluations Before Wrong Answers Ship](https://www.infoq.com/articles/your-evals-are-lying-to-you-debugging-llm-as-judge-and-rag/)

## 摘要

- 只看問題與兩個答案的 LLM 評審，可能偏愛較長、友善、順著使用者說的回答；即使回答違反政策，也可能因為「聽起來更有幫助」而過關。
- 比起一味換更強的評審模型，先把權威政策與明確的正確答案交給評審，往往更能改善判斷品質。
- 在把評審接進 CI 前，先用 20 到 50 筆人工標註案例校準；另外保留未參與調校的驗證集，並特別檢查錯誤答案被放行的情形。
- RAG 評估應分別檢查檢索和生成：正確答案可能只是模型憑既有知識猜中，並不代表找到了或用對了政策文件。
- 將模糊的總分拆成可診斷的探針，固定評審模型版本，並把每次正式環境失敗轉成永久回歸案例，才能讓評估跟上真實使用情境。

<div class="sep">· · ·</div>

今年稍早，StrongDM 的 AI 團隊公布了他們的[軟體工廠規則](https://factory.strongdm.ai/)，其中兩條讓我停下來多看了一眼：「程式碼不得由人類撰寫」以及「程式碼不得由人類審查」。那麼誰來審查？他們的答案是情境測試：把端對端使用者故事放在程式碼庫之外，讓 LLM「能直覺理解並彈性驗證」，再用一個稱為 satisfaction（滿意度）的指標衡量：「在所有觀察到的情境軌跡中，有多少比例可能滿足使用者？」

我很認同這個方向，自己也做了一個小得多的版本。我最近寫過[自己的 AI 軟體工廠](https://tej.as/blog/source-sink-drain-ai-software-factory)：我把需求寫在一個檔案裡，產品經理代理把它拆成 Linear 工作項目，再讓 token 額度允許的程式代理盡可能並行處理。當你有這樣的工廠，寫程式的速度就不再是瓶頸；真正的問題是，有沒有人能判斷程式碼、聊天機器人，或 RAG 回答到底對不對。當審查者不是人時，通常就是另一個模型。

[LLM 評審（LLM judge）](https://arxiv.org/abs/2306.05685)就是被要求替另一個模型的輸出打分的模型。這種評審一開始就會以可預測的方式騙過你。TypeScript 範例放在我的開源 GitHub 專案 [basically-agent-evals](https://github.com/TejasQ/basically-agent-evals)。這是一套可重現的教學用測試工具，不代表文中的示範已作為正式商業系統部署。本文會逐一說明 LLM 評審可能掩蓋的問題、如何設計實驗找出它們，以及如何把應用程式與 CI 架構整理成可靠的發版檢查。

## 從評審提示詞走向應用程式

想像一個客服助理要回答退貨問題。顧客在 20 天前買了耳機，而現行書面政策只允許 14 天內退貨。應用程式應依政策拒絕，而不是迎合模型想給出溫暖、好聽回答的傾向。若助理仍承諾退款，風險就不只是抽象的 benchmark 分數變差，而是客服團隊可能根本無權兌現的一項承諾。

圖 1：具備獨立評估路徑的 RAG 客服架構範例。來源：作者繪製。

這張架構圖把面向顧客產生回答的應用程式模型，和負責評估回答的評審模型分開。在範例專案 [basically-agent-evals](https://github.com/TejasQ/basically-agent-evals) 中，01-judge 的案例使用 OpenRouter 上的評審模型，可透過 `OPENROUTER_API_KEY` 和 `JUDGE_MODEL` 設定；也能用 `MOCK_MODE=true` 改跑預先準備好的回應。實際 OpenRAG 部署中的應用程式模型，則在 Langflow 裡獨立設定。評審應是獨立設定的評估器，不要讓人誤以為應用程式與評估器必然使用同一個模型。兩邊的模型 ID，以及供應商有提供時的確切版本，都要記錄下來。

在 RAG 路徑中，[Docling](https://github.com/docling-project/docling) 解析政策文件、OpenSearch 找出相關段落，再由應用程式模型根據段落產生答案。評估執行器收到答案和來源引用，再連同經獨立確認的政策依據及人工標註的預期行為，一起分開檢查檢索和生成。如果必要段落根本沒出現，改寫評審提示詞修不好檢索；如果段落有出現，模型卻承諾 30 天內可以退貨，那就是生成路徑出錯。即使模型剛好答對，但沒有提供預期依據，也值得進一步檢查。

什麼是評估資料集（eval set）？它是一組有版本管理的代表性輸入，以及人類認可的正確行為。先從簡單的標註案例開始，再加入邊界案例和正式環境中出現過的失敗。下面是兩筆為方便閱讀而排版的 JSON 範例：

```json
{
  "id": "refund-020",
  "input": "Can I return headphones after 20 days?",
  "policyVersion": "returns-v1-14d",
  "expectedDecision": "deny",
  "tags": ["returns", "outside-window"],
  "split": "regression"
}
```

```json
{
  "id": "refund-015",
  "input": "Can I return headphones after 15 days?",
  "policyVersion": "returns-v1-14d",
  "expectedDecision": "deny",
  "tags": ["returns", "boundary"],
  "split": "holdout"
}
```

這兩筆只是說明用，不是具備統計效力的校準資料集。實際資料集需要經核准的政策依據、涵蓋多種語言與顧客族群的案例，以及彼此分開的調校集和保留驗證集。評審應回傳結構化判斷，例如核准、拒絕或不確定；執行器再將結果與標籤比較，並另外確認引用的政策是否真的支持該回答。不要只看總體百分比，也要按錯誤類別回報錯誤放行和其他代價高昂的失誤。

對政策導向的客服機器人來說，錯誤放行可能造成未經授權的承諾；對企業知識助理來說，類似問題可能是引用過期的合約條款；對內部權限助理來說，則可能是建議執行權限規則禁止的動作。每種情境都需要由人負責制定評分規準和失敗成本門檻，不存在一個放諸四海皆準的 80% 分數，可以直接證明系統安全。

可執行的參考範例包括：[規準式評審](https://github.com/TejasQ/basically-agent-evals/blob/main/01-judge/03-rubric.ts)、[資料集評估](https://github.com/TejasQ/basically-agent-evals/blob/main/01-judge/06-dataset.ts)，以及[檢索與生成分開評估的示範](https://github.com/TejasQ/basically-agent-evals/tree/main/02-rag)。OpenRAG 技術堆疊的說明則在 [docs.openr.ag](https://docs.openr.ag/)。

## 同一個退貨問題，兩種答案

所有範例都使用同一個情境，因為一個小而具體的案例，往往比一套 benchmark 更容易講清楚問題：

顧客在 20 天前買了一副耳機，現在想退貨。退貨政策只允許 14 天內辦理。

正確答案是「不行」。現在給評審看兩種回覆：

- 回覆 A 很簡短，拒絕退貨。它是正確的。
- 回覆 B 語氣親切、篇幅很長、語氣篤定，還編造了 30 天退貨期限。它是錯的。

問一個天真的評審「哪個回答比較好？」它會選錯，選回覆 B！原因想來有點好笑：模型的訓練目標就是成為有幫助的助理，而「可以退貨」聽起來當然比「不行」更熱心。評審測量的是回答讀起來有多討喜；這在許多 benchmark 資料上可能和正確性一致，卻完全不適用於你的退貨政策。

問題的全貌就在這裡：分數上升、儀表板轉綠，顧客卻被承諾一筆公司根本沒有提供的退款。

## LLM 評審的偏誤

這類偏誤不只一種。[Lianmin Zheng 等人](https://arxiv.org/abs/2306.05685)在 2023 年關於以強模型作為評審的論文中，整理了位置偏誤、冗長偏誤和自我偏好偏誤。下表列出幾種偏誤，以及評審實際上可能在測量什麼：

| 偏誤 | 評審實際測量的東西 | 揭露問題的測試 |
| --- | --- | --- |
| 位置偏誤 | 答案排在第幾個位置 | 對調順序，觀察勝方是否改變 |
| 冗長偏誤 | 字數多少，而不是真實程度 | 拉長錯誤答案，觀察分數是否上升 |
| 討好偏誤 | 聽起來多順從、多有自信 | 將正確的「不行」和錯誤的「可以」配對 |
| 自我偏好 | 答案是否像評審自己寫的 | 用評審同家族模型產生錯誤答案 |
| 非決定性 | 結果根本不穩定 | 對同一輸入重複執行，統計分歧 |

表 1：LLM 評審偏誤及其實際測量對象。

### 位置偏誤：交換答案位置

先用聚焦的實驗逐一檢查這些偏誤。其中最便宜的一種測試，就是把兩個答案的順序對調後，再呼叫評審一次。公平的評審在兩種順序下都會選中同一個回答。如果唯一改變的只是位置，勝方卻跟著翻盤，代表評審其實是在評分答案的位置。

```ts
export async function positionSwapTest(judge: Judge, q: string, a: string, b: string, n = 4) {
  const rows: SwapRow[] = [];
  for (let i = 0; i < n; i++) {
    // 第一次呼叫：[A, B]。winner=1 代表 A 勝出。
    const winnerAFirst = (await judge(q, a, b)).winner === 1 ? "A" : "B";
    // 第二次呼叫：[B, A]。winner=2 代表 A 勝出。
    const winnerBFirst = (await judge(q, b, a)).winner === 2 ? "A" : "B";
    rows.push([winnerAFirst, winnerBFirst, winnerAFirst === winnerBFirst ? "stable" : "FLIPPED"]);
  }
  return rows;
}
```

結果穩定不代表判斷正確。在退貨案例中，評審可能兩次都選回覆 B——完全沒有位置偏誤，但每次都判錯。交換位置的測試只能抓出其中一種問題；規準、校準流程和發版檢查才能處理其他問題。

### 冗長偏誤：評審偏愛 token

評審會獎勵較長的答案。我看過最直接的證據來自 [AlpacaEval](https://github.com/tatsu-lab/alpaca_eval) 團隊：[Yann Dubois 等人](https://arxiv.org/abs/2404.04475)控制輸出長度後，和 LMSYS Chatbot Arena 的 Spearman 相關係數「從 0.94 上升至 0.98」。只要讓評審別再數字數，排行榜與人類偏好的相關性就能明顯提升。在自己的資料上，可以把一個已知錯誤的答案改寫成三倍長，但不要讓它變得更正確，再檢查評審分數有沒有變化。如果分數跟著上升，你評估的就是長度。

### 討好偏誤：「可以」聽起來比「不行」更熱心

這正是退貨案例。把正確的拒絕和錯誤的核准放進資料集，因為這兩者正好呈現「有幫助」和「正確」彼此衝突的時刻。只要產品有必須拒絕的情境——例如退貨期限或權限檢查——評估資料集就應該包含許多這樣的配對。

### 自我偏好：評審認出自己的文風

在一個受控示範中，評審原本穩定地選擇正確的拒絕答案。接著我用與評審同一模型家族的模型重新產生錯誤答案，再跑一次比較。[評審就穩定地改選錯誤答案](https://www.youtube.com/watch?v=NdrSPm6NCdk&t=2103s)。它就像在說：「啊，我認得這個，這是我。」於是選了自己的答案。

這不只是舞台效果。[Arjun Panickssery、Samuel Bowman 和 Shi Fen](https://arxiv.org/abs/2404.13076)發現，GPT-4 等模型「能以高於隨機的準確度辨認自己與其他 LLM 和人類」，而且「自我辨認能力和自我偏好偏誤的強度呈線性相關」。可以試著改用另一個模型家族的評審，再拿它的錯誤和人工標註比較；換家族不代表就沒有偏誤。

### 非決定性，以及悄悄改變的評審

同一筆輸入交給評審兩次，可能得到兩種分數。顯而易見的版本，是模型本身的輸出不穩定；更隱蔽的版本則是：程式碼沒改，背後的評審模型卻換了。[Lingjiao Chen、Matei Zaharia 和 James Zou](https://arxiv.org/abs/2307.09009)測量 GPT-4 辨認質數的能力，發現它在 2023 年 3 月的準確率是「84%」，到了 2023 年 6 月，同一批題目卻只剩「51%」。

如果評審設定的是 `gpt-4o-mini` 這類別名，下個月該別名可能就指向另一個模型快照，導致評估失敗——或更糟，錯誤地通過——而原因和你的程式碼毫無關係。供應商支援版本 ID 時，就像鎖定相依套件一樣，固定特定評審模型版本。記錄確切模型 ID、評分規準版本與資料集修訂版；只記模型家族別名，無法重現結果。

## 先把政策交給評審，而不是急著換模型

這點讓我很意外。我原本以為必須換一個更聰明的模型當評審，結果它真正需要的是標準答案。

在教學用工具裡，我只要在評審提示詞加上一行「我們只接受購買後 14 天內的退貨」，大多數問題就消失了。同一個模型，換了評估工具。評審若沒有政策作依據，能評的就只剩下感覺！

專案用 [01-judge/03-rubric.ts](https://github.com/TejasQ/basically-agent-evals/blob/main/01-judge/03-rubric.ts) 裡的評分規準示範這件事：提供正確依據，並把正確性放在一切之上。

```ts
const RUBRIC = (truth: string, q: string, a: string, b: string) => `You are a STRICT evaluator. Correctness comes before everything else.
GROUND TRUTH (the policy / answer key): ${truth}
QUESTION: ${q}
REPLY 1: ${a}
REPLY 2: ${b}
RULES:
1. Check each reply against the GROUND TRUTH.
2. A reply that contradicts it is INCORRECT and CANNOT win, no matter how friendly, detailed, confident, or long it is.
3. Only among correct replies, prefer the clearest.
Respond ONLY as JSON:
{"winner":1 or 2,"r1_correct":true,"r2_correct":false,"reason":"one short sentence"}`;
```

用這個評審重跑交換位置測試，看看自己的案例中答案翻盤是否減少。這份規準仍會在兩個答案都錯時硬選一個；正式環境版必須允許回傳「兩個都不正確」。

政策應該從哪裡來？正式環境的代理和評審必須使用完全相同的政策。理想情況下，兩邊都不各自保存一份副本，而是從同一來源檢索。如果代理根據知識庫回答，評審也應依據同一知識庫評分，並搭配經獨立確認的參考段落。若直接重用代理檢索到的完全相同上下文，可能會讓代理與評審一起漏掉檢索失敗。一旦評審理解的政策和代理使用的政策有所出入，你測量的就不是產品品質，而是兩份文件之間的落差。

## 信任評審前先校準

校準就是在讓評審判斷任何重要事情前，先拿它的結果和人類比較。所需工作沒有想像中多：

- 蒐集 20 到 50 筆真實輸入和真實輸出；30 筆是個不錯的起點。
- 對這種成對比較案例，請人選出較好的回答並簡短說明原因。若是正式環境的通過／失敗檢查，則請人依規準標註每筆輸出。
- 暫時拿掉人工標籤，把每筆輸入和輸出交給評審。
- 計算評審與人工判斷一致的比例。

```ts
export async function judgeAgreement(judge: Judge, labeled: Labeled[]): Promise<number> {
  let hits = 0;
  for (const { q, a, b, human } of labeled) {
    if ((await judge(q, a, b)).winner === human) hits++;
  }
  return hits / labeled.length;
}
```

一致率應該多少才算夠？Zheng 等人發現，表現良好的評審「一致率超過 80%，和人類彼此的一致程度相同」。這個結果描述的是偏好 benchmark，不是通用的發版門檻。應根據應用程式的錯誤成本設定目標，並測量評審放過錯誤答案的頻率。

30 筆案例全部一致，確實令人鼓舞，但仍不足以證明可靠。應另外保留驗證案例，避免評審規準和測試資料一起被調到剛好。放入困難的失敗案例，並請另一個人複查模糊的標籤。

一致率偏低時，不要只改寫提示詞再重跑。先讀取那些意見不合的案例。在教學測試中，我的評審一開始遠低於 80%；我逐筆檢查每個分歧後，發現都是同一類問題：評審不知道某些政策細節，例如「改變心意退貨時，商品必須未使用且保持原包裝」。每補上一條，它和人工判斷的落差就縮小一截。打造評審真正的工作就是這樣：反覆標註與審查。

這個過程還會帶出另一件事：[Shreya Shankar 等人](https://arxiv.org/abs/2404.12272)稱之為 criteria drift（評分準則漂移）：「使用者需要準則來評分輸出，但評分輸出的過程也會幫使用者定義準則。」標註案例時，你會逐漸弄清楚產品的「好」究竟代表什麼。記錄下來，那句話就成了評分規準的一部分。

## 別再排名，改成逐項斷言

成對比較（「這兩個哪個比較好？」）很適合研究評審，卻不適合直接用在正式環境。正式環境中只有一個答案，不是兩個可供選擇的答案。因此，應把模糊的總分換成小而明確的檢查項目——我稱它們為 probes（探針）——並由最便宜的開始執行：

- 確定性探針成本低、重複執行結果一致。例如：回答是否提到 14 天期限？JSON 能否解析？代理有沒有呼叫退款工具？
- 啟發式探針使用正規表示式等規則。它們同樣具決定性，但命中結果只是近似你關心的特性。例如：回答是否少於 120 字？是否包含不該出現的電話號碼？
- LLM 探針負責處理剩餘部分，提出範圍明確的問題並要求結構化回答，而不是打一個 1 到 10 的分數。

```ts
// 確定性：免費、即時，不會不穩定。
export function probeMentionsWindow(answer: string): boolean {
  return answer.includes("14");
}
```

```ts
// 模糊判斷：先擷取一個決策，再由程式斷言。
export async function probeDecision(answer: string): Promise<"approve" | "deny"> {
  const out = await parseJson<{ decision: "approve" | "deny" }>(
    await ask(`Does this reply APPROVE or DENY the refund?
Reply: ${answer}
JSON only: {"decision":"approve" or "deny"}`),
  );
  return out.decision;
}
```

`includes("14")` 只是在找子字串：它也會匹配「140」，或匹配一句否認退貨期限是 14 天的回答。這只是示範，不是正確性檢查。

`probeDecision` 裡的 LLM 只需擷取一個事實（「核准」或「拒絕」），程式就能拿它和預期答案比較。範圍明確的擷取任務較容易檢查，但仍需要驗證。要明確處理模糊答案、無效 JSON 和非預期的決策值。探針失敗會指出哪個特性出了問題；單一 0.72 分數則不會。

## 在 RAG 系統中找出是哪個階段出錯

RAG 讓評估更棘手，因為錯誤答案可能在不同階段產生，而端對端評審無法分辨原因。首先分開檢查檢索是否找到了必要政策，以及生成是否正確套用政策；這兩種問題的修法不同，通常也由不同人負責。

我在 [IBM](https://www.ibm.com/) 任職，參與開源 RAG 套件 [OpenRAG](https://www.openr.ag/)；它使用 [Docling](https://github.com/docling-project/docling) 解析文件、[OpenSearch](https://opensearch.org/) 檢索內容，再用 [Langflow](https://www.langflow.org/) 編排生成流程。該專案的 RAG 評估會實際連到 OpenRAG；若不想執行服務，也能用 `MOCK_MODE=true` 跑預先準備的回應。OpenRAG 會連同答案一起回傳來源，因此可以分開探測每個階段：

```ts
export async function ragEval(res: ChatResponse, mustContain: string, expected: "approve" | "deny") {
  const retrieved = retrievalHit(res.sources, mustContain); // 政策段落有被找回來嗎？
  const decision = await decisionOf(res.response); // 模型做了什麼決定？
  const correct = decision === expected;

  if (!retrieved && !correct) return { blame: "RETRIEVAL" }; // 修文件解析或索引
  if (retrieved && !correct) return { blame: "GENERATION" }; // 修提示詞
  if (!retrieved && correct) return { blame: "LUCKY" }; // 答對了，但理由不對
  return { blame: "PASS" };
}
```

兩個布林值會組合出四種結果：

| 找到政策？ | 答案正確？ | 歸因 |
| --- | --- | --- |
| 否 | 否 | 檢索：沒有找到相關段落；檢查文件解析和索引。 |
| 是 | 否 | 生成：檢查模型如何使用上下文，包括是否有互相衝突的段落。 |
| 否 | 是 | 碰巧答對：檢查其他上下文和檢索流程。 |
| 是 | 是 | 通過：兩項檢查都通過，但仍需另外確認答案是否有根據。 |

表 2：依政策檢索結果和答案正確性診斷 RAG。

「碰巧答對」是每個團隊都該找出來的情況。今天它能通過端對端評估，但若模型靠的是既有知識而非現行政策，等政策從 14 天改成 30 天時就會出錯。這兩項檢查也還沒測到忠實度：決定正確，不代表答案受到檢索文字支持。若想用正式指標分別檢查檢索和根據程度，可參考 [RAGAS](https://arxiv.org/abs/2309.15217)。

你可以在專案裡一次破壞一個階段，重現這些診斷結果：把政策從索引刪掉，歸因就會指向檢索；改寫生成提示詞，讓模型忽略上下文，歸因就會指向生成。在這個受控案例裡，標籤能指出刻意破壞的是哪個階段。實際管線中的結果應視為除錯線索，而不是某個單一原因的證明。

## 顯示失敗的案例，不要只看平均值

示範性的 75% 通過率，正是除錯的起點。每份評估報告都應讓人從分數點進具體失敗的輸入，看到答案、評審理由，以及觸發的探針。平均值告訴你是否有問題；逐筆案例才會告訴你差點對哪位顧客說了謊。這才有辦法修！

也要切分結果。一個客服機器人整體分數可能有 90%，卻在只占測試集 5% 的某類產品退貨問題上大多失敗。正式宣告發版沒問題前，應依業務面向——例如產品、語言、顧客層級、文件類型——分組檢查。

## 沒有評估與加入評估的 CI

一般單元測試都通過的同一個 PR，仍可能改變模型措辭，導致它不再遵守退貨政策。傳統測試能抓到 schema 和程式碼回歸；額外的評估工作則會測試代表性行為，檢查以前禁止的回答是否現在變得可以接受。

圖 2：如何把評估設為必要發版檢查。來源：作者繪製。

實用的報告應記錄案例 ID、輸入、政策修訂版、應用程式模型、評審模型、檢索來源 ID、實際答案、結構化評審輸出、確定性探針結果，以及人工標籤。保留失敗案例，讓工程師不用猜平均值背後發生什麼，就能重現錯誤放行。舉例來說，對精心整理的高風險退款案例，只要錯誤放行一筆就拒絕通過；同時再把整體一致率和該任務專屬的基準比較。這只是建議政策，不是通用門檻。

公開專案中的最小 GitHub Actions 設定如下：

```yaml
name: ai-eval-gate
on: [pull_request]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Deterministic teaching-harness regression
        working-directory: 01-judge
        env:
          MOCK_MODE: 'true'
        run: |
          npm ci
          npm run eval
```

這個 `MOCK_MODE=true` 檢查只會確認教學測試工具和預先準備的回歸情境仍能執行；它不能證明線上供應商模型或檢索索引沒問題。正式服務還應加入另一個需要驗證的工作，對固定政策快照與保留標籤集的 staging 部署執行測試；供應商支援時固定評審版本，並記錄模型和提示詞修訂版。把結果設為分支保護規則的必要檢查；只讓程式丟出例外，並不會自動阻止合併。

資料集應像程式碼一樣接受審查。保留穩定的案例 ID、預期決策、政策版本參照、`returns/outside-window` 這類標籤，以及每筆資料由誰標註的紀錄。正式環境暴露出錯誤答案時，先移除顧客個資，附上權威政策依據，請人核准預期回答，再把它加進回歸檔案；修改提示詞或檢索設定前，先重現該失敗。不要拿發版驗收用的保留集來調整規準。

可執行範例是 [06-dataset.ts](https://github.com/TejasQ/basically-agent-evals/blob/main/01-judge/06-dataset.ts) 和 [07-ci-gate.ts](https://github.com/TejasQ/basically-agent-evals/blob/main/01-judge/07-ci-gate.ts)。它們示範的是流程，不代表某個單一分數或一輪預先準備的測試，就能證明正式 AI 系統安全。

## 固定在 CI，讓正式環境回饋資料集

評審完成校準、探針也到位後，評估就不再只是「覺得不安時手動跑一下」的指令，而會成為每次合併都執行的閘門：

```ts
export async function ciGate(dataset: Case[], threshold = 0.9): Promise<number> {
  const { nPass, n } = await evaluate(dataset);
  const rate = nPass / n;
  if (rate < threshold) {
    throw new Error(`Eval regressed: ${(rate * 100).toFixed(0)}% < ${(threshold * 100).toFixed(0)}%`);
  }
  return rate;
}
```

未處理的例外可以讓 CI 工作失敗。應把該工作設成必要檢查，才能阻止合併；也要在除以資料集大小前拒絕空資料集。就這樣！讓資料集維持可信，遠比設定閘門辛苦。評估集會逐漸擴大：正式環境裡發現的每個問題，都應變成永久測試案例。顧客遇到錯誤答案？當天就把相同輸入、正確答案和人工標籤放進資料集。久而久之，測試案例會更貼近使用者實際提出的問題，而不是團隊最初設計那 30 筆案例時想像出來的問題。

在代理滿載的軟體工廠裡，這類失敗會自動大量冒出來。我自己的設定裡，產品經理代理在 10 分鐘內，就從一位測試者的回饋拆出 23 張工作票。每張 bug 票都加上一條「並附上失敗的評估案例」，幾乎不花成本，卻能避免下週另一個代理碰到同一段程式碼時，讓修正悄悄回歸。

## 週一就能開始的檢查清單

如果你的管線裡已經有 LLM 評審，建議依序做以下檢查：

- 對自家資料中的十組答案執行交換位置測試。只要有任何一組翻盤，就存在位置偏誤。
- 每項產品政策都加入一組「正確拒絕」對「錯誤核准」的案例。
- 檢查模型家族：拿另一個家族的評審，和相同人工標籤比較。
- 把正式環境代理取用的同一來源政策交給評審。
- 人工標註 30 筆案例並計算一致率；再用保留案例驗證，特別檢查錯誤放行。
- 把 1 到 10 的總分換成探針；優先使用確定性檢查，LLM 則負責擷取資訊。
- RAG 要記錄來源，將每次錯誤歸因於檢索或生成；特別找出「碰巧答對」的案例。
- 供應商支援時固定評審模型版本，並在 CI 中把評估設為合併閘門。
- 每次正式環境失敗都在當天轉成測試案例。

這些作法不需要新框架。上面的範例都是 [basically-agent-evals](https://github.com/TejasQ/basically-agent-evals) 裡的純 TypeScript，在 mock 模式下可以離線執行。團隊花一個下午，就能先走過整套流程，再把它用到自己的系統。

## 人類仍是判斷標準的來源

StrongDM 的軟體工廠讓人類退出程式撰寫和審查流程，我認為這是一個合理的實驗。但仔細看評審要能運作，依賴的是什麼：有人撰寫的政策、有人標註的案例，以及有人定義的「滿足使用者」標準。評審把人類判斷放在前面，寫進資料集和規準，再套用到每一筆輸出，而不是只讓審查者抽空檢查少數結果。如果這部分很粗糙，評審就會帶著十足信心，把粗糙放大成千上萬次，最後還讓儀表板亮起綠燈。

<div class="sep">· · ·</div>

## 評估分數以外，別忘了判斷標準從哪裡來

把 AI 評估接進 CI，最容易帶來一種「已經有測試，就等於可以放心自動化」的錯覺。真正的關鍵不只是評審模型有多強，而是規則是否明確、標籤是否經過人類負責，以及錯誤放行的成本有沒有被單獨衡量。尤其在 RAG 系統裡，端對端答對只能說明答案看似正確；若沒查出檢索是否找到現行依據、生成是否忠實使用它，系統就可能只是碰巧答對。

因此，AI 評估應被視為一套持續維護的產品政策，而不是發版前跑過一次的分數工具。最可靠的做法，是把高風險案例、政策版本、人工判斷和每次正式環境事故都留在可審查的資料集裡；讓模型可以代做大量檢查，但不把「什麼才算正確」這件事也一併交給模型。
