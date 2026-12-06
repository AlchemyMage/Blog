---
title:  "Orca ADE 評測：信任真的是基礎設施嗎？"
date:   2026-12-06 11:00:00 +0800
tags: [Tech, AI]

---

# Orca ADE 評測：信任真的是基礎設施嗎？

**快速回答：** Orca 主張大量平行 AI 的關鍵在信任，而信任要靠基礎設施，不靠心態：codebase 裡沒有 bad code，AI 就會照著好 pattern 寫出 good code。照這個說法，用 Orca 開發 Orca 的 codebase 應該是最好的證明。實際上 Orca 自己的 issue 區滿是工作被清掉、失敗被隱藏、記憶體爆量和危險的預設權限。Orca 把問題隔開、藏在儀表板後面，反而成了它說要取代的「心態上的信任」。

Orca 是一套開源的 Agent 開發環境（Agent Development Environment，ADE），用來同時跑很多個寫程式的 AI agent，共同創辦人常被形容為「一個人駕馭 400 個 agent」。這篇整理 Orca 的主張、「400 個 agent」的真正意思、Orca 自己 GitHub issue 裡的證據，以及真正的 AI 信任基礎設施需要哪些東西。

## 目錄

1. Orca ADE 是什麼？
2. Orca 說的「信任是基礎設施」是什麼意思？
3. 「400 個 agent」實際上指什麼？
4. Orca 自己的 codebase 通過自己的考驗了嗎？
5. 把 Orca 的 agent 放著跑會發生什麼事？
6. Orca 的核心調度出了哪些 bug？
7. Orca 的預設權限安全嗎？
8. Git worktree 隔離能讓平行 agent 值得信任嗎？
9. Codebase 乾淨，AI 就會寫出好 code 嗎？
10. Orca 的信任是基礎設施，還是心態？
11. 真正的信任基礎設施需要什麼？
12. 開發者還批評 Orca 哪些地方？
13. 現在該怎麼用 Orca？
14. 常見問題

---

## Orca ADE 是什麼？

Orca ADE 是 Stably AI（YC W22）推出的免費開源工具，採 MIT 授權，讓一個人同時監督多個寫程式的 agent，每個 agent 在自己的 git worktree 裡工作。

傳統 IDE 圍繞「一個人打字寫 code」設計，ADE 則圍繞「一個人帶好幾個 agent」設計，人從寫程式的人變成帶隊的人。Orca 不賣模型也不賣 token，用的是你自己的訂閱或 API key，支援 macOS、Windows、Linux，也能部署到遠端，從瀏覽器或手機操作。

| 功能 | 做什麼 |
| --- | --- |
| 每個任務一個 worktree | 每個 agent 在自己的目錄和分支改檔案，彼此不會蓋掉對方的檔案 |
| 自帶 agent | 可跑 Claude Code、Codex、Gemini、Grok、Cursor CLI、OpenCode、Hermes 等 |
| Design Mode | 點選網頁上的 UI 元素，把 HTML、CSS 和截圖送進 agent 的 prompt |
| Diff 行內留言 | 在 diff 任一行寫評語，丟回給 agent 修改 |
| 編排調度 | 由協調者 agent 派任務給執行 agent，並設定需要人決定的關卡 |
| 遠端與手機 | 透過 SSH 連遠端伺服器，用手機審核 |

Orca 團隊之前做過婚禮與活動直播，後來做 AI 測試，做測試時累積的 session 管理技術成了 Orca 的基礎。

## Orca 說的「信任是基礎設施」是什麼意思？

Orca 的論點是：平行 AI 開發的關鍵在信任，而信任要由基礎設施建立，不能靠開發者覺得「應該沒問題」。

照 Orca 與支持者的說法，這套基礎設施有三個部分（這裡是整理它的產品理念，並非 Orca 的原話）：

1. **隔離**：每個 agent 在自己的 git worktree 工作，不會互相蓋檔。
2. **乾淨的 codebase**：codebase 裡沒有 bad code，agent 就會模仿看到的好 pattern，寫出好 code。
3. **agent 互相檢查**：協調者與審查 agent 檢查執行 agent 的產出，人只在決策關卡出手。

這個原則本身合理，問題在 Orca 有沒有做到。而且這個說法可以檢驗：Orca 團隊用 Orca 開發 Orca，它自己的 repo 就是最直接的考場。

## 「400 個 agent」實際上指什麼？

