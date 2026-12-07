---
title:  "AI 產業早已走在 RSI 遞迴自我改進的路上"
date:   2026-12-07 10:00:00 +0800
tags: [Tech, AI]

---

我認為 AI 產業已經走在 RSI（Recursive Self-Improvement，遞迴自我改進）上面了。不用等哪天，現在就是。

大家講 RSI，腦中浮現的多半是電影版本：一個 AI 關在機房裡，一晚上改寫自己的程式，隔天醒來變成神。所以討論老是在原地打轉。Musk 說 AI 已經進入遞迴自我改進階段；Altman 說要對它設限；Scale Labs 做了一套 45 個任務的 RSI Bench，結論是還沒到。其實他們可能都對，只是看的東西不一樣。

別只盯著「某一個模型改進自己」，把整個產業當成那個系統來看。AI 幫工程師做 AI，變強的 AI 再幫忙做下一代。這個迴圈早就在轉了，人還在裡面，只是插手的次數越來越少。

## 說真的，從 GPT-3 就開始了

你想想看，工程師開始拿 GPT-3 寫程式的那一刻，AI 就在幫忙做軟體，而 AI 本身就是軟體。最原始的迴圈就在那裡了。

接著 Copilot 住進編輯器，你打字它接下一行。然後 Claude 寫 code 變強，從「幫我補這一行」變成「看懂整包專案，幫我把功能做出來」。再來是 agentic CLI：AI 自己讀檔、改 code、跑測試、看錯誤、再改。你半小時或吃完午餐才回來看一次。

我覺得指數成長的，與其說是跑分，更像是「能放手多久」。GPT-3 時代每一段都要你檢查，Copilot 幾秒鐘插手一次，到了 Claude Code，丟一個任務、泡杯咖啡回來驗收就好。METR 量的就是這件事：AI 能獨立完成的任務換算成人類要花多久，這個長度大約每幾個月就翻倍。

Claude 不算最早做 coding 的模型，但 Anthropic 是最早把強 coding 模型推進 agentic 工程的實驗室之一，這才是真正的轉折點。agent 那套「試、測、看錯誤、修」的循環，跟 AI 研究的「提假設、實作、跑實驗、分析、修正」根本是同一個東西。所以 coding agent 變強，不會只停在下游，它會直接回流到 AI 怎麼被做出來。

## 為什麼 coding 最先爆？

因為寫程式自帶裁判。測試過就是過，編譯器不收就是錯。agent 可以自己撞牆、讀錯誤訊息、自己修，用不著等人打分數。

偏偏 AI 又是 code 做出來的。很會寫 code，就等於很會幫忙做下一代 AI，迴圈就是在這裡扣起來的。

## 我更在意的是：AI 一直往底層鑽

快是一回事，鑽得多深才是更大的事。

最早 AI 寫的是應用層：Python 腳本、網頁、API 串接，網路上範例一大堆的東西。現在已經在寫編譯器、分散式訓練排程、推理引擎、CUDA 和 Triton kernel，完全是另一個等級。

越底層，槓桿越大。app 寫得好，受益的是那個產品；函式庫寫得好，受益的是一大票產品；GPU kernel 寫得快，受益的是所有在上面訓練和推理的模型，包括正在幫忙寫 kernel 的下一代 AI。訓練演算法改好了，下一代模型更聰明又更便宜；晶片設計改好了，未來的算力供給直接變多。

這不是空想。Google DeepMind 在 2025 年發表的 AlphaEvolve，找到的改進用在資料中心排程、TPU 電路設計，還有 AI 訓練用到的運算 kernel 上。等於 AI 回頭幫忙打磨養自己的那套機器。

底層其實還滿適合 AI 的，理由跟 coding 一樣：目標量得出來。有沒有變快、記憶體省多少、數字對不對，profiler 直接告訴你延遲、頻寬、occupancy。人類工程師試十種寫法就累了，agent 可以整晚試幾千種，還不會抱怨 CUDA 的錯誤訊息。

還有一點讓我覺得很有意思。人類工程是按層分工的：前端工程師不懂編譯器，編譯器專家不懂晶片物理，ML 研究者通常也不太懂 GPU 微架構，大家都在自己的格子裡找局部最佳解。一個同時懂模型架構、kernel、編譯器和分散式系統的 AI，可以跨格子去優化。AI 正在從技術堆疊的使用者，變成建造者，搞不好最後變成設計者。

## 這會把 Scaling Curve 本身拗彎

Scaling Law 講的是：多給算力、資料、參數，就換到更多智能。這些都是外面餵進來的。

