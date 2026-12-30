---
title: "用程式碼擊敗神經網路：6.3 Astra 不靠神經網路與梯度下降，在 ImageNet 贏過 AlexNet"
description: "Jiayi Weng 讓 6.3 Astra 以啟發式學習寫純程式碼：不靠神經網路在 ImageNet 達 66.0% 勝過 AlexNet，並突破圍棋、Atari 與轉筆。"
date: 2026-12-30
author: Jiayi Weng
layout: post
permalink: /2026-12-30/beating-neural-nets-with-code.html
image: /2026-12-30/og-beating-neural-nets-with-code.png
---

<div class="hero-badge">AI News · 2026-12-30</div>

![](/ai-articles/2026-12-30/og-beating-neural-nets-with-code.png)

**原文連結：** [Beating Neural Nets with Code（Jiayi Weng）](https://trinkle23897.github.io/beating-neural-nets/)

## 摘要

- **純程式碼突破 ImageNet**：半年內，寫碼代理從「無法想像如何解 ImageNet」躍進到由 `6.3 Astra` 寫出不含神經網路（NN）與梯度下降的 237 行推論程式碼（Fisher vector + ridge regression + 512 類交互複查），在 ImageNet-1K 官方驗證集拿下 **66.0%** top-1 準確率，超越 AlexNet 的 56.5%，距 ResNet-18（69.8%）不到 4 個百分點。
- **Atari 與 MuJoCo 全面超越舊基線**：`6.3 Astra` 一次為 104 款 Atari 遊戲與 11 項 MuJoCo 任務撰寫純程式碼策略，在執行時零神經網路、零 Token 消耗；《Montezuma's Revenge》灰階平均分從六個月前的 400 暴增至 **389,348**（原版 RGB 逐幀版本達 **413,929**），57 款 Atari 較作者前次最佳成績取得 **53 勝 2 和 2 負**（對比 Agent57 均值為 19 勝 1 和 37 負），11 項 MuJoCo 對比 Minari 神經策略則以 **7 勝 1 和 3 負**領先。
- **2,000 行 C++ 圍棋程式擊敗教師**：直接讓 `6.3 Astra` 下 19×19 圍棋對戰 Pachi 500 僅得 6 勝 26 敗（18.75%）；改讓它透過自我對弈迭代 300 輪打造無神經網路的 MCTS + 棋型表引擎（約 2,000 行 C++、34.9 MiB 權重檔），關掉模型後獨立測試對 Pachi 500 勝率達 **75.0%**（384/512）、對 GNU Go 10 達 **54.5%**、對 KataGo S65M（1 visit）達 **12.5%**，推算約 **1,290 Elo**（遠超直接對弈的約 920 Elo）。
- **1.62 MB 壓制 CIFAR-100 與 365 位元組轉筆機器人**：無任何 import 或 kernel ridge regression 的 CIFAR-100 程式僅佔 **1.62 MB**（1,624,148 bytes）便取得 **72.07%** top-1，勝過 ResNet-20（69.06%）；保留訓練圖的 79.93 MB 版本達 **79.66%**。12 月 28 日更新中，僅 **365 bytes** 的 Python 腳本讓 Unitree 模擬機械手接住掉落筆並旋轉一分鐘的成功率達 **89.2%**，筆變粗 10% 後仍維持 85%，且可在 **1.3 秒**內重算新握姿並拉回 **90%**。
- **重新定義神經網路與 Heuristic AGI**：作者提出挑釁性假說——神經網路或許只是「人類智慧稀缺」下的權宜之計；若將程式與架構都視為規則的編碼，當代理的搜尋與寫碼能力指數成長，人類可能以第一代神經 AGI 建構不依賴神經網路的 **Heuristic AGI**，換取秒級疊代、無災難性遺忘的持續學習與更易驗證的對齊。
- **大膽預測與可重現開源**：作者公開預測下一代模型不靠神經網路與梯度下降便能擊敗 ResNet-18（69.8% top-1），並在數百輪內造出更強圍棋引擎（甚至邁向 5,000 Elo），完整程式碼、權重、評測腳本與對局紀錄已於 `Trinkle23897/beating-neural-nets` 整理（含附錄說明）。

<div class="sep">· · ·</div>

程式碼是人工智慧最早的形式。我認為，它也會是最後的形式。

*（原頁面插圖：一個微笑的程式碼角色一拳打飛 AlexNet，同時一腳踢開 Deep RL。）*

六個月前，我在〈[Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/#en)〉（LBG）中，曾對 [ImageNet 寫下這段話](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6)：

> 以我目前的認知，我無法想像有任何代理能寫出純 Python 程式碼、不使用神經網路，就解決 ImageNet。

六個月後，6.3 Astra 把它寫出來了。

它在 ImageNet 拿下 **66.0%** top-1 準確率，領先 AlexNet 的 56.5%，距離 ResNet-18 的 69.8% 也不到 4 個百分點。這個分類器從訓練到推論的每一個環節，完全沒有使用神經網路（neural networks，NNs）或梯度下降（gradient descent）。

那麼，我六個月前究竟測到了什麼？是 Heuristic Learning（啟發式學習，簡稱 HL）的極限，還是當時我手邊寫碼代理的極限？更進一步問：要打造通用人工智慧（AGI），我們真的需要神經網路嗎？

我的猜想是，神經網路或許只是通往 AGI 的一塊墊腳石。一旦我們用神經網路造出第一個 AGI，我認為可以讓它運用 Heuristic Learning，去打造一個完全不依賴神經網路的 **Heuristic AGI**。

這聽起來有點天方夜譚。我們目前還做不到，但現在已經能讓 6.3 Astra 寫出一個完全不用神經網路與梯度下降、卻能輕鬆擊敗 AlexNet 的 ImageNet 分類器。

以下所有實驗的程式碼，全部由 6.2 Astra 與 6.3 Astra 撰寫。我在兩者上都開啟了 max 設定，因此你今天就能自行重現這些實驗。

## Heuristic Learning（啟發式學習）

假設我請你寫一支程式來玩 [Breakout（打磚塊）](https://trinkle23897.github.io/learning-beyond-gradients/#en-breakout)，你會從哪裡開始？

*（原頁面影片：Breakout 實玩畫面——球還沒撞上左側牆壁反彈，球拍就已經先往右側移動卡位。）*

你一開始可能會讓球拍直接追著球跑。但玩個幾局後，你會發現一件事：球明明快要撞牆反彈了，幹嘛還繼續傻追？直接算出它的落點，提前在那裡等不就好了？於是你改了幾行程式碼，又多玩了幾局。

決定球拍往哪裡移的方式，就是你的策略（policy）。這整個循環過程就是 [Heuristic Learning](https://trinkle23897.github.io/learning-beyond-gradients/#en)。在梯度下降裡，每次更新改變的是神經網路的權重；在 HL 裡，回饋可以來自任何形式的智慧，而每次更新直接改寫的是策略的程式碼。

## 為什麼不直接寫程式碼？

[Vals AI](https://www.vals.ai/research/hand-built-language-model) 曾讓寫碼代理寫程式去「建造一個神經網路」來解題。我的第一個念頭是：為什麼不直接寫程式來解題就好？幹嘛要在中間塞一個神經網路？而且，為什麼今日幾乎所有做 AI 研究的人，都會本能地假設某些問題「只能」用神經網路解決？

我有時覺得，神經網路只是為了克服「人類智慧稀缺」所做的權宜之計。

問一個人照片裡有沒有貓，可能只要一秒鐘；但如果叫他寫一支能判斷貓的程式，他可能會耗掉一輩子。

神經網路是以極度經濟的方式來運用人類智慧：我們收集大量像「有沒有貓」這樣的判斷，寫一點高層程式碼，挑一個架構，剩下的交給梯度下降。核心想法就是盡可能減少人類介入，直接去擬合資料。

但換個角度想，如果我們活在一個擁有無限人類智慧的平行宇宙呢？我可以把一百萬張照片交給一百萬個人，每人花一秒鐘標註；或者，我也可以請那一百萬個人各自花一輩子，從不同角度研究怎麼把辨識程式寫出來。前者就是我們訓練神經網路的方式，後者則是 HL。

我手上還沒有一百萬名研究科學家，不過要多開幾個 Codex 工作階段倒是簡單得很。我預期從 Codex 獲得的智慧會指數級成長，HL 的成本也會以同樣速度下降。終有一天，我們會能用 HL 寫出完全捨棄神經網路的 Heuristic AGI。

## 實證結果

六個月前在 LBG 裡，我挑了兩個例子來說明 Heuristic Learning 的極限。我在《Montezuma's Revenge》上花了大把時間，最高只打到 400 分；面對 ImageNet，我甚至不知道該從哪裡下手。六個月後，我決定讓兩者再試一次。

### 在 Atari 與 MuJoCo 擊敗深度強化學習

讓 [DQN](https://arxiv.org/abs/1312.5602) 學會玩 Atari，曾是 AI 史上的里程碑。

當時我用 GPT-5.4 一個一個硬啃這些任務。這一次，我請 6.3 Astra 一口氣處理全部 [104 款 Atari 遊戲](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/atari/heuristic.py)與 [11 項 MuJoCo 任務](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py)。

在 [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-montezuma) 中，我曾拿《Montezuma's Revenge》示範啟發式方法的極限，當時最佳成績是 400 分；這次我的平均分來到 **389,348**。在兩次都有測試的 [57 款 Atari 遊戲](https://trinkle23897.github.io/beating-neural-nets/results/atari57.csv)裡，我拿這次的「平均分」去對戰上次的「單批最佳分」，結果是 **53 勝、2 和、2 負**。

下表依序比較《2013 DQN 論文》挑選的 7 款遊戲加上《Montezuma's Revenge》，呈現 LBG 批次最佳分、神經網路（Agent57）平均分與 HL（6.3 Astra）平均分：

| Atari | [LBG 批次最佳分](https://trinkle23897.github.io/learning-beyond-gradients/#en-atari57) | NN 均值 · [Agent57](https://proceedings.mlr.press/v119/badia20a.html) | [HL 均值（6.3 Astra）](https://github.com/sail-sg/envpool/pull/462#user-content-sota-scores) |
| --- | ---: | ---: | ---: |
| Beam Rider | 4,834 | **300,509.80** | 122,030 |
| Breakout | 435 | 790.40 | **864** |
| Enduro | 138 | 2,367.71 | **2,372** |
| Pong | 21 | 20.67 | **21** |
| Q*bert | 29,525 | **580,328.14** | 146,528 |
| Seaquest | 760 | **999,997.63** | 632,103 |
| Space Invaders | 2,270 | 48,680.86 | **70,345** |
| Montezuma's Revenge | 400 | 9,352.01 | **389,348** |

前七款遊戲取自 [2013 年 DQN 論文](https://arxiv.org/pdf/1312.5602#page=6)，最後一款是我加進去的。若將全部 57 款遊戲的平均分與 Agent57 相比，HL 的戰績為 **19 勝、1 和、37 負**。

*註：LBG 欄位回報的是批次執行中的最佳分數（不含額外單獨做的 Breakout 實驗）；Agent57 分數取自該[論文附錄](https://proceedings.mlr.press/v119/badia20a/badia20a-supp.pdf#page=16)。HL 使用灰階畫面、每四幀動作一次，每款遊戲平均 [31 種開局](https://trinkle23897.github.io/beating-neural-nets/results/atari-openings.csv)，關閉 sticky actions，上限 108,000 幀。三欄之間的開局條件與前處理方式並不相同。*

在同樣 31 種開局下，另一支[直接對每一幀原始 RGB 畫面做決策的策略](https://github.com/sail-sg/envpool/pull/462#user-content-raw-scores)，在《Montezuma's Revenge》拿下了 **413,929** 的平均分。

針對每項 MuJoCo 任務，我將 [Minari 神經策略](https://trinkle23897.github.io/beating-neural-nets/results/mujoco11.csv)與啟發式程式從[相同的 256 個起始狀態](https://trinkle23897.github.io/beating-neural-nets/results/mujoco-episodes.csv)啟動。以 11 項任務的平均報酬計算，啟發式策略取得 **7 勝、1 和、3 負**。

下表依序比較 11 項 MuJoCo v5 任務在 LBG 平均分、神經網路（SAC／TQC）平均分與 HL（6.3 Astra）平均分的表現：

| MuJoCo v5 | [LBG 均值](https://trinkle23897.github.io/learning-beyond-gradients/#en-ant-and-halfcheetah) | NN 均值 | [HL 均值（6.3 Astra）](https://github.com/sail-sg/envpool/blob/v1.4.0/examples/heuristic/README.md#gymnasium-mujoco) |
| --- | ---: | ---: | ---: |
| [Ant](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L520) | 6,006 | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 5,829 | **6,573** |
| [HalfCheetah](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L683) | 11,837 | [TQC](https://proceedings.mlr.press/v119/kuznetsov20a.html) **17,634** | 14,720 |
| [Hopper](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L465) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) **4,108** | 3,794 |
| [Humanoid](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L39) | — | [TQC](https://proceedings.mlr.press/v119/kuznetsov20a.html) **10,370** | 9,717 |
| [HumanoidStandup](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L332) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 391,702 | **393,579** |
| [InvertedDoublePendulum](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L143) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 9,355.980 | **9,359.875** |
| [InvertedPendulum](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L131) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 1,000 | 1,000 |
| [Pusher](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L224) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) −24.847 | **−24.747** |
| [Reacher](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L158) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) −3.297 | **−3.290** |
| [Swimmer](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L193) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 316.08 | **378.99** |
| [Walker2d](https://github.com/sail-sg/envpool/blob/v1.4.0/envpool/mujoco/gym/heuristic.py#L807) | — | [SAC](https://proceedings.mlr.press/v80/haarnoja18b.html) 6,956 | **7,406** |

LBG 當初只回報了 Ant 與 HalfCheetah，各自在搭配線上規劃（online planning）下平均五個回合。當時我在 HalfCheetah 拿到 11,837。這次我把額外的模擬器拿掉，策略只看姿態與速度；從[原本那五個起始狀態](https://trinkle23897.github.io/learning-beyond-gradients/#en-halfcheetah-staged-tree-mpc)[重跑一次](https://trinkle23897.github.io/beating-neural-nets/results/halfcheetah.csv)拿到 **14,921**，而表中的 14,720 則是 256 個回合的平均。

每項任務都有獨立的策略，但我都用相同介面呼叫它們：

```python
action = policy(obs, step)
```

策略只能看到公開觀測值與步數。它可以維護自己的歷史紀錄，但不能偷看 `env` 內部狀態，從未呼叫任何神經網路，執行時也完全不會用到半個 Token。

六個月前，我好歹在《Montezuma's Revenge》拿到了 400 分；面對 ImageNet，當時則是完全不知道從何開始。

### 不靠神經網路擊敗 AlexNet

我開了兩個全新的工作階段，一個用 6.2 Astra，一個用 6.3 Astra，請它們從零開始挑戰 [ImageNet-1K](https://arxiv.org/abs/1409.0575)，盡可能把 top-1 準確率衝高。程式不能使用神經網路、預訓練特徵或梯度下降——連訓練階段也不行。演算法選擇完全交給它們決定。結果兩者不約而同都選了 [Fisher vectors](https://link.springer.com/article/10.1007/s11263-013-0636-x) 來提取特徵，並用 [ridge regression（嶺迴歸）](https://homepages.math.uic.edu/~lreyzin/papers/ridge.pdf) 做分類。

Fisher vectors 在 2012 年 ImageNet 競賽能跑多遠？我[查了一下](https://arxiv.org/pdf/1409.0575#page=18)：當年 ISI 團隊將 Fisher vectors 搭配 [passive-aggressive 演算法](https://www.jmlr.org/papers/v7/crammer06a.html)訓練分類器，拿下了第二名，只輸給 [AlexNet](https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html)。不知怎麼地，這兩個神經網路模型想到了同一招：替當年的亞軍換個分類器，再跟冠軍重賽一場。

我從 6.3 較早的一版程式碼出發，跑了兩輪篩選（selection）。每一輪都把同一份程式碼交給四個全新工作階段，用 16,000 張開發集（dev）圖片的 top-1 準確率比較改版結果。第二輪的四個工作階段，全部從第一輪的勝者接續改進。

接著我把第二輪的勝者在完整訓練集上重新訓練，它在官方驗證集拿下 **66.0%** top-1。我並沒有花太多時間精調所有細節，我認為 HL 還有很大的進步空間。

#### 6.3 Astra 的 ImageNet 策略長什麼樣？

*（原頁面圖解：從一張貓咪照片的九種尺度抽取圖塊組成 Fisher vector，交由 ridge regression 對 1,000 個類別打分；接著對前 25 名各自引用 512 個相關類別分數進行第二次複查，最後從全部 1,000 類中挑出前 5 名。）*

6.3 寫出的推論程式碼只有 237 行 Python。它是怎麼認出一隻波斯貓的？

它先把照片縮放成九種不同尺度，從像素算出顏色與邊緣方向，再量測各圖塊與從訓練集學到的 992 個常見模式（common patterns）有多大差異。這個步驟會把一張照片轉換成 239,072 個數字，也就是一條 Fisher vector。

把這些數字做加權總和，就得到「波斯貓」的分數。權重怎麼來？把訓練集裡所有波斯貓的標籤設為 1、其他全部設為 0，透過 ridge regression 就能一次直接解出全部 1,000 個類別的權重，完全不需要梯度下降。以下是虛擬碼：

```python
# X holds features, Y labels
# D sets the penalty
W = solve(X.T @ X + D, X.T @ Y)
scores = x @ W  # new photo x
```

到這裡其實就能直接取前五名交差了。但 6.3 想出了一個很巧的啟發式機制，用來對前 25 名做第二次複查。

假設波斯貓擠進了前 25 名。如果我把「波斯貓」本身的分數遮住，只看另外 512 個類別的分數，你還猜得出它是波斯貓嗎？

要挑哪 512 個類別？把訓練集裡所有波斯貓拉出來，看其他哪些類別的平均分數最高：

```python
# S holds training image scores
other = {}
for c in range(1000):
    mask = Y[:, c] == 1
    avg = S[mask].mean(0)
    avg[c] = -float("inf")
    _, other[c] = avg.topk(512)
```

我印出了波斯貓那一列。排在前四名的居然是安哥拉兔（Angora rabbit）、博美犬（Pomeranian）、北京犬（Pekingese）和倉鼠——要看到第五名才會出現另一種貓。

那麼，如果一張照片長得超像兔子，波斯貓的分數該調高還是調低？

假設真正的波斯貓通常在「兔子」和「博美犬」上同時高分，而誤報（false alarm）往往只有「兔子」高分。那下次兩個分數都高時，就幫波斯貓加分；只有兔子高分時，就扣波斯貓的分數。

程式會同時利用這 512 個分數，判斷當前模式比較像真正的波斯貓，還是過去常見的誤報。調整完前 25 名之後，再從全部 1,000 個類別中選出前五名。

寫出這套「複查預測」程式碼的是 6.3 Astra，而程式本身則從 ImageNet 裡學到了：想要辨識波斯貓，順手檢查一下像不像兔子會很有幫助。

下表依序比較 AlexNet、兩種 HL 版本與 ResNet-18 在 ImageNet-1K 上的準確率、權重體積與 H200 單張推論 p95 延遲：

| ImageNet-1K | Top-1 | Top-5 | 權重（MiB） | H200 單張 p95（ms） |
| --- | ---: | ---: | ---: | ---: |
| [AlexNet](https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) · [TorchVision](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.alexnet.html) | 56.5% | 79.1% | 233.09 | 17.38 |
| HL（6.2 Astra） | 59.3% | 79.5% | 62.28 | 21.54 |
| HL（6.3 Astra） | 66.0% | 83.9% | 62.18 | 20.77 |
| [ResNet-18](https://arxiv.org/abs/1512.03385) · [TorchVision](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html) | 69.8% | 89.1% | 44.66 | 20.98 |

兩個 HL 策略在 top-1 與 top-5 上都贏過 AlexNet。

#### 這套方法在 ImageNet 以外管用嗎？

Fisher + ridge 會不會只是剛好適合 ImageNet 的奇技淫巧？我把 6.3 的程式碼另外放到四項視覺任務上，與卷積神經網路（CNNs）正面對決，雙方都在相同資料上從零訓練。

下表依序比較四項視覺基準中 Fisher + ridge 與 CNN 的表現：

| 任務 | 指標 | Fisher + ridge | CNN |
| --- | --- | ---: | ---: |
| [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) · 服飾分類 | 準確率 ↑ | 93.61% | 94.77% |
| [Omniglot](https://github.com/brendenlake/omniglot) · 單樣本字元辨識（20-way） | 準確率 ↑ | 90.00% | 93.25% |
| [CamVid](https://mi.eng.cam.ac.uk/research/projects/VideoRec/CamVid/) · 街景分割（未見影片） | mIoU ↑ | 45.1 | 55.2 |
| [NYU Depth V2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html) · 單目深度估計 | 平均單張 RMSE (m) ↓ | 0.83 | 0.71 |

六個月前，我白紙黑字寫下「我無法想像」。這一次，我願意做一個歡迎日後檢驗的預測。

把 6.3 Astra 換成下一代模型，同樣從零開始。我打賭最後寫出的策略，仍然不用神經網路與梯度下降，卻會在 ImageNet-1K 上擊敗 TorchVision 的 ResNet-18（69.8% top-1）；我認為它在其他視覺任務上也會贏過 CNN。

### 用 2,000 行程式碼在圍棋擊敗老師

[AlphaGo](https://www.nature.com/articles/nature16961) 曾是 AI 史上的另一座里程碑。

我讓 6.3 Astra（max）跟一款還不錯的圍棋引擎 [Pachi 500](https://pachi.or.cz/) 下了 32 盤 19×19 圍棋。每一手我都把棋盤傳給模型，請它回報座標。兩天後，它的戰績是 **6 勝 26 敗**（18.75%）。

那如果改讓它從零寫一支程式代替自己下棋呢？一開始更慘：第一版對上同樣的 Pachi，512 盤只贏了 1 盤。

在 [AlphaGo Zero](https://www.nature.com/articles/nature24270) 裡，神經網路負責兩件事：策略網路（policy）告訴蒙地卡羅樹搜尋（MCTS）先探索哪些著手；價值網路（value）估計當前局面的勝率。程式用 MCTS 跟自己下棋，再用每手搜尋結果與最終勝負訓練網路。

如果我們保留 MCTS 與自我對弈（self-play），只拿掉神經網路，換上 HL 會怎樣？

6.3 寫出的啟發式棋手，用局部棋型表（tables of local patterns）與決策樹來替著手打分；判斷盤勢時，它會快速替雙方推演後續變化並數出各自控制的區域。它會記下費盡千辛萬苦搜尋才想通的結果，下一次就能變成反射動作。比方說，程式原本總給某種棋型裡的一步很低的分數，但每次真正算進去之後又很喜歡那步棋；於是它就利用自我對弈紀錄把那步的分數拉高。上次苦思半天才找到的一手，下次直接成為第一候選。

這個啟發式棋手只靠自己的對局訓練，沒有神經網路也沒有梯度下降。每輪結束時，它會分別對 Pachi 500、GNU Go 10 和 KataGo S65M 各下 32 盤。6.3 收到的回饋，只有「每個對手各一個勝率數字」，它完全看不到這 96 盤的棋譜。憑著這三個數字與自我對弈紀錄，6.3 自己改程式碼並決定要保留哪一版。

我也把相同提示詞交給 6.2 Astra。兩者都跑了 300 輪迭代。藍線與橘線分別是 6.3 與 6.2 寫出程式的勝率，紫色虛線則是 6.3 親自下棋的勝率。

*（原頁面折線圖：300 輪 19×19 自我對弈期間對 Pachi 500 的勝率變化；6.3 Astra 親自下棋僅贏 6/32 盤，勝率 18.75%。）*

6.3 寫出的程式跟自己下了 36,000 盤棋。選出要保留的版本後，我關掉 6.3，讓程式獨立跟 Pachi 再下 512 盤。這一次，程式贏了 **384 盤**——勝率 **75%**。

連同 MCTS 在內，整個棋手程式只有約 2,000 行 C++。它從自我對弈學到的東西，全塞進一個 34.9 MiB 的檔案裡，內容包含不同棋型的著手分數、回應對手上一手的策略，以及估計各點歸屬的決策樹與表格。

對上其他兩家對手呢？選版定案後，我將兩個版本的初始版與最終選定版分別做了獨立測試，每個對戰組合各下 512 盤，下表顯示各組合的勝率（勝場／總盤數）：

| 19×19 棋手 | Pachi 500 | [GNU Go](https://www.gnu.org/software/gnugo/) 10 | [KataGo](https://github.com/lightvector/KataGo) S65M（1 visit） |
| --- | ---: | ---: | ---: |
| 6.2 Astra · 初始版 | 0%（0/512） | 0%（0/512） | 0%（0/512） |
| 6.2 Astra · 選定版 | 15.6%（80/512） | 15.8%（81/512） | 0.6%（3/512） |
| 6.3 Astra · 初始版 | 0.2%（1/512） | 0.6%（3/512） | 0.2%（1/512） |
| 6.3 Astra · 選定版 | **75.0%**（384/512） | **54.5%**（279/512） | **12.5%**（64/512） |

換算成 Elo 是多少？我用了兩個版本的 [Leela Zero](https://github.com/leela-zero/leela-zero) 先替[這三個對手定標](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-elo)，再從勝率反推。綜合三者表現，6.3 Astra 親自下棋約 **920 Elo**；而它寫出的程式在獨立測試裡約 **1,290 Elo**。

*（原頁面折線圖：300 輪 19×19 圍棋推算 Elo 曲線；虛線標示五個對手的評分與 6.3 Astra 親自下棋的 923 Elo。）*

我敢打賭，下一代模型從零跑 HL，不用 300 輪就能寫出對這三家對手勝率都高出許多的棋手，甚至可能出現 5,000 Elo 的程式。

## 一些思考

我回頭翻了 [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6)，讀到本文開頭引述那句話的「前一句」：

> 它受限於程式碼所能表達的範圍，尤其是在複雜感知與長程泛化上。

細想之下，我當初怎麼會從「我想像不到寫碼代理寫得出這種東西」，一路推論成「程式碼表達不了」？就我所知，過去六個月裡 Python 的表達能力可沒有變強半分。

在 Atari 與 MuJoCo 上，只要環境夠單純、負責寫策略的代理又善於消化回饋，我們有時一小時內不斷迭代程式碼就能打到滿分。

ImageNet 則說明了一件事：隨著寫程式碼的代理越來越聰明，原本我覺得很難用啟發式處理的問題，也開始解得開了。

圍棋的結果更有意思。當我把 6.3 Astra 的 Token 花在「決定每一手下哪裡」時，對 Pachi 勝率只有 18.75%；當我把同樣資源花在「改進一支圍棋策略程式」時，最後得到的程式對 Pachi 勝率達 75%，而且上場下棋時一個 Token 都不用花。

那麼，Heuristic Learning 究竟能走多遠？

### Heuristic AGI

回到那個平行宇宙。

如果我真的有一百萬名研究科學家可以調遣，幹嘛只叫他們讓電腦辨識貓？

能不能直接請他們想辦法做出 AGI？

那個宇宙裡的人類可以揮霍無限智慧，去搜尋離散的程式空間（discrete space of programs），不斷測試、修改、組合各種解題方法。

我認為那個宇宙很有機會從零寫出一套龐大的專家系統，在完全不用任何一個神經網路的情況下達成 AGI。姑且稱它為 **Heuristic AGI**。

### 超越模型、神經網路與 LLM

首先，到底什麼叫做「模型（model）」？

我剛才寫 ImageNet 分類器的模型體積是 62.2 MiB，圍棋棋手是 34.9 MiB。假設我把分類器的某個權重，或是某種圍棋棋型的分數硬編碼（hardcode）進程式裡，我是把模型變小了嗎？如果我把所有決策樹全改寫成 `if-else` 陳述句呢？

所以，程式碼本身也是模型的一部分。CNN 靠訓練學出權重，但我在訓練還沒開始前，早就把一些規則寫進網路架構裡了。我們通常把這類啟發式設計稱為歸納偏置（inductive bias）。

如果我知道怎麼把所有規則全寫成程式碼，我就能直接造出 Heuristic AGI。

現在把這個想法反過來。如果我們把 AGI 想像成「一支知道所有規則的程式」，這會怎麼改變我們對今日機器學習各個環節的看法？

- **預訓練（Pretraining）**：從堆積如山的資料裡抽取規則，看能往神經網路裡塞進多少條。
- **架構搜尋（Architecture search）**：尋找一種更能從資料學出規則、也能在同等大小的網路裡塞下更多規則的表達方式。
- **縮放定律（Scaling laws）**：這讓我很好奇除了 loss 之外，還有什麼會隨算力縮放？我猜是網路學到的「規則數量」。如果我們把規則數對算力畫圖並放大檢視，我預期會看到階梯狀（staircase）上升——只是因為規則實在太多，loss 曲線看起來才像連續的。
- **強化學習（RL）**：透過試錯找出有用的規則，再寫回策略裡。
- **蒸餾（Distillation）**：教小模型學會大模型學到的規則。如果小模型的架構根本表達不出其中某些規則，就會出現再怎麼訓練也消不掉的誤差。

我們還可以再推一步，用同一個眼光看待 prompt、skill 與模型權重。假設我希望 Codex 每次改完程式碼都跑測試：我可以把這條規則寫進 prompt、封裝成 skill，或用 RL 訓進模型權重。這三種做法，我預期會得到相同行為。

照這個邏輯推下去，「強化學習即服務（RL as a Service）」對成熟的 AGI 來說就沒什麼意義了。它應該能直接從任務當下的上下文推導出需要的規則；如果給了同樣資訊卻還得靠 RL 微調才知道該做什麼，代表它還有規則沒學完，離 AGI 還有一段距離。

又為什麼神經網路至今仍有那麼大的壓縮空間？我猜，今日架構在表達同一組規則時存在大量冗餘。換個架構，[SqueezeNet](https://arxiv.org/abs/1602.07360) 只用 1/50 的參數量就做到近似 AlexNet 的準確率；近期 [Wenhao Chai](https://wenhaochai.com/blogs/swe-pretrain.html) 從零訓練一個僅數千萬參數的模型，就已經能解出 SWE-bench Verified 上的部分題目。換一套架構，也許只要原本百分之幾的參數就能表達同樣的規則。

那如果連「必須是神經網路」的限制都拿掉呢？假設我們從零寫一支程式，不斷用 HL 測試與重構，直到找出表達這些規則的最短寫法。原則上，我們就會得到智慧的最小表達形式（minimal representation of intelligence）——它可能出人意料地小，耗電量也差不多就跟人腦一樣。

受到 [Dmitry](https://x.com/DmitryRybin1/status/2136751578006909082) 的啟發，我用 HL 寫了一支 [CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html) 分類器。在完全沒有 import 也沒用 kernel ridge regression 的條件下，僅 **[1.62 MB](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100/no-imports#results-without-reference-photos)** 的程式碼與學到的規則就拿下 **72.07%** top-1 測試準確率，擊敗 [ResNet-20](https://arxiv.org/pdf/1910.10699#page=6) 的 69.06%。另一支保留訓練圖片的版本體積為 **[79.93 MB](https://github.com/Trinkle23897/beating-neural-nets/tree/main/cifar100/no-imports#results-that-require-the-training-photos)**，達到 **79.66%**，僅比 2016 年含 dropout 的 [Wide ResNet-28-10](https://arxiv.org/pdf/1605.07146#page=10) 少 1.49 個百分點。

*（原頁面圖表：CIFAR-100 測試集上，1.62 MB 的 HL 分類器取得 72.07%，介於 ResNet-20 的 69.06% 與 ResNet-164 的 75.67% 之間。體積統計在 HL 端計入全部推論檔案，在神經網路端僅估算 FP32 權重。）*

下表依序比較不同體積的 HL 無依賴版本與多個神經網路基線在 CIFAR-100 上的驗證集與測試集 top-1 準確率：

| [CIFAR-100](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-cifar100) | Val Top-1 | Test Top-1 |
| --- | ---: | ---: |
| HL · [758 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/triples.py) | 12.30% | 11.90% |
| HL · [1,696 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/wasm/predict.c) | 21.88% | 21.85% |
| HL · [4,079 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/patches.py) | 31.36% | 31.99% |
| HL · [16,380 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/python/cooccur.py) | 42.24% | 43.47% |
| HL · [21,192 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/pairs.s) | 48.12% | 50.09% |
| HL · [69,240 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/pairs.s) | 54.44% | 56.96% |
| [ResNet-20](https://arxiv.org/pdf/1910.10699#page=6) | — | 69.06% |
| HL · [1,624,148 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/rules.c) | 72.02% | 72.07% |
| [ResNet-164](https://arxiv.org/pdf/1603.05027#page=10) · Pre-activation | — | 75.67% |
| HL · [79,925,292 B](https://github.com/Trinkle23897/beating-neural-nets/blob/main/cifar100/no-imports/native/photos.c) | 79.32% | 79.66% |
| [Wide ResNet-28-10](https://arxiv.org/pdf/1605.07146#page=10) · Dropout | — | 81.15% |
| [Wide ResNet-28-10](https://arxiv.org/pdf/2010.01412#page=6) · AutoAugment + SAM | — | 87.2% |
| [PyramidNet + ShakeDrop](https://arxiv.org/pdf/2010.01412#page=6) · AutoAugment + SAM | — | 89.7% |

保留訓練圖片的版本在驗證集（45,000 張訓練圖）佔 71,921,900 bytes，在完整測試集（50,000 張訓練圖）佔 79,925,292 bytes。

### 機器人學（Robotics）

六個月前我在 [LBG](https://trinkle23897.github.io/learning-beyond-gradients/#en-section-6) 裡曾建議，機器人可以先透過階層式 HL 累積經驗，再定期把這些經驗蒸餾回神經網路。但現在看來，如果我手上已經有一段程式碼把問題解得妥妥貼貼，幹嘛還要去訓練一個神經網路來逼近它？機器人完全可以用 HL 當場寫出策略；下次遇到同樣問題，直接重複使用就好。這就像是一層「省下智慧的快取」。

我們已經能用 HL 寫程式碼解完前面全部 11 項 MuJoCo 任務。隨著前沿模型更強，今天要花一小時才寫完的控制器，明天可能只要一分鐘；再下一代，也許一秒鐘就能寫出更好的。

如果真的走得通：一台機器人遠遠看到一段台階高低不平的樓梯，在走過去的那 10 秒內，它現場寫出一套策略並在模擬器裡試跑幾次。剛看到樓梯時它還不會爬，走到階梯前它已經會了；下次再遇到類似樓梯，直接呼叫快取好的策略就行。

這麼看來，「反射動作（reflex）」或許本來就是智慧的一種快取。

*12 月 28 日更新。* 本文發佈四天後，[宇樹科技（Unitree）宣布開源轉筆模擬環境](https://x.com/UnitreeRobotics/status/2137506962111955271)。由於 [6.3 Astra](https://help.openai.com/en/articles/9624314-model-release-notes) 發佈得更早，我不擔心它在預訓練裡看過 [Unitree 的程式碼](https://github.com/unitreerobotics/unitree_dex5s_pen_spin)。

我只給了代理一個 Unitree 模擬機械手，沒有提供任何人類示範動作或 repo 內的獎勵函式。透過 HL，我最後得到 **[365 bytes 的 Python](https://trinkle23897.github.io/beating-neural-nets/unitree/365b.py)**，能接住掉落的筆並連續旋轉一分鐘，成功率達 **[89.2%](https://trinkle23897.github.io/beating-neural-nets/#en-appendix-unitree)**。它甚至展現了一點泛化能力：我把筆加粗 10%（16 mm → 17.6 mm），同一份程式碼依然有 **85%** 成功率；我再把先前的旋轉軌跡餵給腳本，它在 **1.3 秒**內就算出一套[新握姿](https://trinkle23897.github.io/beating-neural-nets/unitree/365b-thick.py)，把成功率重新拉回 **90%**。

*（原頁面影片：一隻機械手接住掉落的筆，循環切換 8 個姿勢維持轉筆；紅字標出筆加粗 10% 時需要調整的關節角度。）*

### 我們對 RSI 的方向走對了嗎？

我所說的[遞迴式自我改進（recursive self-improvement，RSI）](https://www.sciencedirect.com/science/article/pii/S0065245808604180)，指的是 AI 自己尋找更好的架構與演算法來強化自己。假設我們造出了第一代 AGI，並要求它做研究打造第二代——第二代還會是神經網路嗎？

我認為用神經網路做 RSI 最大的問題，是每一輪迭代都太慢了。你發現一個問題、收集資料、跑實驗、看點子行不行，再放大規模到前沿模型——這一切不可能在幾秒內跑完，有些想法光要驗證就得重新跑一整輪預訓練。

如果是 Heuristic AGI，原則上我可以找出處理該問題的那段程式碼，修好出錯的地方，再跑回歸測試（regression test）；有時整套迭代只要幾秒鐘。它也天然支援沒有災難性遺忘（catastrophic forgetting）的持續學習：我只改我想修的行為，其餘部分直接靠測試確認一切照舊。

如果我還能形式化描述 Heuristic AGI 的行為，我就能解釋它為什麼這麼做、也能檢查它有沒有遵守我給的規則——這應該會讓對齊（alignment）容易得多。

當然，我們也有可能一路堅持走神經網路這條路。從簡單的 [Transformer](https://arxiv.org/abs/1706.03762) 出發，不斷做架構搜尋。架構變得越來越複雜、從資料抽取規則的效率越來越高。也許終有一天，架構本身就編碼了多到驚人的規則，模型連訓練都不用、隨機初始化就能運作——到那時候，我們不就等於手動造出了一台龐大的 Heuristic AGI 嗎？

*（原頁面插圖：一個寫碼代理正替一棵長滿程式碼的樹澆水——這棵樹上的程式碼，未來能自己拿起澆水壺種出下一棵樹嗎？）*

稍早在評估 Heuristic AGI 是否可行時，我假想了一個擁有無限人類智慧的平行宇宙。但只要我們真的把神經網路訓練到 AGI 的臨界點，我們能同時派上研究前線的副本數量，基本上就只取決於手上有多少算力。只要算力夠多，我們就擁有一個相當逼真的平行宇宙近似版本。

那麼，為什麼不讓第一個神經 AGI 從零幫我們打造一個 Heuristic AGI？如果走得通，從此之後就能「用程式碼去改進程式碼」。

神經網路是我們今天造出 AGI 的最佳途徑——只因為我們還沒有 AGI。

*（免責聲明：以上為作者個人觀點，不代表雇主立場，亦與任何特定公司專案、產品計畫或內部工作無關。）*

### 致謝

本文許多想法誕生於與 [Siping Wang](https://github.com/wangsiping97) 的日常對話，感謝 Siping。也感謝 [Tairan He](https://tairanhe.com/)、[Chenyang Zhao](https://zhaochenyang20.github.io/Chayenne/)、[Zhezheng Luo](https://www.linkedin.com/in/zhezheng-luo-707394231)、[Jiashuo Liu](https://ljsthu.github.io/) 與 [Cheng Lu](https://luchengthu.github.io/) 的回饋。

### 附錄說明與關鍵評測條件

完整的實驗重現指令、提示詞、權重下載（Git LFS）、BibTeX 引用格式與原始資料檔可參閱原文附錄與 [GitHub repo（Trinkle23897/beating-neural-nets）](https://github.com/Trinkle23897/beating-neural-nets)。為便於判讀正文數據，以下摘錄原文附錄 A 中幾項關鍵評測前提：

- **Atari 評測**：57 款遊戲的均值取自 EnvPool PR #462（無 sticky actions、108,000 幀上限）。開發過程中有部分開局曾用於調參，部分策略亦參考了攻略或模擬器內部資訊；若改採「400,000 幀上限 + 25% sticky actions」，《Montezuma's Revenge》灰階策略平均分會降至 **15,973**。
- **Unitree 轉筆評測**：影片中雙方都在相同的 1,024 次掉落測試下比較，365 位元組程式（編碼 8 組 22 關節姿勢，每 120 ms 開環切換一次）通過 **913 次（89.2%）**，而原本以「筆已握在手中」示範訓練的 Unitree 網路通過 **71 次（6.9%）**；改用 17.6 mm 粗筆時，原程式通過 **869 次（84.9%）**，1.3 秒重算的新握姿通過 **923 次（90.1%）**。
- **圍棋 Elo 標定**：作者先用兩檔 Leela Zero 0.17（#43 為 1,418、#57 為 1,837）將 Pachi 500 標定為約 **1,216**、GNU Go 10 約 **1,163**、KataGo S65M 約 **1,612**。定案後 6.3 Astra 選定版直接對戰這兩檔 Leela Zero 各 64 盤，取得 21/64 與 10/64（合計 **1,364 Elo**）；6.2 Astra 選定版為 2/64 與 3/64（合計 **972 Elo**）。
- **CIFAR-100**：體積包含推論所需全部程式與資料（不含 OS 與執行環境）。79.93 MB 版本執行時需計算影像兩兩相似度，完整測試峰值記憶體達 **41.2 GiB**；1.62 MB 版本在 10,000 張測試圖中答對 **7,207 張**。

<div class="sep">· · ·</div>

## 「無神經網路」還是另一種權重壓縮？Heuristic Learning 的真實威力與三個盲點

這篇文章之所以讓人背脊發涼，不在於它「打敗了神經網路」，而在於它點破了一個 AI 開發者平時很少停下來檢查的預設：**人們花龐大推論 Token 讓模型「即時思考每一步」，往往遠不如花一次離線 Token 讓它「把思考過程寫成可執行程式」**。圍棋實驗就是最俐落的對照組：同樣交給 `6.3 Astra`，每手親自下棋對 Pachi 500 勝率只有 18.75%，改成迭代寫出 2,000 行 C++ 引擎後，勝率拉升到 75.0%，而且推論階段零 Token、毫秒級執行。這個經濟學邏輯，對任何正在打造 agent 系統的工程團隊都極具現實意義——許多原本用 LLM 反覆硬扛的決策、排程與資料轉換流程，其實早該沉澱成「寫好並跑過測試的程式碼」。

不過，把這篇文章讀進骨子裡，至少有三個關鍵盲點值得保持清醒：

1. **「無神經網路」其實把參數藏進了經典統計表與外層模型**：ImageNet 策略固然沒有反向傳播與深層網路，但核心仍是 2012 年就已存在的 Fisher vector 加上閉式嶺迴歸，62.18 MiB 檔案裡裝的是從 128 萬張圖統計出的 992 個模式字典與分類權重；圍棋引擎的 34.9 MiB 檔案裡，裝的也是從 3.6 萬盤自我對弈擬合出的棋型權重表。更不用說，背後負責挑演算法、改程式碼、讀分數的「meta-learner」本身，正是一個規模空前的前沿神經網路（`6.3 Astra`）。這證明的是「神經網路能把知識編譯成更輕巧的混合式程式」，而非獨立於神經網路之外的奇蹟。
2. **附錄裡的評測條件落差，暴露了啟發式程式的脆弱面**：在《Montezuma's Revenge》加上 25% 動作黏滯（sticky actions）後，灰階啟發式策略便從 389,348 跌回 15,973，甚至還仰賴開發期參考攻略或模擬器資訊；Unitree 轉筆的 365 位元組神技，其實是在「固定手腕、開環定時切換 8 組姿勢」的設定下擊敗了原本並未訓練過「先接筆」的基線網路。當世界不再是決定性的模擬器，而是充滿遮擋、雜訊與未預料幾何變化的真實物理環境，硬寫規則與離線軌跡擬合究竟能撐住多少分佈偏移，仍遠未被證明。
3. **把「規則數量」當作 AGI 全部，可能低估了非符號表達的價值**：作者主張可把 Heuristic AGI 形式化、避免災難性遺忘並用回歸測試守護每一項修改——這個願景對工程與安全確實誘人。但真實世界的常識、模糊語意與連續感知之所以難寫成 `if-else`，不只是過去「缺少一百萬位工程師」，而是因為高維連續空間中的無數邊界條件一旦拆成離散規則，彼此的耦合與例外爆炸可能會讓測試套件本身變得跟神經網路權重一樣不可讀。

即便如此，這篇文章依然指出了未來幾年極具爆發力的工程方向：**神經網路與程式碼未必是二選一的路線之爭，更可能是「編譯器」與「執行檔」的分工**。在環境可模擬、評分器可自動化的領域（控制、最佳化、格式轉換、垂直視覺任務），讓前沿寫碼代理擔任離線編譯器、產出低延遲且可回歸測試的純程式碼策略，既能砍掉驚人的推論帳單，也把控制權交回團隊手中。真正的問題或許不是「神經網路會不會被淘汰」，而是「在你的系統裡，還有多少其實值得編譯成幾百行程式碼、卻仍在燒昂貴推論 Token 的邏輯」。