「400」指的是共同創辦人兼 CEO 梁津晶（Jinjing Liang）的工作環境，裡面累積了 400 多個 worktree，其中約 200 個用在定期執行的自動化流程，她並沒有同時盯著 400 個 agent 在跑。

梁津晶曾是 Google Chrome 資深工程師，Cornell 校友，另一位共同創辦人是 Neil Parker。她在 2026 年 8 月的訪談中描述自己的工作方式：

1. 平行 agent 讓人的注意力變成稀缺資源。
2. 二十張 Linear ticket 變成二十條平行工作線，進度寫回 ticket。
3. 每個流程先講好什麼時候叫人：什麼觸發開始、怎樣算完成、遇到什麼要停。
4. 需要人決定時，agent 交出看得懂的東西，例如一頁 HTML 攤開選項和未解問題。
5. 需要多輪人工回饋的任務，快的模型有時反而划算，因為能更快拿到被接受的結果。

她給新手的建議很保守：先用 2 到 3 個 agent 做彼此獨立的小任務。app 免費，但同時跑三個 agent，token 用量大約也是三倍。「400 個 agent」的標題比她實際描述的做法誇張很多。

## Orca 自己的 codebase 通過自己的考驗了嗎？

如果 Orca 的方法有效，它的 repo 應該看得到低回歸率、一致的架構、可預期的資源用量和越來越少的待辦。公開數據顯示的是待辦增加的速度比修復快。

| 時間點 | 數據 |
| --- | --- |
| 2026 年 8 月（第三方統計） | 未解決 issue 1,769 筆、已關閉 1,719 筆；未合併 PR 1,906 筆；據報每天發版超過 6 次 |
| 2026 年 12 月初（Reddit 貼文） | 約 27,000 個 commit、約 6,000 筆未解決 issue、超過 4,100 筆未審 PR |
| 2026 年 12 月初（issue 區） | issue 與 PR 共用的編號已超過 57,000 |

8 月時未解決的 issue 已經比關掉的多，代表新功能進來的速度比修 bug 快。12 月 Reddit 上一篇高讚批評文講得很直接：Orca 號稱能管好大量平行 agent 又維持高品質 codebase，但它自己的 repo 一天更新好幾次、功能一直膨脹，修一個 bug 常常冒出新的。留言把這叫做 agent-led sprawl：agent 加 code 的速度超過人能理解和維護的速度。幾千筆沒人審的 PR，代表本來要建立信任的「審查」那一環根本跟不上。

12 月 4、5 日兩天也一直有新 bug，從 Gmail 搜尋結果日期沒有年份，到中文 HTML 檔名讓聊天內預覽打不開都有。有分析注意到某個 issue 的署名是「透過 Orca bot 回報」：agent 對一個主要由 agent 寫出來的 agent 調度器提 bug。

Hacker News 上有人說 Orca 是「功能塞太多的 slopshow」，也有人說找不到 diff 檢視在哪裡。用 AI 生功能很便宜，架構一致和好不好用卻還是很貴。

公道地說，有 bug 不代表 Orca 的理念錯了。熱門開源專案本來就會收到大量回報、重複 issue 和功能請求，issue 數量也證明不了 bug 是 AI 造成的，我也沒找到有人系統性審過 Orca 原始碼。但調度層的 bug 值得特別看，因為可靠的調度正是 Orca 在賣的東西。下面兩節就是這些 bug。

## 把 Orca 的 agent 放著跑會發生什麼事？

Orca 的賣點是讓你放手讓 agent 自己跑，但它自己的 issue 裡有工作被清掉、目標被刪除、agent 卡住好幾個小時的回報。

**更新後所有 worktree 被清掉（#56504，2026 年 12 月 4 日）。** 使用者讓 agent 跑一整晚，早上回來時 Orca 開著、worktree 都在，還有一份夜間工作摘要和一則更新通知。更新重啟之後東西全沒了：12 個是 Orca 建的，另外主 clone 和協調器的 worktree 是使用者自己手動建、Orca 只是看得到。原因是 Orca 每次啟動後幾分鐘會自動清理工作區，更新後的重啟也會觸發。同一位使用者幾天前就遇過一次，自己手動建、在 Orca 外面用的 worktree 突然不見，他先怪 Claude，結果是 Claude 查出是 Orca 刪的。留言一句話點出問題：這個清理邏輯假設 Orca 是系統上唯一在動這些檔案的工具，這個假設不安全。

