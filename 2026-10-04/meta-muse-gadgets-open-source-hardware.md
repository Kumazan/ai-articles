---
title: "AI 助理走出螢幕：Meta 開源 Muse Gadgets，讓使用者自製硬體裝置"
description: "Meta 開源 Muse Gadgets，提供韌體與 Linux SDK，讓開發者以 ESP32、Raspberry Pi 等硬體連接螢幕、感測器和家電，擴展個人 AI 代理的實體互動場景。"
date: 2026-10-04
author: Kirsten Korosec
layout: post
permalink: /2026-10-04/meta-muse-gadgets-open-source-hardware.html
image: /2026-10-04/og-meta-muse-gadgets-open-source-hardware.png
---

<div class="hero-badge">AI News · 2026-10-04</div>

![](/ai-articles/2026-10-04/og-meta-muse-gadgets-open-source-hardware.png)

**原文連結：** [Meta wants your next gadget to be Muse-infused](https://techcrunch.com/2026/10/02/meta-wants-you-to-build-your-own-muse-gadget/)

## 摘要

- Meta 推出開源專案 Muse Gadgets，讓開發者自製可連接個人 AI 助理 Muse 的硬體。
- 專案提供開源韌體與 Linux SDK，並展示彩色電子紙螢幕、HDMI 電視棒等入門構想。
- 使用者可從 Raspberry Pi、ESP32 等平價裝置起步，連接螢幕、按鈕、感測器或致動器。
- Meta 自製的 Muse Home Link 可讓 Muse 連上家中網路，操作喇叭與智慧電視等裝置。
- Meta 表示製作了 5,000 台 Home Link，將免費提供給 Muse 訂閱者；裝置預計幾週內出貨。
- 這項計畫延續 Meta 擴張 Muse 的布局，目標是讓它不只是一個獨立聊天機器人。

<div class="sep">· · ·</div>

Meta 的個人 AI 代理 Muse 可以替使用者訂旅遊、填表單和購物，已經[受到大眾歡迎](https://techcrunch.com/2026/09/21/metas-muse-is-outpacing-chatgpts-early-mobile-launch/)；Meta 最近推出的一項副專案，則可能特別吸引喜歡動手做的玩家與駭客。

週五，Meta 推出 [Muse Gadgets](https://gadgets.muse.ai/)，這個開源專案讓開發者打造自己的硬體，並把它連接到 Muse。

Meta 提供開源韌體——也就是在裝置上運作的底層軟體——以及 Linux 軟體開發套件（SDK），還附上幾個起步點子。舉例來說，可以替 Muse 加上彩色電子紙螢幕，或把它裝進能插在電視 HDMI 埠上的隨身裝置。

可玩的空間似乎也不小。使用者可以架設 Raspberry Pi 這類平價迷你電腦，或採用市售 ESP32 開發板，再依 Meta 的說法，把 Muse 連到「工作桌上任何東西：螢幕、按鈕、感測器、致動器」。

Meta 也為使用者建立了 Discord 頻道，提供支援。

當然，Meta 自己也已經試做過。Meta 超級智慧實驗室產品主管 Nat Friedman 在 [X 貼文](https://x.com/natfriedman/status/2106099384891158562)中表示，公司打造了一款名為 Muse Home Link 的裝置。這個由 USB-C 供電的小裝置能讓 Muse 連上家庭網路，並與網路中的智慧裝置互動，包括喇叭和智慧電視。

Friedman 表示，Meta 實際製作了 5,000 台 Home Link，並將趁數量有限時免費送給 Muse 訂閱者。考量到 Friedman 的 Home Link 貼文在幾個小時內就獲得近 30,000 次瀏覽，這批免費裝置可能早已被搶光。他說 Home Link 預計幾週內就會開始出貨。

Muse Gadgets 或許不會吸引所有人，但它很符合 Meta 的全力押注方向：讓 Muse 不再只是獨立的聊天機器人。Meta 不只想把 Muse 推向一般消費者，也正積極爭取[小型企業](https://techcrunch.com/2026/09/29/meta-is-expanding-its-ai-agent-muse-to-small-businesses/)與大型企業。

本週稍早，Meta 推出 Muse for Small Business，這項服務在用量限制內免費，並可連接 Shopify、Dropbox 和 Slack 等工具。Meta 也成立了新的業務部門 Meta Enterprise Platform，協助公司向企業客戶推廣 AI 產品。

讀者透過本文中的連結購買商品時，TechCrunch 可能會獲得少量佣金；這不影響其編採獨立性。

作者簡介：Kirsten Korosec 是記者與編輯，十多年來報導交通運輸的未來，題材涵蓋電動車、自動駕駛車、城市空中交通與車載科技。她目前是 TechCrunch 交通運輸編輯，也是 TechCrunch《Equity》Podcast 的共同主持人；她同時是 Podcast《The Autonocast》的共同創辦人與共同主持人。她過去曾為 Fortune、《The Verge》、Bloomberg、《MIT Technology Review》和 CBS Interactive 撰稿。

如需聯絡 Kirsten 或查證是否為她本人聯繫，可寄信至 kirsten.korosec@techcrunch.com，或透過 Signal 傳送加密訊息給 kkorosec.07。

<div class="sep">· · ·</div>

## 代理走出螢幕，考驗的是整合與授權

Muse Gadgets 的重點不只是多幾種硬體外型，而是讓 AI 代理有機會從網頁與應用程式延伸到實體環境。對開發者來說，開放韌體和 SDK 能降低原型製作門檻；但真正決定體驗的，仍是代理能安全、可靠地連接哪些裝置與服務，以及使用者能否清楚控制它的權限。若這些邊界處理得好，家庭硬體可能成為代理的新介面；若處理不好，便利也會伴隨更複雜的隱私與安全責任。
