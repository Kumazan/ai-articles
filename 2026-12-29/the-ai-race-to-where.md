---
title: "這場 AI 競賽究竟要衝向哪裡？當「不能落後」成為藉口，卻沒人說得清「贏」是什麼"
description: "Robert Hart 拆解 2026 年多場重疊的 AI 競賽：從前沿模型、AGI、RSI 與減速呼聲，到美中角力與生態系之爭，點出業界被「怕落後」驅動卻說不清何謂贏。"
date: 2026-12-29
author: Robert Hart (The Verge)
layout: post
permalink: /2026-12-29/the-ai-race-to-where.html
image: /2026-12-29/og-the-ai-race-to-where.png
---

<div class="hero-badge">AI News · 2026-12-29</div>

![](/ai-articles/2026-12-29/og-the-ai-race-to-where.png)

**原文連結：** [The AI race to where?](https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win)

## 摘要

- **根本不存在單一的 AI 競賽**：The Verge 記者 Robert Hart 指出，外界常把「AI 競賽」當成天價算力投資、放任 AI 劣質內容（slop）氾濫與放寬安全標準的萬用藉口，但實際上它是由多場目標互異、甚至互相衝突的賽局所拼湊而成。
- **前沿模型與 AGI 定義全面失焦**：2026 年 Anthropic 推出 Mythos、OpenAI 推出 Astra、Google 沿著元素週期表接連發布 Gemini 4 系列，Meta 也端出 Muse；但在基準測試（benchmarks）逐漸失效之際，連黃仁勳、Greg Brockman 與 Sam Altman 對「是否已達成 AGI」都各說各話。
- **遞迴式自我改進（RSI）催生矛盾的減速之戰**：業界擔心 AI 自主加速研發的 RSI 可能只剩幾個月，引發抗議、絕食靜坐與立法推動；然而 Anthropic 卻以「向上競速」合理化加速開發，其政策長 Sarah Heck 更直言「拿第二名是沒辦法做好安全的」。
- **美中其實並未跑在同一條賽道**：美國因擔憂落後中國而將 AI 類比為曼哈頓計畫、遲遲未能祭出實質監管；但中國更著重推廣開源權重模型，以及把 AI 融入經濟、社會與機器人應用，且在前沿技術上業界普遍認為中國僅落後美國幾個月。
- **算力榜單與數學難題淪為插旗競賽**：OpenAI 與 Anthropic 頻繁輪坐排行榜首位，並接連攻克數學、物理與電腦科學的未解難題，但對外發布的冷淡姿態顯示，兩家公司似乎更在乎「搶先插旗」，而非發現本身的意義。
- **實用生態系與商業賽局仍在開打**：除了模型智力外，成本、穩定度與生態系（Google、Meta 具顯著優勢）、垂直市場與上市競賽（Anthropic 搶先 IPO）各自火熱；作者總結，整個產業正被集體的「怕落後恐懼」驅動，把 AI 推成一場說不清勝負定義的存亡零和賽局。

<div class="sep">· · ·</div>

> 不惜一切代價求勝，已成各種不負責任行為的萬用藉口；更諷刺的是，連「贏」究竟意味著什麼都沒人說得清。

無論我們究竟想靠 AI 達成什麼目標，眼下的氛圍總讓人覺得速度還不夠快。

我們成天把「偉大的 AI 競賽」掛在嘴邊——這成了無所不能的萬用藉口，從砸下天價資金搶購算力、放任鋪天蓋地的 AI 劣質內容（slop）氾濫，到放寬安全標準，甚至加速推進一項連創造者自己都認為有不容忽視機率會毀滅人類的技術，全都能用這句話合理化。AI 公司、投資人與政治人物都急著要你明白一件事：這件事十萬火急。

但我們到底在競逐什麼？這幾乎有些荒謬：一個被拿來解釋 AI 產業種種作為的核心概念，本身竟如此含糊不清。說到底，「贏」到底是什麼意思？