**使用者不敢放手（#43428，2026 年 11 月）。** 一個從 Discord 轉過來的 bug 說 /goal 功能會洗版聊天，試幾次後還把設好的目標刪掉。使用者直說，因為目標功能會自己關掉，他不敢把 agent 丟著不管。

**發版衝刺時 Orca 反而礙事（#49802）。** 一位開發者用 Orca bot 跑一整天的發版工作，寫了完整的實戰報告，結論是 Orca 好幾個行為拖慢進度，讓他懷疑 Orca 適不適合這種用途：

| 問題 | 結果 |
| --- | --- |
| 工作 agent 遇到暫時性網路錯誤 | 卡了約 15 小時，沒有自動恢復 |
| Codex 額度用完 | bot 的工作 agent 全部不能用，Orca 不會自動換別的 agent |
| 存在 bot MEMORY.md 的規則 | 被當成參考筆記，沒有當成指令注入，長對話裡守不住 |
| 所有工作 agent 都沒額度 | 要使用者明確叫 bot 改用 Claude Code 子 agent，工作才繼續 |

作者建議 Orca 直接用各 agent 原生的平行能力，別什麼都繞去 Orca 自己的 worker。關鍵時刻，Orca 加的那層調度反而變成瓶頸。

## Orca 的核心調度出了哪些 bug？

回報的 bug 集中在調度器本來就該負責的地方：狀態一致、失敗回報、資源管理和權限邊界。這些是工程問題，怪不到模型頭上。

以下是個別使用者的回報，看得出問題真的發生過，看不出多少人遇到，部分已在後續版本修正。

| 類別 | 回報內容 | Issue |
| --- | --- | --- |
| 失敗被隱藏 | agent 執行失敗，失敗狀態卻沒傳到任務上，開發者翻 SQLite 資料庫才發現工作不見 | #8984 |
| 失敗被隱藏 | app 短暫斷線時 worker_done 訊息遺失，任務永遠卡在進行中 | #22156 |
| 失敗被隱藏 | 1.4.188 把已完成的 agent 誤判成卡住並標記失敗，再拒收它的完成回報；1.4.184 正常 | #16377 |
| 失敗被隱藏 | 1.4.261 在遠端伺服器上把完成訊號當成未知任務拒收 | #43618 |
| 指令 | 協調者中途更正指令，忙碌中的 worker 可能沒收到，照舊指令回報完成 | #25607 |
| 派工 | 派工時誤按了信任確認，該送的任務卻沒送到 | #10666 |
| 派工 | 協調者直接把文字塞進終端機輸入流（PTY）傳訊息，會打斷開發者打字，還幫你按 Enter 送出打到一半的指令 | #24447 |
| 派工 | 子 agent 啟動超過約 4.5 秒的輪詢限制就被丟包，留下空的終端機 | |
| 憑證 | agent 設定被改動、憑證處理方式引發疑慮 | #9963 |
| 程序管理 | 關掉 app 後背景程序又自己跑起來 | #18111 |
| 記憶體 | 48GB 的 M4 筆電跑 6 個 agent 就當機，app 記憶體衝到 140GB（已關閉） | #7017 |
| 記憶體 | 平行跑 agent 時記憶體成長、UI 凍結、崩潰 | #29899、#16038 |
| 記憶體 | Linux 跑約 44 小時後因記憶體不足被系統砍掉；Mac 上 v1.4.264 越用越肥，重開才釋放 | #19831、#45761 |
| 效能 | 輸入嚴重延遲 | #6795 |
| 效能 | 直接用 GPT 傳 hello 約 7 秒，透過 Orca 要 30 秒以上，一直顯示 working；以「不打算處理」關閉 | #17917 |
| 穩定性 | 多個 agent 輸出很長的測試結果時，runtime 進入當機循環 | #18839 |
| 發版品質 | 發版打包剪掉一個載入檔案，原生模組載不起來，語音聽寫整個壞掉 | #54326 |
| 平台 | SSH 連 Linux HPC 伺服器不斷斷線重連；Windows 的 file watcher 子程序原生崩潰 | #37538、#51864 |

另外還有沒附 issue 編號的回報：韓文輸入法從 2026 年 7 月起壞掉沒修（Enter 失效、字被吃掉）、Windows 終端機在大量輸出時捲動被鎖住、官方支援的 Hermes agent 會讓 Orca 的 gateway 崩潰、快取的 bot 項目重開後一片空白、鍵盤焦點被背景瀏覽器搶走。

