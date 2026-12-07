---
title:  "Orca ADE 評測：信任真的是基礎設施嗎？"
date:   2026-12-06 11:00:00 +0800
tags: [Tech, AI]
---


Orca 在講大量平行 AI，重點就兩個字：信任。而且他們對信任的說法聽起來很棒：信任不靠心態，要靠基礎設施。每個 agent 一個 git worktree，codebase 裡不要有 bad code，再讓 agent 互相審查，AI 就會照著好 pattern 寫出 good code。

這個原則我其實同意，我不同意的是 Orca 本身。

如果這套方法真的有效，Orca 自己的 codebase 應該就是最好的證明，因為 Orca 團隊就是用 Orca 在開發 Orca。那就去看看他們的 repo 吧，你會看到的東西剛好跟信任相反。

## 先講 Orca 是什麼

Orca ADE 是 Stably AI（YC W22）做的免費開源「Agent 開發環境」，MIT 授權。你接上自己的 Claude Code、Codex、Gemini 之類的 agent，Orca 幫每個任務開一個獨立的 git worktree，讓 agent 不會互相蓋檔。它有協調者 agent 負責派工給執行 agent，有 diff 行內留言、手機 app、SSH 連遠端。功能說真的不錯。

你可能聽過「創辦人一個人駕馭 400 個 agent」這個標題。共同創辦人梁津晶在 2026 年 8 月的訪談裡講的其實是：她累積了 400 多個 worktree，其中約 200 個跑定期自動化流程，並沒有同時盯著 400 個 agent。她給新手的建議也很保守：先用兩三個 agent 做彼此獨立的小任務。這很合理，但標題賣的是一個大很多的東西。

## 然後去看他們的 repo

2026 年 8 月，第三方統計顯示 Orca 有 1,769 筆未解決 issue、1,719 筆已關閉，1,906 筆未合併 PR，據說每天發版超過 6 次。未解決的比關掉的還多，新功能進來的速度比修 bug 快。

到了 12 月初，Reddit 上一篇高讚批評文算出約 27,000 個 commit、約 6,000 筆未解決 issue、超過 4,100 筆沒人審的 PR，issue 和 PR 共用的編號衝過 57,000。大家把這叫做 agent-led sprawl：agent 加 code 的速度超過人能理解和維護的速度。幾千筆沒人審的 PR，代表本來要建立信任的審查那一環，已經完全跟不上了。

我最喜歡的一個細節：有人發現某個 issue 的署名是「透過 Orca bot 回報」。一個 agent 對一個主要由 agent 寫出來的 agent 調度器提 bug。Hacker News 上也有人直接說 Orca 是「功能塞太多的 slopshow」。

好，公道一點，光看 issue 數量說明不了太多，熱門專案本來就會被重複回報和功能請求淹沒，也還沒有人真的審過 Orca 的原始碼。所以來看 bug 本身是什麼。問題就在這裡，因為它們剛好都出在 Orca 在賣的那一塊：調度。

## 它把使用者一整晚的成果刪了

Issue #56504，2026 年 12 月 4 日。使用者讓 agent 跑一整晚，早上回來 Orca 開著、worktree 都在，還有一份夜間工作摘要和一則更新通知。按下更新，Orca 重啟，所有 worktree 都不見了：12 個是 Orca 建的，另外主 clone 和協調器的 worktree 是使用者自己手動建的。

原因是 Orca 每次啟動後幾分鐘會自動清理工作區，連更新後的重啟也會觸發。同一位使用者幾天前就遇過一次，他先怪 Claude，結果是 Claude 查出兇手是 Orca。留言一句話講到重點：這個清理邏輯假設 Orca 是系統上唯一在動這些檔案的工具。

想想看，一個跟你說「放心讓 agent 跑整晚」的工具，把那一整晚的成果清掉了，原因是一個沒人檢查過的假設。這就是「心態上的信任」寫成程式的樣子。

## 使用者根本不敢放手

#43428 裡，使用者說 /goal 功能會洗版聊天，最後還把他設好的目標刪掉。他的意思大概是：目標功能會自己關掉，所以我不敢把 agent 丟著不管。一個賣點是「放手讓 AI 跑」的產品，聽到這種回饋真的很傷。

