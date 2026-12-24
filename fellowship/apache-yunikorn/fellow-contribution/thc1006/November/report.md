# Apache YuniKorn 開源貢獻紀錄 by thc1006（2026 年 11 月）

- GitHub：[@thc1006](https://github.com/thc1006)
- JIRA：[thc1006](https://issues.apache.org/jira/secure/ViewProfile.jspa?name=thc1006)
- 專案：[apache/yunikorn-k8shim](https://github.com/apache/yunikorn-k8shim)
- Slack：https://opensource4you.slack.com/team/U09LPP99D33
- 日期：2026 年 11 月 1 日 ~ 2026 年 11 月 30 日

這個月在 k8shim merge 了 3 個 PR，修的都是 bind 失敗之後沒收乾淨的問題。k8shim 從 11 月 6 日的 [YUNIKORN-3392](https://issues.apache.org/jira/browse/YUNIKORN-3392) 開始用 K8s 的 plugin 綁 DRA device，這幾個 bug 是那時候帶進來的，1.10.0 沒有。

三張 JIRA 都是我開的，PR 由廷堯和 Manikandan review。YuniKorn 的 committer 會把 PR 壓成一個 commit 自己推上去，所以 GitHub 上顯示 Closed，下面附的是實際進 master 的 commit。

更早之前，7 月底也 merge 過一個 PR（[YUNIKORN-3329](https://issues.apache.org/jira/browse/YUNIKORN-3329)），擋掉 task group 資源是負數或加總後溢位的設定。

## bind 失敗後，pod 還佔著 node

[YUNIKORN-3583](https://issues.apache.org/jira/browse/YUNIKORN-3583)，[#1145](https://github.com/apache/yunikorn-k8shim/pull/1145)，commit [0c2d80c](https://github.com/apache/yunikorn-k8shim/commit/0c2d80ca64df79633e6935b3978107d4ac83e67e)

bind 重試到最後還是失敗，shim 會把這次分配退回給 core，也要在自己的 cache 裡把 pod 從 node 上拿下來。3392 把後面這步放進了檢查 volume 的 `if`，沒有 volume 的 pod 就漏掉了，shim 會一直以為它還在那個 node 上。

把那一行移出來就修好了。原本的測試沒有檢查 cache，我補上了。

## Unreserve 漏掉，或是卡住

[YUNIKORN-3584](https://issues.apache.org/jira/browse/YUNIKORN-3584)，[#1147](https://github.com/apache/yunikorn-k8shim/pull/1147)，commit [8af4887](https://github.com/apache/yunikorn-k8shim/commit/8af4887263feed1f0e936999096d830bf6d2fd6b)

DRA 的 Reserve 會先佔住 device，後面失敗了就要呼叫 Unreserve 還回去。shim 有兩個地方漏了：Reserve 自己失敗的時候，還有 pod bind 重試完仍然失敗的時候。Reserve 失敗也要還，因為 pod 如果有兩個 claim，可能第一個已經佔好，第二個才出錯。

volume 綁定失敗時有呼叫，但可能 deadlock。bind 的 goroutine 從頭到尾拿著 task lock，這時再去要 context lock，而 `UpdatePod` 是拿著 context lock 等 task lock。pod 在重試期間被更新，最後重試又失敗，就會碰上。我寫了測試在 master 上跑 5 次，5 次都卡死。

現在所有失敗的路徑都會先放掉 task lock，再呼叫 Unreserve。同一個測試再跑 5 次，都正常結束。

這個測試沒有放進 PR。Reserve 和 PreBind 拿 lock 的順序也是反的，`make test` 的 deadlock 檢查會報錯，這部分到 12 月的 [#1157](https://github.com/apache/yunikorn-k8shim/pull/1157) 才改掉。

## pod 在 bind 途中被刪，device 沒有還

[YUNIKORN-3599](https://issues.apache.org/jira/browse/YUNIKORN-3599)，[#1150](https://github.com/apache/yunikorn-k8shim/pull/1150)，commit [117008a](https://github.com/apache/yunikorn-k8shim/commit/117008afda31072da348c9b301c0939bdab90f1d)

3584 修完還剩一種情況。`unreserve` 要先在 cache 裡找到 pod 和它的 cycle state 才會往下做，可是 pod 被刪掉時，這兩樣也跟著從 cache 消失，DRA plugin 就不知道要還 device。claim 如果是用 template 建的，也會隨 pod 一起刪掉，那個 device 要等 scheduler 重啟才能再分出去。

我改成由 bind 的 goroutine 自己留著 cycle state，還的時候不用查 cache，node 在途中被刪也沒問題。

這個 bug 要刪得很剛好才會發生。我在本機讓刪除落在 Reserve 執行的時候，master 上 Unreserve 一次都沒被呼叫，改完會呼叫一次。PR 裡的測試沒有涵蓋這個時間點，測的是 pod bind 途中刪掉 pod 或 node。

三個 PR 都有單元測試，`make test_all` 也跑過。e2e 只有 CI 跑，有過。

## JIRA 上的討論

[YUNIKORN-3426](https://issues.apache.org/jira/browse/YUNIKORN-3426) 談的是 bind 重試時一直拿著 task lock。程式註解寫重試總共 121 秒，實際上 31 秒就結束，只會呼叫 5 次，因為 `wait.Backoff` 的間隔一超過上限就不再重試。比較久的是綁 volume，一次預設最多可以等 10 分鐘。

後來 #1145 的 CI 有一次 e2e 失敗，也是這把 lock 造成的。測試用的 namespace 正在刪除，pod 一直 bind 不上，另一個 goroutine 等 lock 等了超過 10 秒，deadlock 檢查就把 scheduler 停掉了。我把 log 和原因補在同一張 JIRA。

[YUNIKORN-3605](https://issues.apache.org/jira/browse/YUNIKORN-3605) 是廷堯開的，兩個 pod 會拿到同一個 device。我用真的 core 和 DRA plugin 跑了 20 次，有 16 次是這樣，之後把打算的改法貼上去問。12 月的紀錄寫 14 次，那是在比較新的 master 上重跑的。

[#1157](https://github.com/apache/yunikorn-k8shim/pull/1157) 開了之後，Manikandan 在 [YUNIKORN-3606](https://issues.apache.org/jira/browse/YUNIKORN-3606) 提到 Filter 和一些 event handler 的 lock 也該檢查。Filter 會讀 cache 裡的 `NodeInfo`，lock 不能直接拿掉，所以我提議另外開 JIRA 處理，也就是 12 月的 3626 和 3627。

月底我接了廷堯開的 3605 到 3608，自己也開了 [YUNIKORN-3612](https://issues.apache.org/jira/browse/YUNIKORN-3612)，後續都寫在 12 月的紀錄。

## AI 工具

11 月這 3 個 PR 都用了 Claude Code 協助分析問題、寫 patch 和測試，PR 描述裡都有註明。