最嚴重的是失敗被隱藏。卡住的任務看得到；失敗卻顯示正常，或做錯了卻顯示「完成」，很容易在審查時溜過去。一個不能可靠回報失敗的調度器，沒有消除不確定性，只是把不確定性藏到抽象層後面。儀表板顯示「完成」，要能對應到可以獨立驗證的結果才有意義。這是分散式系統和狀態管理的問題，跟 AI 聰不聰明無關。

Orca 修得很快，v1.4.219 就補上 worker_done 重試，也修了卡住的 worker 無法放棄的問題，但每次發版後還是有新回報。

## Orca 的預設權限安全嗎？

不安全。Orca 預設用「Yolo 模式」啟動支援的 agent，自動加上跳過權限確認的參數：Claude Code 是 --dangerously-skip-permissions，Codex 是 --dangerously-bypass-approvals-and-sandbox。

Orca 的理由是每個 agent 都在自己的 worktree 裡，改壞了丟掉就好。但 worktree 隔開的是檔案版本，執行環境並沒有隔開。agent 還是用你的使用者身分在跑，碰得到 SSH key、雲端 token、.env 檔、網路，以及機器上其他所有 repo。Anthropic 的 Claude Code 文件建議，跳過權限的模式只該在容器或虛擬機裡用，worktree 兩者都算不上。

一位日本使用者寫的 v1.4.217 第一天心得也碰到同樣的預設，另外還有兩個坑：worktree 是從 origin/main 開的，並非本地版本；Orca 在 Claude Code 設定檔裡加了 13 個 hooks。最危險的設定是預設值，使用者得自己手動關掉。

一個主張「信任是基礎設施」的工具，應該把安全的設定當成預設。跳過權限確認，等於跳過信任這個問題。

## Git worktree 隔離能讓平行 agent 值得信任嗎？

不能。worktree 能避免 agent 互相蓋檔，擋不住 agent 做出互相衝突的決定，只是把衝突延到合併時才爆。

| 問題 | worktree 能解決嗎？ |
| --- | --- |
| 兩個 agent 同時改同一個檔案而蓋掉 | 能，但這是 git 本來就有的功能，Orca 包得順手 |
| 兩個 agent 各自改了共用的資料契約 | 不能 |
| 兩個 agent 各自改了同一個介面的名稱或參數 | 不能 |
| 兩個 agent 各寫一份同樣功能的 helper | 不能 |
| agent 讀到機密或動到其他 repo | 不能，worktree 並非沙盒 |
| 知道哪個 agent 真的做完 | 不能，見上面失敗被隱藏的 bug |
| 審查並合併十條分支 | 不能，這還是人的工作 |

每條分支各自通過測試，合併後還是可能把系統弄壞。批評者形容這是把地雷分裝進不同 worktree，等合併時一次引爆。IdeaToMVP 一篇整理三份 2026 年研究的文章指出，27.67% 的 agent PR 會遇到文字層面的合併衝突，混用不同 agent 的衝突率大約是單一 agent 的兩倍。

審查工作也只是換了地方。Simon Willison 等人指出，同時開五個 agent，開發者就變成忙著派工和審查的調度員。如果每個 PR 要人花 30 分鐘驗證，十個平行 agent 一次就丟來五小時的審查量。AI 的 code 常常看起來合理但邏輯錯誤：測試全綠、lint 全過，卻偷偷改壞了隱性的業務規則，或寫出只對假資料（mock）有效的測試。瓶頸從寫程式移到了驗證。

Orca 的每個功能，都需要對應的工程基礎設施才能產生信任：

| 調度功能 | 需要的基礎設施 |
| --- | --- |
| 平行 agent | 可驗證的任務拆分 |
| Git worktree | 強制的架構邊界與真正的沙盒 |
| Diff 審查 | 語意層級的回歸測試 |
| agent 互相同意 | 可執行的規格 |
| 任務儀表板 | 可靠的狀態機 |
| agent 權限 | 最小權限 |
| 自動重試 | 有上限的重試與斷路器 |
| agent 的完成回報 | 獨立驗證 |

## Codebase 乾淨，AI 就會寫出好 code 嗎？

有幫助，而 bad code 會讓情況更糟，平行 agent 會把兩邊的循環都加速。但光有好範例，agent 還是不可靠，規則需要 agent 繞不過去的強制機制。

