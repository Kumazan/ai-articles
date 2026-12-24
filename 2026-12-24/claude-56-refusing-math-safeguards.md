---
title: "Claude 5.6 開始拒答大量數學問題：Anthropic 過嚴安全護欄挨批「研究審查」"
description: "Anthropic 推出 Claude 5.6 卻為防破解加密設下寬泛護欄，Opus 5.6 拒答半數 MathArena 數學基準題，多位學者痛批形同研究審查，並質疑 AI 實驗室的雙重標準。"
date: 2026-12-24
author: Robert Hart（The Verge）
layout: post
permalink: /2026-12-24/claude-56-refusing-math-safeguards.html
image: /2026-12-24/og-claude-56-refusing-math-safeguards.png
---

<div class="hero-badge">The Verge · 2026-12-24</div>

![](/ai-articles/2026-12-24/og-claude-56-refusing-math-safeguards.png)

**原文連結：** [Claude is refusing to do a ton of math now](https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now)

## 摘要

- Anthropic 週一推出旗艦模型 Claude Opus 5.6 與 Claude Sonnet 5.6，同時禁止 Claude 協助預訓練新 AI 模型，並在生物學與數學領域套用「保守」安全護欄，以防範模型被用來破解現代加密演算法。
- 模型上線數小時內便引發數學界反彈：多倫多大學教授 Daniel Litt 詢問算術幾何問題立即被降級至 Opus 5.5；MIT 教授 Ryan Williams 測試超過 20 個舊對話後，發現與研究沾邊的問題全被 Opus 5.6 擋下；波蘭數學家 Bartosz Naskręcki 的溫和數論提問同樣立刻遭封鎖。
- 蘇黎世聯邦理工學院博士生 Jasper Dekoninck 以涵蓋各數學領域的 MathArena 基準實測，發現 Opus 5.6 直接拒答一半的題目，痛批這套過於寬泛且不準確的分類器「讓 Opus 5.6 對多數數學家毫無用處」。
- 諷刺的是，Anthropic 週二又在缺乏脈絡說明的情況下，往 GitHub 的 `crypto-notes` 儲存庫一口氣釋出數百份未經查證的密碼學筆記，隨即傳出有人連用 Claude 分析 Anthropic 自己剛公開的密碼學資料都被擋下。
- Anthropic 坦言這套護欄刻意「寧可先設得太嚴、後續再逐步降低誤判率」，覆蓋密碼學、數論、複雜度理論、量子演算法及代數幾何、組合數學等鄰近領域，並強調使用者仍可改用未變更護欄的 Opus 5.5 與 Sonnet 5.5。
- 多位學者質疑時間點與雙重標準：Anthropic 員工 Levent Alpöge 才剛發布數論重大猜想證明，公司隨即全面收緊外部使用者的數論權限；此外，OpenAI 的 GPT-6.3 Astra 並未採取同等大範圍封鎖，引發外界痛批 Anthropic 的做法形同「研究審查」。

<div class="sep">· · ·</div>