還有 #49802，一位開發者用 Orca bot 跑了一整天的發版工作，寫了很長的實戰報告。一個工作 agent 遇到暫時性的網路錯誤，卡了大約 15 小時沒有自己恢復。Codex 額度用完，bot 的工作 agent 全掛，Orca 也不會自動換別的 agent。存在 bot MEMORY.md 裡的規則被當成參考筆記，長對話裡守不住。最後要使用者明確叫 bot 改用 Claude Code 自己的子 agent，工作才繼續動。作者的結論是 Orca 乾脆直接用各 agent 原生的平行能力，別什麼都繞去它自己的 worker。在最需要它的時候，那層調度反而變成瓶頸。

## 調度層的 bug 一個接一個

隨便挑幾個。這些是個別回報，有些已經修了，但你看它們集中在哪裡：

- #8984：agent 執行失敗，任務上卻看不出失敗，開發者是翻 SQLite 資料庫才發現工作不見。
- #22156、#16377、#43618：agent 做完了，「完成」訊號卻遺失、被誤判成失敗，或被當成未知任務拒收。
- #25607：協調者中途更正指令，忙碌中的 worker 沒收到，照舊指令回報完成。
- #10666：派工時誤按了信任確認，該送的任務卻沒送到。
- #24447：協調者直接把文字塞進終端機的輸入流來傳訊息，會打斷你打字，還幫你按 Enter 送出打到一半的指令。
- #7017：48GB 的 M4 MacBook 跑 6 個 agent，app 記憶體衝到 140GB 直接當機。#29899、#16038、#19831、#45761 也都是記憶體成長、凍結，還有跑約 44 小時後被系統砍掉。
- #17917：直接用 GPT 傳 hello 約 7 秒，透過 Orca 要 30 秒以上，畫面一直顯示 working，最後以「不打算處理」關掉。
- #54326：發版打包時剪掉一個載入檔案，語音聽寫整個壞掉。

最可怕的是失敗被藏起來。卡住的任務你看得到；失敗卻顯示正常，或做錯了卻標成「完成」，會直接從審查旁邊溜過去。一個不能可靠告訴你「哪裡失敗了」的調度器，沒有消除不確定性，只是把它藏到儀表板後面。而且這些都跟 AI 聰不聰明無關，就是很老派的狀態管理和分散式系統問題。

## 預設值直接跳過信任

Orca 預設用「Yolo 模式」啟動 agent：Claude Code 加 --dangerously-skip-permissions，Codex 加 --dangerously-bypass-approvals-and-sandbox。他們的理由是每個 agent 都在自己的 worktree 裡，改壞了丟掉就好。

但 worktree 算不上沙盒，它隔開的是檔案版本，執行環境並沒有隔開。agent 還是用你的身分在跑，碰得到你的 SSH key、雲端 token、.env 檔、網路，還有機器上其他所有 repo。Anthropic 自己的文件也說，跳過權限只該在容器或虛擬機裡用，worktree 兩者都不是。

一位日本使用者寫的第一天心得也踩到同樣的坑，另外還發現 worktree 是從 origin/main 開的而非本地分支，Orca 也往 Claude Code 設定檔塞了 13 個 hooks。如果信任是基礎設施，安全的設定就該是預設值。跳過權限，等於直接跳過信任這個問題。

## Worktree 只是把衝突延到合併那天

worktree 有一件事做得很好：兩個 agent 不會蓋到同一個檔案。不過這是 git 本來就有的功能，Orca 包得順手而已。

worktree 擋不住的是：兩個 agent 各自改了同一份資料契約、改了同一個介面的名字、各寫一份同樣功能的 helper。每條分支自己的測試都過，合併時一起爆炸。有人形容這是把地雷分裝進不同 worktree，等合併那天一次引爆。IdeaToMVP 整理三份 2026 年研究的文章說，27.67% 的 agent PR 會遇到文字層面的合併衝突，混用不同 agent 大概還會翻倍。

審查工作也沒有消失，只是搬到你身上。如果每個 PR 要花 30 分鐘驗證，十個平行 agent 一次就丟給你五小時的 review。AI 的 code 又常常看起來合理但其實錯了：測試全綠、lint 全過，卻偷偷改壞一條業務規則，或測試只對假資料有效。

## 關於「好 code 就會生出好 code」

這部分我是相信的。agent 會模仿它看到的東西：codebase 乾淨，上下文裡就是好範例，寫出來的 code 更好，codebase 更乾淨；codebase 很亂，上下文被污染，就生出更多爛 code。agent 開越多，你所在的那個循環就轉越快。