agent 會把現有的 code 當成上下文裡的範例，於是形成循環：

- **健康的循環：** 好的 codebase → 上下文裡是好範例 → AI 寫出更好的 code → codebase 更穩。
- **惡性循環：** 爛的 codebase → 上下文被污染 → 更多爛 code → 技術債變多 → 上下文更髒。

agent 開越多，你所在的那個循環轉越快。codebase 不健康時，加 agent 等於放大技術債。刪掉 bad code，是在改善之後每個 agent 讀到的上下文。開發者的經驗也一樣：有團隊發現最常被改的 controller 如果寫得爛，之後每個新的 controller 都跟著爛，規則檔寫什麼都沒用。

但這個循環只能提高機率。有開發者回報 Claude 好幾週無視 CLAUDE.md 的規範，GitHub 上也有 issue 說約一半的 session 沒照 CLAUDE.md 做。研究顯示效果存在，但有限：

| 研究 | 發現 |
| --- | --- |
| 程式整潔度對照實驗（arXiv 2605.20049，6 組最小差異配對、33 個任務） | 較乾淨的 code 沒有改變任務成敗，但減少消耗：token 少約 8%，重複讀檔少 34%。長期效果未知。 |
| Evaluating AGENTS.md（ETH Zurich，ICLR 2026） | context file 讓推論成本增加超過 20%。LLM 自動生成的版本多半降低成功率，人寫的稍有幫助。 |
| AI 生成程式碼的壞味道（arXiv 2605.02741） | 總行數與架構壞味道高度相關（ρ = 0.94），寫更細的 prompt 沒有統計上的效果。 |

agent 互相檢查也補不了這個缺口。不同模型共用相似的訓練資料、推理偏誤和同一份 repo 上下文，錯誤並不獨立。三個 agent 讀到一個有缺陷的驗證寫法，可能三個都照抄，它們意見一致只代表那個 pattern 很強，證明不了它正確。批評者還提到「審查引發的規格侵蝕」：一個 agent 為了通過另一個 agent 的審查，code 越來越符合審查者檢查的表面規範，離真正的業務需求卻越來越遠。

正確性要拿獨立於 agent 意見之外的規格、不變量、測試和架構規則來檢查。Orca 的論點和 Orca 的實際做法就在這裡分開：乾淨的 codebase 要有東西持續把它維持乾淨，才算基礎設施，而 Orca 自己的待辦量顯示，它的 codebase 沒有被這樣維持。

## Orca 的信任是基礎設施，還是心態？

公開證據指向心態。整齊的 worktree 和一排綠燈的儀表板，讓開發者覺得可以放心把 code 同時交給十個 agent，這種感覺正是 Orca 說要取代的「心態上的信任」。

論證分四步：

1. Orca 說信任要靠基礎設施：隔離、乾淨的 code、agent 互審。
2. Orca 就是用這套方法開發的。
3. 它的 repo 待辦越積越多，調度層有 bug，失敗會被隱藏，預設還跳過權限確認。
4. 所以這套基礎設施沒有產生信任，它讓進度看起來井然有序，把最難的部分，也就是證明合併後的結果正確，丟回給開發者。

worktree 被清掉的 bug（#56504）就是這種心態寫成程式的樣子。一個要你放心讓 agent 跑整晚的工具，把那一整晚的成果刪了，因為它的清理邏輯假設機器上沒有別人會動那些資料夾。這個假設沒人檢查過，Orca 就這麼相信了。

精緻的調度介面很容易讓人搞混：

- 看得到活動，誤以為看得到正確性；
- 任務標成完成，誤以為結果驗證過；
- agent 各自獨立工作，誤以為架構也各自獨立；
- 產 code 的速度，誤以為是工程產能；
- 少監督，誤以為更可靠；
- 跳過權限，誤以為是真的信任。

公道的反方意見是：Orca 是一個還很年輕、跑很快的產品，issue 數量會誇大品質問題，團隊修 bug 也很快。不過批評本身的邏輯依然成立：一個宣稱能讓平行 agent 值得信任的工具，應該先在自己的 codebase 上做到，而它現在做不到。Orca 解決了「怎麼同時開很多 agent」，「怎麼放心地同時開很多 agent」還沒解決。調度層如果不強制正確性，就只是把信任問題搬到另一層抽象後面。