可是當智能開始改進演算法，曲線本身就變成 AI 推得動的東西了。今天的 AI 寫出明天的演算法，明天的演算法做出下一代 AI。而且演算法的改進可以套用到所有已經裝好的 GPU 上，很多時候比多買 GPU 還划算。

所以我覺得該看的指標正在換。「這個模型多強」是一階問題；「這個模型讓下一代的研發快了多少」是二階問題，RSI 看的是後者。

公道說一句，公開的整體能力指標目前還看不出很明確的全面加速，實驗室內部研發變快，也不會自動等比例變成模型變聰明。

## 訊號越來越多

2026 年底有幾個數字讓我很在意：

- Forecasting Research Institute 2026 年 11 月的 RSI 研究綜述提到，Anthropic 超過 90% 的 codebase 貢獻已經由 AI 撰寫；METR 估計明確定義任務上的進步速度可能已達過去的兩倍，其中約 80% 的加速來自 AI。
- 據報導，Anthropic 在 2026 年 11 月 30 日宣布設 14 天等待期，新一代前沿模型不能馬上拿去開發下一代。

第二件事很說明問題。一個不存在的迴圈，沒人會去設冷靜期。RSI 已經從 AI 安全的思想實驗，變成公司治理要拍板的事。

## 會卡在哪裡？

工廠裡一台機器變快，塞車只會移到下一站。我覺得會移到這幾個地方：

**驗證。** AI 產出 code 和假設的速度遠遠超過任何人檢查的速度。產出十倍、檢查還是一倍，「人在迴圈裡」就會悄悄變成「人在迴圈裡蓋章」。這是我最擔心的一點。

**底層的錯很會躲。** 按鈕歪掉一眼就看到；編譯器或訓練流程裡一個隱密的錯，可能一切看起來都正常，結果卻慢慢偏掉。能 review 這種 code 的人本來就少，AI 寫的量卻一直暴增。效能測試也會騙人，假加速、快取沒清乾淨都有可能。

**量尺。** 系統只能往它量得到的方向改進。量尺稍微歪一點，每一輪都往錯的方向推更遠，分數還很漂亮。

**原子。** 一路往下挖，最後會撞到電力、散熱、晶圓、機台交期。軟體一晚可以改一百次，晶圓廠可不會因為模型很急就瞬間蓋好。這個迴圈有一段，真的是繞經新竹的。

**品味。** code 有對錯，「哪個問題值得做」沒有標準答案。在 AI 能把研究方向挑好之前，方向盤還是在人手上。

## AGI 可能在 RSI 之後才出現

傳統的劇本是先有 AGI，它開始改進自己，然後變成超級智能。我覺得順序是反的。

我們從弱 AI 開始，人就在用它加速 AI 研究。模型越強，AI 做的部分越多，迴圈越收越緊。用不著任何一個模型是完整的通用智能，只要它在 AI 研發的每一塊都夠好用就行了。

所以我們沒有在等 RSI，我們已經在它的早期階段。迴圈還沒自主，回饋也還不夠強到引發智能爆炸，但它從 GPT-3 就一直在轉，而且一直往下鑽。

我現在還想不清楚的是：這條指數會一路衝穿硬體那層，變成 AI 設計晶片、晶片養出更強的 AI？還是會在某一層卡住喘一陣子？如果會卡，我賭卡在原子，不會卡在 code。

---

**資料來源與延伸閱讀**

- Recursive self-improvement（Wikipedia）：https://en.wikipedia.org/wiki/Recursive_self-improvement
- METR：Measuring AI Ability to Complete Long Tasks：https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/
- Google DeepMind：AlphaEvolve：https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/
- Forecasting Research Institute：https://forecastingresearch.org/
- I. J. Good，"Speculations Concerning the First Ultraintelligent Machine"（1965）
- 相關報導：Reuters（Anthropic 14 天等待期）、TokenPost（Musk 談 RSI）、Crypto Briefing（Altman 呼籲設限）、AIwire（Scale Labs RSI Bench）

---

## SEO 設定

| 欄位 | 內容 |
| --- | --- |
| 標題 | AI 產業早已走在 RSI 遞迴自我改進的路上 |
| Meta description | 遞迴自我改進不是未來的事。從 GPT-3、Copilot 到 agentic CLI，AI 一直在幫忙做 AI，現在更往 kernel 和晶片底層鑽。 |
| Slug | ai-industry-recursive-self-improvement |
| 核心關鍵字 | 遞迴自我改進、RSI、AI 改進 AI、智能爆炸 |
| 內部連結 | Orca ADE 文章，錨文字「平行 AI agent」 |
