---
title: "2026 年，AI 如何瓦解我們對文字世界的信任：偵測工具 Pangram 與被撕裂的出版界"
description: "The Verge 回顧 2026 年 AI 寫作爭議：AI 偵測新創 Pangram 原意在重建文字信任，卻因文學獎風波、偽陽性與偽陰性爭議撕裂出版界，揭開媒體信任危機。"
date: 2026-12-29
author: Gaby Del Valle (The Verge)
layout: post
permalink: /2026-12-29/pangram-ai-writing-broken-trust.html
image: /2026-12-29/og-pangram-ai-writing-broken-trust.png
---

<div class="hero-badge">AI News · 2026-12-29</div>

![](/ai-articles/2026-12-29/og-pangram-ai-writing-broken-trust.png)

**原文連結：** [The year AI broke our faith in the written world](https://www.theverge.com/tech/1062023/pangram-ai-writing-2026)

## 摘要

- **AI 寫作全面滲透出版與媒體**：從同人小說網站、主流報紙評論版（《Fortune》分析發現超過 12% 的客座評論至少部分由 AI 生成）到文學期刊與重要文學獎，AI 生成文本在 2026 年引發一連串下架與指控風暴。
- **AI 偵測工具 Pangram 反而加劇文壇對立**：成立於 2023 年的 Pangram 以重建信任為使命，卻將原本就分歧的文學圈撕成兩大陣營——擁護者視其為對抗 AI 垃圾內容（AI slop）的防線，反對者則痛批它淪為獵巫工具，而首當其衝的是被指控的作家。
- **《The Rumpus》風波與數據盤點**：作家 Lauren Barbato 寄信給編輯部，質疑巴勒斯坦裔作家 L. F. Khouri 的作品疑由 AI 撰寫（The Verge 作者實測 Pangram 標記為 78% AI 生成），遭主編 Roxane Gay 公開痛批「管好內心的警察」；事後石溪大學電腦科學助理教授 Tuhin Chakrabarty 用 Pangram 掃描該刊自 2024 年 1 月以來的 827 篇文章，發現 8 篇疑似 100% 由 AI 生成，另有 37 篇至少 25% 具 AI 生成特徵。
- **文學大獎爭議暴露出版界的技術盲區**：凱恩非洲文學獎得主 Simbarashe Kundizeza 與大英國協短篇小說獎得主 Jamir Nazir 皆遭 AI 寫作指控，並雙雙經主辦單位調查還以清白，但過程凸顯雙重隱憂——被點名者常為歐美主流出版中心以外的有色人種作家，且刊登得獎作的《Granta》竟直接把小說丟給 Claude 詢問「是不是 AI 寫的」，顯見對生成式 AI 與 AI 偵測平台的根本混淆。
- **偵測準確度與灰色地帶難解**：Pangram 祭出 4,000 美元偽陽性（誤判）懸賞迄今僅 2 人成功請領，顯示偽陽性相對罕見；但 XDA 的廣泛測試指出它更容易出現偽陰性（漏判），只要微調文本或靠 Deft 等反偵測工具就能輕鬆過關，且不同版本對同一段文字甚至會給出相異判定；此外，用 Grammarly 校對、ChatGPT/Claude 潤稿、語音轉文字或 AI 翻譯，也可能把 AI 慣用語（AI-isms）帶進原本由人類撰寫的稿件。
- **爭議背後是本就脆弱的出版產業結構**：無論是否採用 Pangram，這場風波真正照見的是工作機會萎縮、預付版稅縮水、除奇幻愛情小說（romantasy）外閱讀市場全面下滑的產業困境——原本就在夾縫中搶版面的創作者，如今得面對一鍵生成的大量文本競爭。

<div class="sep">· · ·</div>

AI 寫作如今無所不在：從[同人小說網站](https://tchotchke.substack.com/p/fanfiction-has-an-ai-problem)、[主流報紙的評論版](https://fortune.com/2026/12/13/ai-op-eds-wall-street-journal-financial-times-gptzero/)，到你可能從沒聽過的小眾文學期刊，乃至耳熟能詳的雜誌皆然。出版商開始下架遭可信指控使用 AI 的作家書籍，各大文學獎也陸續爆出得獎作品疑似由大型語言模型（LLM）生成或輔助撰寫的爭議。站在這場風暴最核心的，是成立於 2023 年的 AI 偵測新創公司 Pangram——它的使命是「在生成式 AI 內容激增之際重建信任」。

這確實是一項崇高的使命。然而，Pangram 非但沒有重建信任，反而成了這個早已支離破碎的媒體環境中，各種裂痕的具象化身，把本就立場分歧的文學界進一步撕裂成兩個日漸敵對的陣營。一邊是 Pangram 的擁護者，他們認為在對抗 AI 垃圾內容（AI slop）這場無止盡的戰役裡，這是不可或缺的利器；另一邊是 Pangram 的反對者，痛批擁護者拿著一項根本未必可靠的技術大搞獵巫行動。此外，還有大多保持沉默的第三群人站在場邊看著這齣鬧劇上演：那些被指控使用 AI 的作家，而他們恐怕才是承受最大代價的人。

雖然自從 LLM 向公眾開放以來，AI 生成文字就一直存在爭議，但出版產業的緩慢節奏，加上消費級 AI 的持續演進，最終讓各種 AI 指控在 2026 年全面爆發。過去這一年，關於該如何偵測 AI 生成文章的論戰一再重燃，而導火線往往都是某位作家遭到公開指控使用 AI。

最近一起風波的主角是作家 Lauren Barbato。當時她有一篇文章即將在文學雜誌《The Rumpus》刊出，她寫信給編輯部，表示自己懷疑該刊近期發表的另一篇作品看起來像是 AI 寫的。Barbato 在信中強調，她並不想「審查其他作家或文學期刊」，也不想害那位作家惹上麻煩，並坦言近期許多關於使用 AI 的指控[都涉及有色人種作家](https://www.nytimes.com/2026/10/11/opinion/ai-books-fiction-black-writers-racism.html?eafs_enabled=false)。不過，《The Rumpus》的擁有者兼共同主編 Roxane Gay，看來對提出質疑的人比對這項指控本身更有意見。

「我討厭 AI，但我更討厭獵巫行動，」Gay 在 Threads 上如此回應，「拜託管好你那該死的內心警察。你不是被指派的 AI 偵測員，那不是你的工作。」雖然 Gay 沒有指名道姓，但她直接把這件事搬上了檯面。後來 Barbato 在 X 上貼出 Gay 那則 Threads 貼文的截圖，說明對方針對的正是自己寄出的那封信。

社群媒體上對 Barbato 這起質疑的整體反應，正折射出外界圍繞 Pangram 越來越深的裂痕。儘管 Barbato 獲得不少支持，但也遭到排山倒海的惡意圍剿。有人指控她只是嫉妒同行的成功，想靠毀掉另一位處於相對弱勢的作家來抬高自己的事業。這起事件也帶著明顯的種族脈絡：Barbato 是白人，而被她點名作品疑似由 AI 生成的作家 L. F. Khouri 則是巴勒斯坦裔。（姑且不論是非，筆者親自把 Khouri 發表在《The Rumpus》的那篇作品放進 Pangram 檢測，結果被標記為 78% 由 AI 生成。）

在這波初期衝突爆發後，石溪大學（Stony Brook University）電腦科學助理教授 Tuhin Chakrabarty 使用 Pangram [分析了](https://tuhinchakrabarty.substack.com/p/why-is-roxane-gay-defending-ai-writing)《The Rumpus》自 2024 年 1 月以來刊登的 827 篇文章，發現其中 8 篇看起來像是 100% 由 AI 生成，另外還有 37 篇看起來至少有 25% 屬於 AI 生成。

類似案例層出不窮。今年《Fortune》的一項[分析發現](https://fortune.com/2026/12/13/ai-op-eds-wall-street-journal-financial-times-gptzero/)，主流報紙超過 12% 的客座評論至少部分由 AI 生成。不過，鬧得最轟動的案例，莫過於疑似由 AI 生成的作品抱回重要文學大獎。辛巴威作家 Simbarashe Kundizeza 憑藉短篇小說《The Blue Fighter》奪得 2026 年凱恩非洲文學獎（Caine Prize for African Writing），卻在作品被送進 Pangram 檢測後[遭控使用 AI](https://www.theatlantic.com/books/2026/10/caine-prize-winning-short-story-seems-be-ai/688967/)；千里達作家 Jamir Nazir 的小說《The Serpent in the Grove》則在摘下大英國協短篇小說獎（Commonwealth Short Story Prize）後，立刻深陷 AI 代寫疑雲。

在這兩起事件中，遭質疑的都是身處歐美主流出版中心之外的有色人種作家，而提出質疑的個人與機構卻恰恰相反：《The Atlantic》針對 Kundizeza 的作品發表了調查報導，而最早公開點名 Nazir 小說疑似動用 AI 的人之一，則是喬治梅森大學（George Mason University）梅卡圖斯中心（Mercatus Center）的前 AI 訪問學者 Nabeel S. Qureshi。

這兩起案件最終都經由頒獎機構展開調查，並還給兩位作家清白。然而，兩家機構在調查過程中都沒有使用 Pangram；更令人匪夷所思的是，負責刊登大英國協短篇小說獎得獎作品的文學期刊《Granta》，竟然直接把 Nazir 的小說丟進 Claude，問它這篇是不是 AI 寫的——此舉暴露出業界對「生成式 AI」與「AI 偵測平台」之間差異的驚人無知。

但並非所有捲入 AI 指控的作家都能全身而退。最佳例證就是 Mia Ballard：在她被指控使用 AI 後，她的處女作小說《Shy Girl》遭到出版商 Hachette [下架](https://www.nytimes.com/2026/03/19/books/shy-girl-book-ai.html)。（Ballard 否認自己使用 AI，但表示她聘請了一位編輯協助處理書稿，而這位編輯看來動用了 AI。）

外界對 AI 偵測技術整體、尤其是對 Pangram 的批評面向繁多。Pangram 曾被指責淪為「釣魚式審查」的慣用武器，而 Pangram 祭出 4,000 美元懸賞徵求偽陽性（誤判）案例的做法，恐怕也沒能平息這類質疑。但與其說這筆懸賞證明 Pangram 是個縱容用戶替邊緣作家貼上造假標籤的壞角色，不如說它恰恰反映出偽陽性其實相當罕見。到目前為止，只有兩個人成功符合領賞資格：一人發現 Pangram 把作家 Tao Lin 早在 2005 年發表的詩作《i went fishing with my family when i was five》誤判為 AI 生成；另一人找到的則是 2000 年代初期的一份[情色催眠腳本](https://www.pangram.com/blog/false-positive-bounty-update-2026)。

不過，關於 Pangram 的準確度與正當性依然存在質疑，科技網站 XDA 透過[廣泛測試](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/)提出了新的疑慮。整體而言，這款產品出現偽陰性（漏判）的機率高於偽陽性；只要對 AI 生成的文字稍作修改，或是用特定方式提示 LLM 讓輸出讀起來更像人類筆觸，就能相當輕易地製造偽陰性。（一家標語主打「聽起來不像 AI 的 AI 寫作」的新創公司 [Deft](https://deftwriting.com/)，甚至專門打造用來騙過 Pangram 的產品。）XDA 的測試同時顯示，偽陽性恐怕仍是未解之題，因為該產品的不同版本會對同一段文字給出不同的判定結果。

部分批評者也對 Pangram 的資金來源提出倫理疑慮——其背後投資方是以保守立場聞名的創投機構 Andreessen Horowitz——同時質疑「用 AI 偵測 AI」本身並不道德，認為未經作家同意就把作品餵進 Pangram 有違倫理。然而，這種論點其實源自對 Pangram 及其他偵測工具運作原理的根本誤解。Pangram 雖然由機器學習演算法驅動，但它並非生成式 AI；它不會拿使用者的輸入資料來訓練模型，也不會對用戶提交檢測的內容主張著作權。

此外，還有一連串更深層的疑問待解：為什麼有些作家——甚至包括早已擁有豐富出版資歷的人——似乎會用 AI 寫稿，去投稿給大多數人根本不會看的小眾文學期刊？為什麼編輯們似乎無法靠自己識破 AI 生成的文章？更令人憂心的是，出版界一再將獎項頒給這類作品，究竟[反映出這個產業什麼樣的現況](https://thepointmag.com/examined-life/the-part-about-the-machines/)？出版業該如何讓自己與 AI 隔絕，還是現在一切都已經太遲了？如果不用 Pangram，那又該依靠什麼？

另外還有「用多少 AI 才算太超過」的界線問題，以及不知情的作者會不會在無意間落入 Pangram 的瞄準鏡。如果你請 Grammarly 幫忙校對一篇故事，會被標記成 AI 生成嗎？如果你不是叫 ChatGPT 或 Claude 代寫，而只是請它們幫你潤飾文字呢？如果你使用語音轉文字工具，或是用 AI 把文章從一種語言翻譯成另一種語言呢？每個問題的答案都不盡相同，但歸根究柢，關鍵取決於這段文字經過 LLM 改動的幅度有多大。就像要求 ChatGPT「編輯」一張照片往往會產生失真與 AI 痕跡一樣，要求 LLM 編輯一篇文章，也可能會把 AI 慣用語（AI-isms）滲透進原本由人類寫成的作品裡。

撇開個人對 AI 偵測、AI 生成文本，乃至對 Pangram 本身的立場不談，這場圍繞 Pangram 的論戰真正揭露的，是媒體與出版產業本身的脆弱體質。這個產業早就跌破谷底，而且不知為何還在繼續往下墜落：工作機會比以往更少、書籍預付版稅不斷縮水，除了奇幻愛情小說（romantasy）之外，所有品類的閱讀人口都在萎縮。作家們只能在有限的殘羹剩飯裡彼此廝殺。即便網路世界號稱無邊無際，報紙版面依然有限，文學雜誌與期刊的篇幅依然有限，讀者的注意力同樣有限。這在生成式 AI 普及之前早已是如此。供需天平早已長期對創作者不利，而如今有人只要點一下按鈕、或下達一組巧思設計的提示詞，就能把大量生成文字傾瀉進這個原本就供過於求的市場，只讓局面變得更加嚴峻。

<div class="sep">· · ·</div>

## 延伸觀察：當「誰寫的」無法被技術證明，信任成本終將重寫內容與出版規則

這場圍繞 Pangram 的文壇大戰，表面上看是「抓假派」與「反獵巫派」的路線之爭，但從 AI 工程與系統設計的角度拆解，背後其實卡著三個短期內無解的結構性矛盾。

首先是偵測與規避之間極度不對稱的攻防賽局。Pangram 用 4,000 美元懸賞換來「極低偽陽性」的公信力，但在技術實務上，追求極低偽陽性幾乎必然以放寬偽陰性為代價。當 Deft 這類主打反偵測的寫作工具出現，或是使用者只要換個提示詞、手動改寫幾句就能繞過偵測器，事後鑑識就陷入了尷尬局面：真正有心規避規則的人輕鬆過關，反而是偶爾請 LLM 潤稿、翻譯或非母語寫作的人更容易被夾在灰色地帶裡承受信任風險。

其次是出版與內容守門端的技術素養落差。《Granta》把得獎小說丟給 Claude 詢問「這是不是 AI 寫的」，以及部分批評者誤以為判別式分類器會像生成式模型一樣拿輸入去訓練或竊取版權，這兩種截然相反的誤解指向同一個問題——負責制定規範與仲裁爭議的機構，至今仍缺乏對 AI 技術邊界的基本理解。一旦缺乏可靠的技術判準，每一場爭議就會迅速滑向情緒動員、種族政治或私下站隊，讓信任崩壞的速度比 AI 生成文字本身還快。

最後，真正的考驗其實落在「混合寫作」成為常態之後。當 Grammarly 校對、語音轉文字、跨語翻譯與 LLM 潤稿全面進入日常工作流，執著於用一條二元紅線去分辨「100% 人類」與「沾染 AI」，已經越來越難以執行。對媒體、出版商與內容平台而言，把全部希望押注在更強的偵測演算法上恐怕只是緩兵之計；更有建設性的方向，或許是建立明確的 AI 輔助揭露分級、在關鍵投稿與出版環節引入可驗證的編輯歷程（provenance），同時重新追問一個更刺耳卻更根本的問題：如果連資深編輯與評審都分不出 AI 作品與人類佳作的差別，究竟是 AI 太會模仿平庸，還是出版業自己早就在獎勵一種高度公式化的寫作模板？