## 真正的信任基礎設施需要什麼？

需要由機器強制執行的保證，讓開發者用不著去信任任何單一 agent。

| 需求 | 對 agent 的意義 |
| --- | --- |
| 架構不變量 | agent 無法偷偷違反的規則，用 lint、型別、架構測試檢查 |
| 可執行的規格 | 不必問 LLM 就能驗證的需求 |
| 確定性的品質關卡 | 不靠模型主觀判斷，而且 agent 改不到的檢查 |
| 上下文衛生 | 持續清掉死 code、重複 code 和會誤導的寫法 |
| 語意隔離 | 每個任務有明確契約，依賴受控 |
| 可靠的狀態 | 任務狀態正確、寫入是原子的、失敗一定浮上來 |
| 資源控管 | 每個 agent 有 CPU、記憶體、token、時間預算 |
| 最小權限 | 用沙盒或容器，不靠跳過權限 |
| 獨立驗證 | agent 永遠不能是自己產出的唯一裁判 |
| 可復原 | 每個失敗都看得到、能回復、能恢復 |

Kubernetes、Temporal 這類成熟系統，把資源限制、失敗偵測、狀態保存、取消和復原都當成核心功能。Google SRE 的做法與 DORA 指標，也提供了現成的衡量方式。

如果 Orca 想證明大量平行 AI 開發可以長久，可以公開自己開發過程的工程指標：

| 虛榮指標 | 有意義的指標 |
| --- | --- |
| 同時跑幾個 agent | 經驗證的任務完成率 |
| 產生幾個 commit | 扣掉缺陷後的開發速度 |
| 合併幾個 PR | 回歸率 |
| 寫了幾行 code | 可維護性與複雜度 |
| 上線幾個功能 | 既有功能的可靠度 |
| 人工介入變少 | 獨立驗證的覆蓋率 |
| 開發速度 | 長期維護成本 |
| GitHub 星數 | 正式環境穩定度 |

挑這類工具時，可以先問三個問題：

1. 把 app 關掉再打開，進行中的任務還在嗎？
2. 某個 agent 掛了，我多久會知道？
3. 它說「完成」的時候，有什麼東西可以證明？

## 開發者還批評 Orca 哪些地方？

除了 bug，開發者也嫌 Orca 太重，還有人質疑平行 agent 能不能撐起一個產品。

- **太重：** Reddit 上最大宗的抱怨是功能全塞在一個 Electron 視窗裡，連喜歡它的人都說有時候用起來卡卡的。
- **行銷和現實有落差：** 官網上的使用者推薦幾乎一面倒好評，獨立評測和 issue 則提到介面雜亂、資源吃很兇、session 容易誤關。
- **對 YC 的懷疑：** Hacker News 有人酸說 YC 背書的東西沒幾週就會變爛，叫大家用成熟的軟體。
- **只是功能，撐不起產品：** 反對獨立 ADE 最強的論點是「平行 agent 只是一個功能」。Cursor 已經在跑背景 agent，如果 VS Code 明天推出平行 worktree 擴充，Orca 可能只剩一個不錯的開源專案，沒有商業模式。

Orca 也有實在的優點：worktree 隔離解決了基本的蓋檔衝突，CLI 調度和遠端監控很實用，免費、MIT 授權、沿用自己的訂閱也很吸引人。

## 現在該怎麼用 Orca？

把 Orca 當成方便開幾個 agent 的啟動器，每一個「完成」都當成需要查證的說法。

1. 關掉預設的跳過權限，或把 agent 放進容器或虛擬機裡跑。
2. 更新到最新版，先確認遇到的 bug 是不是已經修了。
3. 同時跑的 agent 先壓在 2 到 3 個。
4. 長時間使用就定期重開，盯著記憶體。
5. 自己看 diff、跑測試，別只信「完成」狀態。
6. 開工前確認 worktree 的起點 commit，以及 Orca 加進 agent 設定檔的 hooks。
7. 自己手動建的 worktree 放在 Orca 工作區外面，更新或重啟前先 commit 或 push。
8. 先想好額度用完要換哪個 agent，Orca 不會幫你換。
9. 協調者可能在傳訊息時，別在那個終端機裡打字。
10. 協調者一直等不到回應時，直接看 worker 的終端機，它可能早就做完了。
11. 重要的規則搬進 lint、測試和 CI，並且讓 agent 改不到這些檢查。