但這是傾向，給不了保證。有人回報 Claude 好幾週無視 CLAUDE.md。一個對照實驗發現，比較乾淨的 code 並沒有改變任務成敗，只是 token 少用約 8%、重複讀檔少 34%。agent 互審也救不了：模型共用相似的訓練資料和盲點，三個 agent 讀到一個有問題的驗證寫法，可能三個都照抄。大家意見一致，不代表就是對的。而當一個 agent 是為了通過另一個 agent 的審查在寫 code，code 會越來越像審查者在檢查的樣子，離你真正需要的東西越來越遠。

所以乾淨的 codebase 要有東西一直把它維持乾淨，才算得上基礎設施：lint、型別檢查、架構測試、agent 改不到的 CI。而 Orca 自己的待辦量說明，沒有東西在幫 Orca 做這件事。

## 所以到底是基礎設施，還是心態？

我的論點就四步。Orca 說信任來自隔離、乾淨的 code 和 agent 互審。Orca 就是這樣開發的。Orca 的 repo 待辦越積越多，調度層有 bug，失敗會被藏起來，預設還跳過權限。所以這套東西沒有產生信任，它讓一切看起來井然有序，把最難的部分，也就是證明合併後的結果真的正確，丟回給你。

一排整齊的 worktree 加一整片綠燈，讓你覺得可以放心把 code 交給十個 agent。這種感覺，正好就是 Orca 說要取代的「心態上的信任」。看得到活動，不等於看得到正確性；標成完成，不等於驗證過；少監督，也不等於更可靠。

Orca 沒用嗎？也不是。worktree 隔離是真的，遠端監控很方便，免費又能沿用自己的訂閱。它是一個很年輕、跑很快的產品，修 bug 也快，像 v1.4.219 就修了完成訊號遺失的問題。Orca 解決了「怎麼一次開很多 agent」，「怎麼放心地一次開很多 agent」還沒解決。

如果 Orca 真的想證明大量平行 AI 開發行得通，我很想看他們公開自己 repo 的真實數字：回歸率、經驗證的任務完成率、既有功能穩不穩定。agent 數量、commit 數、GitHub 星數就免了。

## 如果你還是想用

我會把 Orca 當成一個方便開兩三個 agent 的啟動器，就這樣。關掉 Yolo 預設，或把 agent 放進容器裡跑。自己手動建的 worktree 放在 Orca 工作區外面，更新前先 push。別相信「完成」，自己看 diff、自己跑測試。先想好額度用完要換哪個 agent，因為 Orca 不會幫你換。重要的規則寫進 lint 和 CI，放在 agent 碰不到的地方。

---

**資料來源**

- Orca GitHub：https://github.com/stablyai/orca
- 文中引用的 issue：#56504、#43428、#49802、#8984、#22156、#16377、#43618、#25607、#10666、#24447、#7017、#29899、#16038、#19831、#45761、#17917、#54326，見 https://github.com/stablyai/orca/issues
- When 400 AI Agents Need One Human（Yuzheng Sun）：https://yuzheng.substack.com/p/when-twenty-ai-agents-need-one-human
- 第一天的三個陷阱（日文，note）：https://note.com/nice_moraea8655/n/n1e0408aadca3?hl=en
- Two Ways to Fan Out Five Coding Agents（IdeaToMVP）：https://ideatomvp.ai/en/blog/parallel-coding-agents-merge-conflict-rate-founders-2026
- Issues and Feedbacks（zread.ai）：https://zread.ai/stablyai/orca/6-issues-and-feedbacks
- Hacker News：https://news.ycombinator.com/item?id=50236557 ；https://news.ycombinator.com/item?id=49614141
- 程式整潔度對照實驗（arXiv 2605.20049）：https://arxiv.org/pdf/2605.20049
- Claude Code 安全文件：https://docs.anthropic.com/en/docs/claude-code/security

issue 是使用者回報，沒有經過獨立重現，部分已經修正；repo 的數字來自不同日期，每天都在變。

---

## SEO 設定

| 欄位 | 內容 |
| --- | --- |
| 標題 | Orca ADE 評測：信任真的是基礎設施嗎？ |
| Meta description | Orca ADE 說平行 AI 的信任來自基礎設施，但它自己的 repo 卻有工作被清掉、失敗被藏起來和 Yolo 預設權限，文末附上使用建議。 |
| Slug | orca-ade-trust-infrastructure |
| 核心關鍵字 | Orca ADE、Orca ADE 評測、平行 AI agent、git worktree |
| 內部連結 | RSI 文章，錨文字「遞迴自我改進」 |