週一，Anthropic [推出](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions)了 Claude Opus 5.6 與 Claude Sonnet 5.6，這兩款是該公司至今向公眾開放過最聰明、能力最強的 AI 模型。但它們的能力顯然強到讓公司不得不出手限速。Anthropic 已[禁止 Claude 協助](https://www.theverge.com/ai-artificial-intelligence/1060071/anthropics-latest-safeguards-block-claude-from-helping-pre-train-new-ai-models)預訓練新的 AI 模型，並在生物學與數學等具潛在風險的領域，導入該公司所謂的「保守」安全護欄。其中數學正是現代密碼學的基石，也格外令 Anthropic 擔憂——該公司擔心旗下模型可能被用來破解守護網際網路安全的加密技術。

近來 AI 產業內部[越來越擔心](https://www.theverge.com/ai-artificial-intelligence/1049852/encryption-ai-cracked-rumors)，AI 模型可能已危險地逼近靠新數學發現[破解現代加密](https://www.theverge.com/ai-artificial-intelligence/1052977/the-transition-to-post-quantum-cryptography-is-urgent-but-confusing)的臨界點；因此 Anthropic 會如此緊張並不令人意外，更何況近期這波恐慌有很大一部分，正是源自該公司[自身溝通不良的研究發布](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)。包含 RSA 與橢圓曲線密碼學等廣泛應用的系統在內，現代密碼學多半建立在「某些數學問題極難求解」的前提之上；外界擔心 AI 很快就會找到困擾人類數學家數十年的捷徑。像 Anthropic 這樣的 AI 公司憂心，這些捷徑將動搖從金融交易到私人訊息等各式系統的資安防線。

但接受《The Verge》採訪的數學家指出，雖然設立安全護欄確實有其必要，Anthropic 這種大刀闊斧的做法卻遠遠超出合理界線，幾乎讓這款全新旗艦模型在他們的研究工作上毫無用武之地。

許多在研究中使用 AI 工具的數學家，很快就親身碰上新版 Claude 的限制。模型上線短短幾小時內，研究人員便陸續在 X 上[分享](https://x.com/j_dekoninck/status/2135121586793677127?s=20)各種[案例](https://x.com/mathandcobb/status/2135153667691221326?s=20)，展示兩款模型中能力較強的 Opus 5.6 以新的「密碼分析安全護欄（cryptanalysis safeguards）」為由，拒絕協助處理數學問題。

多倫多大學數學教授 Daniel Litt [表示](https://x.com/littmath/status/2135122318204526837?s=20)，他在向 Opus 5.6 詢問一個算術幾何問題後，「立刻被降級」到能力較弱的模型（Opus 5.5），並形容這種狀況「荒謬透頂」。麻省理工學院（MIT）電機工程與電腦科學教授 Ryan Williams 則[表示](https://x.com/rrwilliams/status/2135235965627072516?s=20)，他測試了「遠超過 20 個不同的舊對話」，結果「任何跟我的研究稍微沾點邊的內容，全都被 Opus 5.6 擋了下來」。他直言，這根本不是他花錢訂閱的產品。

其他接受《The Verge》訪談的數學家也分享了同樣令人挫折的經歷。波蘭波茲南亞當密茨凱維奇大學（Adam Mickiewicz University）的數學家 Bartosz Naskręcki 在電子郵件中表示：「我一開始測試新的 Opus 5.6 (Max) 模型，它就立刻封鎖了我提出的一個相當溫和的數論問題。」

緊接著在週二，Anthropic 在沒有提供實質脈絡的情況下，[悄悄倒出了數百份](https://www.theverge.com/ai-artificial-intelligence/1061937/anthropic-silently-dumped-hundreds-of-unpolished-cryptography-ideas-on-researchers)未經查證、重要性不明的密碼學研究筆記與成果，放進名為 [`crypto-notes`](https://github.com/anthropics/crypto-notes/tree/main) 的 GitHub 儲存庫——如今這套做法已[屢見不鮮](https://www.theverge.com/ai-artificial-intelligence/1061344/mathematicians-challenge-openai-to-show-receipts-millennium-prize)，各家 AI 實驗室正持續用大量[研究成果](https://www.theverge.com/ai-artificial-intelligence/1010051/anthropic-riemann-hypothesis-millennium-prize-problem)不斷[轟炸](https://www.theverge.com/ai-artificial-intelligence/1008726/openai-mathematics-solutions-chaos)整個[數學界](https://www.theverge.com/ai-artificial-intelligence/1004933/ai-math-openai-breakthrough-solution)。隨後馬上就有不少[回報](https://x.com/Hesamation/status/2135498783484154053?s=20)指出，人們甚至[難以](https://x.com/liamjdavis146/status/2135484621785837933?s=20)使用該模型來處理 Anthropic 自己剛發布的密碼學資料。

這套安全護欄似乎一口氣囊括了極為龐大的數學領域，其中絕大多數表面上都與 Anthropic 擔心的密碼學風險毫無關聯。瑞士蘇黎世聯邦理工學院（ETH Zurich）的電腦科學博士生 Jasper Dekoninck 告訴《The Verge》，他在執行一項用來評估 AI 模型數學能力的標準基準測試時遭遇重重阻礙。該基準測試名為 [MathArena](https://matharena.ai/)，採用近期數學競賽、奧林匹亞試題與研究問題來評測模型。Dekoninck 指出，MathArena「幾乎涵蓋所有數學主題，而且絕大部分都與密碼學無關」。

在一項初步測試中，Dekoninck 表示 Opus 5.6 直接拒答了一半的題目。他認為其中許多拒答毫無道理，並推測 Anthropic 可能使用了一個過於寬泛且「不準確」的分類器來辨識潛在危險請求。他說，這點「未來也許會修正，但很難說」。如果這項基準測試足以代表研究人員日常向 Claude 提出的問題類型，Dekoninck 直言：「這讓 Opus 5.6 對多數數學家而言幾乎毫無用處。」

Anthropic 十分清楚這套護欄寬泛到足以妨礙正當研究，並表示這是刻意為之。該公司在[部落格文章](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)中表示：「目前這些安全護欄偏向保守，我們知道它們可能會妨礙部分使用者從事有價值的工作。與其冒著模型遭濫用而造成傷害的風險，我們寧可一開始設得過嚴，日後隨著誤判率降低再逐步縮小護欄範圍。」該公司聲稱內部也套用了類似限制，但也註明有一小批研究人員仍可繼續進行「防禦性」研究。

Anthropic 說明，之所以鎖定特定數學分支，是因為它們與保障網路資料安全的加密機制息息相關。該公司表示，這套護欄「會在多數涉及密碼學、數論、複雜度理論與量子演算法的研究中觸發，也會涵蓋代數幾何與組合數學等鄰近領域的部分研究」。這些領域中有不少確實構成現代密碼學的基礎，或以某種方式影響我們對加密安全性的理解，因此一旦出現突破，便可能被用來削弱安全防護；但與此同時，它們也涵蓋了大片與破解加密幾乎沒有任何已知關聯的數學研究。即便某些成果在理論上動搖了加密標準，也未必真的會造成實質威脅；例如 Anthropic 近期在[格結構（lattices）](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)方面的研究，雖然因[理論上威脅到後量子密碼學](https://www.theverge.com/ai-artificial-intelligence/1052977/the-transition-to-post-quantum-cryptography-is-urgent-but-confusing)而引發關注，但實際上並無任何實用價值。

Anthropic 主張，新護欄並未對使用者造成損失，因為 Opus 5.5 與 Sonnet 5.5 依然維持開放，且沿用原本的安全護欄分類器不變。該公司解釋：「但既然只要一次成功的越獄（jailbreak）就可能危及全網際網路的隱私安全，針對更強大的新模型，初期在安全護欄上從嚴把關至關重要。」Anthropic 表示，預計會快速降低誤判率並最終縮小限制範圍，但並未提供具體細節或時間表。

針對本篇報導，Anthropic 拒絕進一步置評，僅請《The Verge》參考其發布部落格文章。

對部分數學家而言，就算 Anthropic 最終放寬限制，這波封鎖的時間點依然讓人難以接受。與 [OpenAI](https://www.theverge.com/ai-artificial-intelligence/1008726/openai-mathematics-solutions-chaos) 等其他 AI 實驗室一樣，Anthropic 一直在數學領域四處尋找難題來展示旗下模型的實力。該公司已經累積了一連串令人矚目的數學成就，包括一項號稱解開[黎曼猜想（Riemann hypothesis）的證明](https://www.theverge.com/ai-artificial-intelligence/1010051/anthropic-riemann-hypothesis-millennium-prize-problem)——耐人尋味的是，Anthropic 把宣布與對外宣傳這項主張的工作，全交給了背後的員工 Levent Alpöge。而這些成就中，有許多正好落在如今被 Anthropic 護欄明確鎖定的數學分支裡。

康乃狄克大學（University of Connecticut）數學教授 Álvaro Lozano-Robledo 在 X 上[發文](https://x.com/mathandcobb/status/2135365424451658062?s=20)表示，Alpöge 剛好在「Claude 的數論能力被審查到蕩然無存」之前，就能發布「數論領域各大主要猜想」的證明，這「時間點真有意思」。他也質疑，Alpöge 與其他 Anthropic 員工若想繼續研究如今對旗艦模型一般使用者全面禁絕的數論領域，是不是還得先取得美國國家安全局（NSA）的安全許可。

在給《The Verge》的訊息中，Lozano-Robledo 將 Anthropic 這種大範圍限制形容為「研究審查」。他指出，Claude 拒答的一道數論題目屬於「純研究課題，至今沒有任何已知的密碼學應用」。他主張，既然他自己就能輕易區分無害的研究問題與具潛在危險的密碼學應用，「那 Claude 也一定知道該怎麼分辨」。

Naskręcki 也表達了類似的不滿。他告訴《The Verge》，在他看來，OpenAI 的 GPT-6.3 Astra 在數學研究上表現更勝一籌，卻沒有施加如此大範圍的安全護欄，因此 Anthropic 限制範圍之廣讓他格外錯愕。他不禁納悶：「所以也許 OpenAI 有一套更好的方式來監控模型。」

然而，在 AI 安全議題上關於公平性與雙重標準的質疑早已不是新鮮事。Anthropic 長期以來一方面呼籲外界對 AI 發展速度保持審慎，一方面卻大舉推進自家研發；而且該公司許多科學成就——包括[近期在生物學領域的發布](https://www.theverge.com/ai-artificial-intelligence/1059029/anthropic-claude-conjectures-biology-hypotheses)——靠的都是從未向廣大科學界開放的內部模型。

<div class="sep">· · ·</div>

## 當安全護欄變成能力黑名單：過度拒答背後的治理困境與雙重標準

這起爭議揭露的不只是某個分類器調校過頭的技術失誤，而是前沿 AI 實驗室在面對「雙重用途知識（dual-use knowledge）」時最根本的產品困境。當模型在數論、複雜度理論與程式分析上的能力已經逼近專業界線，要精準區分「單純的學術推導」與「可武器化的密碼攻擊」本身就是極難解的判別問題。Anthropic 選擇在發布日先用大網式的關鍵字與主題分類器一刀切，把 50% 的 MathArena 題目直接擋在門外，甚至將付費使用者強制降級到上一代模型，這反映出目前的安全機制仍停留在粗粒度的領域封鎖，而非真正理解請求意圖。

更棘手的是信任赤字與權力不對稱。對學界與專業研究者來說，難以接受的並非「高風險領域需要防護」，而是實驗室一面在內部握有無限制的前沿模型、搶先收割黎曼猜想或數百份密碼學筆記的學術話語權，另一面卻把外部研究者拒於門外，連查核該公司自己剛丟出來的 `crypto-notes` 都遭到阻攔。如果「安全」最後演變成只有極少數閉源巨頭內部團隊才能接觸前沿工具、而廣大社群只能拿到閹割版與上一代模型，這套防護機制就會不可避免地招致「研究審查」與「藉安全行壟斷」的反彈。

對正在將前沿模型導入工作流的開發團隊而言，這則案例也帶來很務實的工程提醒：模型版本升級不再保證全面正向提升，新的安全護欄與靜默降級路由可能在一夜之間破壞既有任務的可用性。與其把關鍵流程綁死在單一供應商的旗艦模型上，團隊需要把「拒答率與模型降級偵測」納入日常監控，並預留跨模型切換與評估機制——當單一廠商的安全策略出現劇烈擺盪時，系統才不會跟著停擺。