同類工具還有 Conductor、Superset、cmux、Herdr、T3 Code、Paseo，我沒有查它們的 issue 區，不能保證換過去比較穩。

---

## 常見問題

**Orca ADE 要錢嗎？**
不用。Orca 是 MIT 授權的開源軟體，你付的是接進去的 agent 費用，例如 Claude Code 或 Codex 的訂閱；同時跑三個 agent，token 用量大約也是三倍。

**Orca 真的同時跑 400 個 agent 嗎？**
沒有。共同創辦人梁津晶累積了 400 多個 worktree，其中約 200 個跑定期自動化流程，她沒有同時盯著 400 個 agent。

**AI agent 的「信任是基礎設施」是什麼意思？**
意思是信任要來自機器強制的保證，例如隔離、測試、可靠的狀態，而非覺得 agent 應該沒問題。Orca 推廣這個概念，但它自己的 bug 和待辦量顯示實作還沒達到。

**Git worktree 算沙盒嗎？**
不算。worktree 只隔開檔案版本，讓 agent 不會互相蓋檔；agent 仍以你的身分執行，碰得到金鑰、token、網路和其他 repo，所以跳過權限的模式要放在容器或虛擬機裡。

**Orca 穩定到能用在正式工作嗎？**
GitHub issue 裡有更新清掉 worktree、任務失敗被隱藏、終端機輸入被插話、記憶體成長和當機循環等回報，橫跨多個版本，部分已修。建議少開幾個 agent、關掉跳過權限，每個結果都用 diff 和測試確認。

---

## 資源連結

**Orca 與 Stably AI**

- Orca GitHub：https://github.com/stablyai/orca
- Issues：https://github.com/stablyai/orca/issues
- Pull requests：https://github.com/stablyai/orca/pulls
- Discussions：https://github.com/stablyai/orca/discussions
- v1.4.219 release notes：https://github.com/stablyai/orca/releases/tag/v1.4.219
- Y Combinator：Stably AI (Orca)：https://www.ycombinator.com/companies/stably-ai-orca/jobs
- When 400 AI Agents Need One Human（Yuzheng Sun 專訪整理）：https://yuzheng.substack.com/p/when-twenty-ai-agents-need-one-human
- Orca Explained（DEV）：https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n
- Orca 實測（Ramón Chancay，DEV）：https://dev.to/devrchancay/orca-the-ade-for-orchestrating-a-fleet-of-coding-agents-in-parallel-2jhe
- 第一天的三個陷阱（日文，note）：https://note.com/nice_moraea8655/n/n1e0408aadca3?hl=en

**本文引用的 Orca issue**

- 工作遺失與無人看管：#56504 https://github.com/stablyai/orca/issues/56504 ；#43428 https://github.com/stablyai/orca/issues/43428 ；#49802 https://github.com/stablyai/orca/issues/49802
- 失敗被隱藏與派工：#8984 https://github.com/stablyai/orca/issues/8984 ；#22156 https://github.com/stablyai/orca/issues/22156 ；#16377 https://github.com/stablyai/orca/issues/16377 ；#43618 https://github.com/stablyai/orca/issues/43618 ；#25607 https://github.com/stablyai/orca/issues/25607 ；#10666 https://github.com/stablyai/orca/issues/10666 ；#24447 https://github.com/stablyai/orca/issues/24447 ；#9963 https://github.com/stablyai/orca/issues/9963 ；#18111 https://github.com/stablyai/orca/issues/18111
- 記憶體與效能：#7017 https://github.com/stablyai/orca/issues/7017 ；#29899 https://github.com/stablyai/orca/issues/29899 ；#16038 https://github.com/stablyai/orca/issues/16038 ；#19831 https://github.com/stablyai/orca/issues/19831 ；#45761 https://github.com/stablyai/orca/issues/45761 ；#6795 https://github.com/stablyai/orca/issues/6795 ；#17917 https://github.com/stablyai/orca/issues/17917 ；#18839 https://github.com/stablyai/orca/issues/18839
- 發版與平台：#54326 https://github.com/stablyai/orca/issues/54326 ；#57642 https://github.com/stablyai/orca/issues/57642 ；#37538 https://github.com/stablyai/orca/issues/37538 ；#51864 https://github.com/stablyai/orca/issues/51864

**評測、分析與討論**

