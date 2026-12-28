---
title: "Google DeepMind 為 Gemini 加入專屬密碼分析防護：封鎖破解主流加密與削弱複雜度假設"
description: "Google DeepMind 宣布在 Gemini Carbon 與 Neon 導入專屬密碼分析防護並更新禁用政策，封鎖破解主流加密與削弱複雜度假設，同時保留後量子遷移、資安防禦與數學驗證空間。"
date: 2026-12-28
author: Google DeepMind
layout: post
permalink: /2026-12-28/gemini-dedicated-cryptanalysis-safeguards.html
image: /2026-12-28/og-gemini-dedicated-cryptanalysis-safeguards.png
---

<div class="hero-badge">AI News · 2026-12-28</div>

![](/ai-articles/2026-12-28/og-gemini-dedicated-cryptanalysis-safeguards.png)

**原文連結：** [Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

## 摘要

- **AI 加速密碼分析風險**：Google DeepMind 指出，近期密碼分析（cryptanalysis）領域的進展顯示，面對配備 AI 或量子電腦的攻擊者，部分廣泛使用的密碼系統已不如過去認為的那麼安全，而 AI 的投入正迅速放大主流加密遭到破解的風險。
- **呼應美國 12 月 2 日政府公告與跨界承諾**：此舉銜接美國國家安全局（NSA）、網路安全與基礎設施安全局（CISA）及國家網路總監辦公室（ONCD）於 12 月 2 日發布的公告（敦促各界加速遷移至後量子加密），Google 也已與另外七家 AI 實驗室及網際網路企業共同承諾投入資源支援轉型。
- **更新禁用政策，比照網路攻擊與 CBRN 規範**：經與資安防禦社群深入討論並與美國政府溝通合作後，Google 將更新《生成式 AI 禁止使用政策》（Generative AI Prohibited Use Policy），比照既有的網路攻擊與化學、生物、放射性或核武（CBRN）濫用限制，更明確禁止利用模型降低廣泛使用之密碼學的安全性。
- **Gemini Carbon 與 Neon 率先導入三大限制**：防護機制已開始部署於最新版 Gemini 模型（目前為 Carbon 與 Neon），旨在防止 Gemini 被用於破解廣泛使用的密碼系統、削弱密碼學背後的計算困難度假設（hardness assumptions），或以會影響密碼學的方式縮小計算複雜度類別（computational complexity classes）之間的差距。
- **明確保留防禦性資安與學術研究用途**：Google 強調護欄僅針對極少數特定請求，資安防禦人員仍可持續使用 Gemini 進行後量子密碼學程式碼遷移、透過密碼學函式庫強化軟體、執行安全審查、改寫系統以提升安全性與防禦作業；學界則可繼續用於密碼學與密碼分析演算法的教育和教科書層級學習，以及產生與檢查數學證明（包含像以 AlphaProof Code 形式化驗證 Signal 協定這類工作）與更廣泛的數學和科學研究。
- **承認雙重用途會帶來誤判並持續調校**：DeepMind 坦言，針對密碼分析這類具雙重用途（dual-use）的操作導入 AI 護欄，偶爾難免出現不必要的拒答，團隊正持續精進防護機制以降低誤判（false positives），並透過 Fairwind Program 等計畫持續與資安防禦人員合作。

<div class="sep">· · ·</div>

2026 年 12 月 27 日 · 類別：Models · 作者：Google DeepMind

**防止 Gemini 被用於破解廣泛使用的密碼系統**

現代密碼學支撐著整個網際網路的安全，從私人通訊、金融系統，到軟體更新與雲端基礎設施，無一不仰賴它的保護。然而，專門研究如何攻擊密碼系統的密碼分析（cryptanalysis）領域近期取得的新進展顯示，面對動用 AI 或量子電腦的攻擊者，部分廣泛使用的密碼系統，其安全性已不如以往所認為的那般穩固。特別是 AI 在密碼分析上的應用，正迅速加劇廣泛使用之密碼學遭到破解的風險。

本月稍早，這類進展促使美國國家安全局（National Security Agency，NSA）、網路安全與基礎設施安全局（Cybersecurity and Infrastructure Security Agency，CISA）以及國家網路總監辦公室（Office of the National Cyber Director，ONCD）在 12 月 2 日發布公告，呼籲加速遷移至後量子加密（post-quantum encryption）。我們也與另外七家 AI 實驗室和網際網路企業共同[承諾投入資源](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)，協助推動這項關鍵轉型。

在與資安防禦人員進行深入討論並與美國政府溝通合作之後，秉持我們針對網路攻擊及化學、生物、放射性或核武（CBRN）濫用等風險所設立的既有規範，我們將更新《生成式 AI 禁止使用政策》（Generative AI Prohibited Use Policy），更明確規定禁止使用我們的模型來降低廣泛使用之密碼學的安全性。

配合這項政策更新，我們已開始在最新版 Gemini 模型（目前為 Carbon 與 Neon）上部署防護機制，旨在防止 Gemini 被用於破解廣泛使用的密碼系統、削弱密碼學背後的計算困難度假設（hardness assumptions），或以會影響密碼學的方式縮小計算複雜度類別（computational complexity classes）之間的差距。

我們深知穩定且不中斷地存取 Gemini 對開發者與研究人員有多重要。因此，我們格外謹慎地設計這套新護欄，力求將對防禦性資安、教育以及其他科學領域的衝擊降到最低。透過這些作法，我們預期這組護欄只會影響極少數非常特定的請求。

具體而言，從事網路安全防禦工作的人員，依然可以使用 Gemini 將程式碼遷移至後量子密碼學（post-quantum cryptography），並透過密碼學函式庫強化軟體安全。在密碼學以外的資安應用上，防禦人員也能照常運用 Gemini 保護自家軟體與系統——例如執行資安審查、改寫系統部分程式碼以提升安全性，或是進行防禦性資安作業。

在學術研究方面，Gemini 會持續支援密碼學與密碼分析演算法的教育及教科書層級學習。Gemini 也將繼續協助產生與檢查數學證明——例如我們運用 [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) 對 Signal 協定進行形式化驗證的工作——以及更廣泛的數學和科學提問。

我們承認，針對密碼分析這類具雙重用途（dual-use）的操作部署 AI 護欄，偶爾仍可能導致不必要的拒答。我們正持續調整並精進防護機制，以減少誤判（false positives）。

同時，我們也持續透過 [Fairwind Program](https://deepmind.google/fairwind-program/) 等管道與資安防禦人員合作，推動更強韌的網路威脅防禦能力，最終為所有人全面提升網路安全水準。

<div class="sep">· · ·</div>

## 當護欄畫進複雜度理論：密碼分析封鎖背後的攻防現實

這份公告篇幅不長，但把細節攤開來看，最值得整個 AI 與資安社群盯緊的句子，其實是模型防護範圍裡的第三項條件：「以會影響密碼學的方式縮小計算複雜度類別（computational complexity classes）之間的差距」。過去前沿實驗室的安全政策，多半鎖定在具體的惡意行為——像是撰寫滲透腳本、找出特定軟體的零日漏洞，或是協助設計危險物質；如今 Google DeepMind 直接把「削弱密碼學困難度假設」與「縮短複雜度類別差距」擺上與 CBRN 並列的限制層級，等同公開承認前沿 AI 在基礎理論電腦科學與純數學推進上的能力，已經逼近足以動搖現有網際網路加密基石的臨界點。

從產業節奏來看，繼 Anthropic 與 OpenAI 在 12 月相繼收緊密碼學與數學相關限制後，Google DeepMind 成為第三家正式上鎖的主要美國前沿實驗室，代表「密碼分析拒答」已從單一廠商的產品爭議，正式變成前沿閉源模型的產業標準。值得注意的是，這篇公告的措辭明顯吸取了同業近週因「過度拒答數學題與自家程式碼審查」而挨轟的教訓：通篇刻意點名放行後量子遷移、密碼學函式庫整合、資安審查、教科書學習，以及像 AlphaProof Code 驗證 Signal 協定這類形式化證明任務，試圖在「阻擋攻擊」與「別把防禦者和學者趕走」之間畫出一條精細切線。

但對實際在寫安全程式碼的工程師與密碼學研究者而言，這條切線在技術上極難畫準。密碼分析本質上就是典型的雙重用途領域——要確認自家系統是否安全、或驗證某個新協定有沒有結構性破綻，用的往往是跟攻擊者一模一樣的推導方法。一旦護欄靠分類器或對齊訓練判斷意圖，實務上幾乎無可避免會在「誤判率太高，讓正當開發者頻頻撞牆」與「只要換個防禦口吻包裝就輕鬆繞過」之間左右為難。更現實的結構張力在於，這類封鎖只約束透過雲端 API 提供的閉源模型，而開源權重模型的能力正以不到一年的時間差快速逼近。換句話說，在模型層加上密碼分析護欄，頂多是幫全球基礎設施多爭取一段遷移到後量子密碼學（PQC）的喘息空間；真正決定網際網路安全下限的，終究不是靠護欄永遠禁止模型思考數學難題，而是軟體與金融系統能不能趁這段緩衝期完成底層演算法的全面汰換。