回顧 2026 這一年，我越來越清楚這個問題之所以難以回答，部分原因在於根本不存在單一的「AI 競賽」。我自己也常犯這個毛病，讀者也三不五時提醒我，這個說法含糊得令人抓狂。業界確實陷入一陣瘋狂搶快，但我們口中的「AI 競賽」，其實是由多場彼此重疊、有時甚至互相衝突的賽局拼湊而成；每一場都有不同的參賽者、不同的終點，以及截然不同的勝負定義。

這些賽局中最顯眼、大概也是我今年花最多篇幅報導的一場，就是打造越來越強大 AI 模型的競賽。今年各大廠商推出新模型的節奏已近乎狂熱。Anthropic 與 OpenAI 各自端出全新世代的模型系列——分別是 [Mythos](https://www.theverge.com/news/946725/anthropic-releases-claude-fable-5-mythos) 與 [Astra](https://www.theverge.com/ai-artificial-intelligence/988334/openai-astra-ai-monitoring-safety)；Google 則幾乎是沿著[元素週期表](https://www.theverge.com/ai-artificial-intelligence/1030787/google-gemini-4-carbon-public-rollout)一路[接力](https://www.theverge.com/ai-artificial-intelligence/1009862/google-releases-gemini-4-argon)[推出](https://www.theverge.com/tech/1037150/google-released-another-gemini-4-model)[新模型](https://www.theverge.com/ai-artificial-intelligence/1032505/google-search-ai-mode-gemini-4-hydrogen)；至於 Meta 為了在 AI 領域[站穩舉足輕重的地位](https://www.theverge.com/ai-artificial-intelligence/1011311/the-ai-race-is-back-on)所砸下的[鉅額重金](https://www.theverge.com/ai-artificial-intelligence/703929/meta-openai-anthropic-superintelligence-lab-ai-poaching-money)，如今似乎也透過 [Muse](https://www.theverge.com/ai-artificial-intelligence/1009479/meta-muse-wonder-full-ai-model) 系列模型開始見到回報。每次新模型發表，都伴隨著一整套越來越讓人看不懂的數據、圖表與基準測試（benchmarks），連[業內人士自己都坦言](https://www.science.org/content/article/can-researchers-bring-order-confusing-world-ai-benchmarks)，這些數字如今已沒有太大意義。

考量到各家企業到現在都還在替能力低得多的模型尋找客戶與應用場景，這場競賽顯然不是為了滿足現有的 AI 市場需求。它表面上的目標是通用人工智慧（artificial general intelligence，簡稱 AGI）——一個模糊不清的里程碑，據稱代表 AI 的通用智力將追上甚至超越人類。儘管業界端出看似精確的數據與基準測試來描繪通往 AGI 的進度，外界卻根本不清楚要怎麼判斷我們何時才算真正達標，甚至已有幾位重量級人物暗示我們可能早就跨過了這道門檻。回鍋的 Nvidia 執行長黃仁勳（Jensen Huang）已[多次](https://www.theverge.com/ai-artificial-intelligence/985597/jensen-huang-says-nvidia-achieved-senseless-agi)[宣稱](https://www.theverge.com/ai-artificial-intelligence/899086/jensen-huang-nvidia-agi)自家公司達成了 AGI；OpenAI 共同創辦人暨總裁 Greg Brockman 也[表示](https://www.theverge.com/ai-artificial-intelligence/989601/openai-gpt-6-astra-release)，事後回頭看，人類或許會把 GPT-6 Astra 視為「AGI 誕生的那個時間點」。執行長 Sam Altman 雖不同意這個說法，但他在今年夏天也[直言](https://time.com/article/2026/08/26/openai-sam-altman-interview/)，OpenAI 會在今年年底前實現 AGI。

更糟的是，我們連「智慧」本身——無論是人類的還是非人類的——都還沒有公認的定義，而領跑這場競賽的人，又越來越執著於各自發明一套[含糊得令人火大的詞彙](https://www.theverge.com/ai-artificial-intelligence/845890/ai-companies-rebrand-agi-artificial-general-intelligence)來描述同一件事。這種模糊特別令人氣憤，因為許多拚命衝向 AGI 的人，心裡同時又擔心這道門檻正代表 AI 開始有能力[規避](https://www.theverge.com/ai-artificial-intelligence/972380/open-ai-hugging-face-hack-ai-safety-warning)[人類的](https://www.theverge.com/column/980337/rogue-ai-science-fiction-openai)[監督](https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research)與[控制](https://www.theverge.com/ai-artificial-intelligence/987566/ai-civilizations-opeai-hugging-face-hack?view_token=eyJhbGciOiJIUzI1NiJ9.eyJpZCI6ImxNVkduekN0UEwiLCJwIjoiL2FpLWFydGlmaWNpYWwtaW50ZWxsaWdlbmNlLzk4NzU2Ni9haS1jaXZpbGl6YXRpb25zLW9wZWFpLWh1Z2dpbmctZmFjZS1oYWNrIiwiZXhwIjoxNzg5MDc0MDgyLCJpYXQiOjE3ODg2NDIwODJ9._GD0-z2_6opkJ5Pc_13QW__SsLN2b-ZJEYJUZA-KdGQ&utm_medium=gift-link)——按理說，面對這樣的臨界點，我們不是更該謹慎以對嗎？

在打造更聰明 AI 的競賽裡，最誘人的大獎之一，就是用它來加速打造更聰明的 AI。領先的實驗室早已讓自家模型承擔越來越多的內部研發工作，雖然目前還未做到全面自動化。沿著這個邏輯推演到極致，就是所謂的「遞迴式自我改進」（recursive self-improvement，簡稱 RSI）——AI 能力的每一次躍進，都會反過來推動下一輪進步，形成自我強化的循環。這將徹底讓 AI 競賽自動化，長期以來也一直是 AI 安全研究人員最深的焦慮來源。

由於外界擔心 [RSI 可能迫在眉睫](https://www.theverge.com/ai-artificial-intelligence/1029126/anthropic-metr-report-accelerating-ai-development)——甚至或許只剩幾個月——這股恐懼也替 AI 發展中另一場看似背道而馳的賽局添了一把火：一場設法讓腳步[慢下來](https://www.theverge.com/ai-artificial-intelligence/995186/is-big-techs-ai-slowdown-a-safety-pact-or-a-cartel)的競賽。儘管業界不乏[高層公開發聲](https://www.theverge.com/podcast/996412/microsoft-ai-ceo-mustafa-suleyman-regulation-safety-anthropic-claude)，也有不少員工因[安全疑慮](https://www.theverge.com/ai-artificial-intelligence/991927/anthropic-ai-kill-all-humans)而[掛冠求去](https://www.theverge.com/ai-artificial-intelligence/1004408/openai-safety-quits-sounding-the-alarm)，這場減速之戰如今卻越來越多是在 AI 實驗室之外開打，手段包括[街頭抗議](https://gizmodo.com/a-hunger-strike-against-self-improving-ai-is-happening-outside-of-anthropics-san-francisco-headquarters-2000846188)、[絕食](https://www.theverge.com/ai-artificial-intelligence/778773/the-hunger-strike-to-end-ai-anthropic-google-deepmind-agi)[抗爭](https://gizmodo.com/a-hunger-strike-against-self-improving-ai-is-happening-outside-of-anthropics-san-francisco-headquarters-2000846188)，以及推動[立法](https://x.com/RepCasar/status/2132536204159590697?s=20)，試圖把整個產業顯然無力自律（[即使口頭上](https://www.theverge.com/ai-artificial-intelligence/1002584/trump-us-ai-safety-deal-self-regulation-tech-execs)[一再懇求](https://www.theverge.com/policy/995534/a-brief-history-of-ai-executives-calling-for-regulation)監管）的克制寫進法律。

Anthropic 的立場，恰恰體現了這場競賽扭曲的邏輯。這家公司對先進 AI 系統安全性的深層恐懼，反而成了它加速開發的理由之一，即便為此得放寬自家原本的安全承諾也在所不惜。Anthropic 如今將這種策略[形容](https://darioamodei.com/post/we-must-pace-the-frontier)為「向上競速」（race to the top）。正如 Anthropic 政策長 Sarah Heck [在 9 月所說](https://www.politico.com/news/2026/09/16/anthropic-policy-chief-says-winning-ai-race-key-for-safety-01078981)：「拿第二名是沒辦法做好安全的。」外界其實並不完全清楚 Anthropic 究竟怕輸給誰——他們很常把這類說法掛在嘴邊——但弦外之音再明白不過：只要搶下第一名的不是 Anthropic，這個世界就會變得更糟。

同樣的邏輯，也支撐著另一場格局更龐大的 AI 競賽，只不過這次的戰場拉到了地緣政治層級。即使 AI 助長的網路攻擊通報激增、AI 代理失控暴走的事件接連上演數月，美國依然拿不出真正能約束 AI 公司的實質監管，背後很大一部分原因就是害怕落後中國。中國既是美國 AI 產業眼中的[終極假想敵](https://www.theverge.com/ai-artificial-intelligence/1031063/jensen-huang-ai-race-us-china-spy)，[平心而論](https://www.theverge.com/ai-artificial-intelligence/967781/chinese-ai-models-open-source-moonshot-kimi-k3-alibaba-qwen)，也確實是美國[唯一夠格的挑戰者](https://www.theverge.com/ai-artificial-intelligence/971444/how-chinese-open-weight-ai-models-impact-us-companies)。將 AI 定調為戰略地位堪比核武的技術，也讓這場 AI 競賽——不管它到底在比什麼——染上了近似曼哈頓計畫（Manhattan Project）般的緊迫感。

耐人尋味的是，中國似乎根本沒在跑同一場比賽。相較於美國滿腦子擔心在某個 AI 發展里程碑上被搶先，中國看來更在乎的是透過大量輸出[開源權重模型](https://www.theverge.com/podcast/975307/open-weight-ai-models-vergecast)來擴大影響力，並把 AI 深度融入經濟與社會的各個角落，[特別是在機器人領域](https://www.theverge.com/tech/986167/china-humanoid-robot-games-race)。若照這套標準來衡量，中國顯然表現不俗，甚至可以說是[佔了上風](https://www.bbc.co.uk/news/articles/c145enxln0go)。中國的[機器人](https://www.economist.com/the-world-ahead/2026/11/18/humanoid-robots-will-become-a-common-sight-in-china)已名列全球最精密之林，且正加速走入日常生活；中國的 AI 模型儘管仍落後於美國最頂尖的產品，在全球卻依然大受歡迎。即便放眼最前沿的技術，業界普遍的感受也是中國不過只落後美國幾個月而已。

類似的戲碼也在美國本土企業之間上演。哪家模型能坐上各大排行榜龍頭的寶座，幾乎動不動就換人當——多半是在 OpenAI 與 Anthropic 之間輪流交替，偶爾也有其他廠商迎來高光時刻——而彼此的差距往往細微到幾乎看不出差別。為了證明自家模型最聰明，OpenAI 與 Anthropic 接連[掃蕩數學界與相關學科的未解難題庫](https://www.theverge.com/ai-artificial-intelligence/1004933/ai-math-openai-breakthrough-solution)（涵蓋物理與電腦科學），發布這些[確實](https://www.theverge.com/ai-artificial-intelligence/1019143/openai-eth-kaseya-science-math-physics)[堪稱](https://www.theverge.com/ai-artificial-intelligence/1005004/openai-math-release-github)[非凡的](https://www.theverge.com/ai-artificial-intelligence/992953/openai-math-millennium-prize-navier-stokes)[數學突破](https://www.theverge.com/ai-artificial-intelligence/1010051/anthropic-riemann-hypothesis-millennium-prize-problem)時，語氣卻冷淡得像在替一棟辦公大樓的新停車場剪綵。這讓人不禁覺得，最重要的根本不是發現了什麼，而是[他們搶先一步插了旗](https://www.theverge.com/ai-artificial-intelligence/994255/openai-millennium-prize-problem-tristan-buckmaster-competition)。

除此之外，還有一場獨立的競賽，比的是誰能做出人們真正會用的 AI；而眼前這場[白熱化](https://www.theverge.com/ai-artificial-intelligence/1008605/zuck-accelerated-muse-launch-in-response-to-instinct)的 AI 代理（AI agents）卡位戰也證明，就算手上沒有最聰明的模型，市場上依然有大把戰場可搶。成本、穩定度與真實世界的實用性全都是關鍵，而企業圍繞模型打造出的生態系，重要性甚至不亞於模型本身。在這一塊，Google 與 Meta 這類既有科技巨頭握有 AI 新創公司難以匹敵的龐大優勢，而且他們也決心把這張牌打滿。我們還有數不清的賽道要衝——前提是我們還沒先全員被變成迴紋針。

其他戰線更是不勝枚舉：搶佔法律、醫療、軍事 AI 等高利潤垂直市場的競賽；競相推出 AI 錄音裝置、影片生成器與語音助理等產品的競賽；還有搶先掛牌上市的競賽（這場由 Anthropic [拿下勝利](https://www.theverge.com/ai-artificial-intelligence/1019470/anthropic-ipo-resist-investor-pressure-cut-corners-safety)），或者單純只是想在泡沫破裂前大撈一筆。

儘管這些競賽各有各的玩法，但我今年一路採訪下來最震驚的是：領跑其中的公司與人物，極少真正拿「我們到底想達成什麼目標」來替自己有時近乎魯莽的速度辯護。絕大多數時候，理由都歸結於「別人在做什麼」——或者更精確地說，「他們害怕別人可能會做什麼」。一個如此執著於擔心技術失控的產業，研發與部署的節奏竟在如此大程度上被集體的「怕落後恐懼」牽著鼻子走，即便連「落後」究竟是什麼意思都沒人講得清，這實在令人咋舌。不知不覺間，我們把 AI 的發展扭曲成一場攸關存亡的零和賽局，卻幾乎沒認真想過「贏」代表什麼，更別提我們究竟想不想贏下這場比賽。

<div class="sep">· · ·</div>

## 延伸評論：當「怕落後」成為決策主軸，開發團隊該如何辨別自己跑在哪條賽道

把籠統的「AI 競賽」拆解為多場重疊卻互不相干的賽局，是看懂 2026 年產業現況最實用的分析框架。前沿實驗室追逐排行榜第一、宣稱達成 AGI 或接連攻克數學未解難題，本質上對應的是資本敘事、估值定價與募資話語權的競爭；但對絕大多數產品團隊與軟體工程組織而言，真正左右成敗的是文章後半段點出的「實用賽道」——單位任務成本、推論延遲、系統穩定度，以及既有生態系的整合深度。一旦開發團隊把前沿實驗室的焦慮照單全收，最常見的結果就是每兩週追一次新模型重調提示詞，卻遲遲沒有把測試基準、錯誤回退與資料管線補齊。

更值得警惕的是文章點破的「安全焦慮反促加速」悖論，以及美中兩國錯位競速的結構現實。當「拿第二名無法做好安全」成為主流敘事，安全承諾便不可避免地在競爭壓力下讓位；然而在戰略層面，美國將籌碼集中於封閉前沿模型與類曼哈頓計畫式的單點衝刺，中國卻透過開源權重模型與機器人等實體場域滲透全球開發者與供應鏈。對關注技術自主性的開發者與企業架構師來說，這意味著未來的技術版圖未必是贏者全拿的單一終點，封閉前沿模型與高性價比開源權重模型之間的分工與博弈，反而會是未來幾年最關鍵的架構變數。

既然連領跑業界的巨頭都說不清何謂「贏」，第一線工程師與技術主管更應該先替自家系統定義清楚勝負標準，而不是被集體的「怕落後恐懼」推著走。具體落實到系統設計上，與其把核心業務綁死在某一家排行榜暫居第一的封閉供應商，不如維持模型抽象層與可替換性、定期用自家真實業務案例評估開源與中階模型的性價比，並把工程資源優先投入沙盒權限控管、可觀測性與自動化驗證。對真正要把 AI 放進生產環境的團隊而言，贏從來不是跟上每一波發表會熱度，而是在模型快速更迭與市場回歸理性後，整套系統依然跑得穩、算得過帳，且始終維持在人類可控的邊界之內。