- Issues and Feedbacks（zread.ai）：https://zread.ai/stablyai/orca/6-issues-and-feedbacks
- Two Ways to Fan Out Five Coding Agents（IdeaToMVP）：https://ideatomvp.ai/en/blog/parallel-coding-agents-merge-conflict-rate-founders-2026
- Orca Review 2026（Vibe Coding Hub）：https://vibecodinghub.org/blog/orca-review
- Orca Built an IDE for Agent Fleets. Is the ADE Real?（AgentConn）：https://agentconn.com/blog/orca-ade-agent-fleet-parallel-coding-agents-2026/
- Orca and the Rise of the ADE（Substack）：https://rickhigh.substack.com/p/orca-and-the-rise-of-the-agent-development
- Orca vs Herdr vs T3 Code vs Paseo（OpenChamber）：https://openchamber.dev/blog/orca-vs-herdr-vs-t3-code-vs-paseo/
- Hacker News：https://news.ycombinator.com/item?id=50236557 ；https://news.ycombinator.com/item?id=49234708 ；https://news.ycombinator.com/item?id=49614141

**Clean code 與 agent 規則**

- HN：Clean code in the age of coding agents：https://news.ycombinator.com/item?id=47704285
- DEV：Your Agent Is Only as Good as Your Codebase：https://dev.to/harundotdev/your-agent-is-only-as-good-as-your-codebase-5h0j
- Claude Code 無視 CLAUDE.md 的 issue：https://github.com/anthropics/claude-code/issues/17530 ；https://github.com/anthropics/claude-code/issues/21119
- 程式整潔度對照實驗（arXiv 2605.20049）：https://arxiv.org/pdf/2605.20049
- Evaluating AGENTS.md（arXiv 2602.11988）：https://arxiv.org/html/2602.11988
- AI 生成程式碼的壞味道（arXiv 2605.02741）：https://arxiv.org/html/2605.02741v1

**安全與工程原則**

- Claude Code 安全文件：https://docs.anthropic.com/en/docs/claude-code/security
- OpenAI Codex CLI：https://github.com/openai/codex
- Google SRE Book：Monitoring Distributed Systems：https://sre.google/sre-book/monitoring-distributed-systems/
- Google Engineering Practices：Code Review：https://google.github.io/eng-practices/review/
- Martin Fowler：Technical Debt：https://martinfowler.com/bliki/TechnicalDebt.html
- DORA 指標：https://dora.dev/guides/dora-metrics-four-keys/

本文是技術評論，並非 Orca 原始碼的完整審查。資料來自 2026 年 7 月到 12 月的 GitHub issue、Reddit 與 Hacker News 討論和第三方評測。issue 是使用者回報，沒有經過獨立重現，部分已經修正；repo 的各項數字來自不同日期與來源，每天都在變。Orca 有 bug，本身並不能證明是平行 AI 開發造成的。

---

## SEO 設定

| 欄位 | 內容 |
| --- | --- |
| 標題 | Orca ADE 評測：信任真的是基礎設施嗎？ |
| Meta description | Orca ADE 主張平行 AI 的信任來自基礎設施，但它自己的 GitHub issue 有工作被清掉、失敗被隱藏和 Yolo 預設權限，整理證據與使用建議。 |
| Slug | orca-ade-trust-infrastructure |
| 搜尋意圖 | 評估型；讀者想判斷 Orca 與平行寫程式 agent 能不能信任 |
| 核心關鍵字 | Orca ADE、Orca ADE 評測、平行 AI agent、Agent 開發環境 |
| 長尾問題 | Orca ADE 穩定嗎；Orca 真的能跑 400 個 agent 嗎；git worktree 是沙盒嗎；乾淨的 codebase 能讓 AI 寫好 code 嗎；Orca 的 bug 有哪些；Orca Yolo 模式安全嗎 |
| 語意相關詞 | git worktree、Stably AI、梁津晶、Claude Code、Codex、協調者 agent、worker_done、dangerously-skip-permissions、AGENTS.md、CI 強制檢查、AI slop、DORA 指標 |
| 圖片 ALT | 1. Orca ADE 信任主張：隔離、乾淨 code、agent 互審；2. Git worktree 隔離能解決與不能解決的問題；3. AI agent 開發的虛榮指標與有意義的工程指標對照 |
| 內部連結 | 相關 Claude Code 工作流文章，錨文字「Claude Code 自動編輯」；相關 AI 工具文章，錨文字「AI 寫程式 agent」 |
