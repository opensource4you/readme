# Apache YuniKorn 開源貢獻紀錄 by thc1006（2026 年 12 月）

- GitHub：[@thc1006](https://github.com/thc1006)
- JIRA：[thc1006](https://issues.apache.org/jira/secure/ViewProfile.jspa?name=thc1006)
- 專案：[apache/yunikorn-k8shim](https://github.com/apache/yunikorn-k8shim)
- Slack：https://opensource4you.slack.com/team/U09LPP99D33
- 日期：2026 年 12 月 1 日 ~ 2026 年 12 月 23 日

這個月的修改都在 k8shim，範圍是 pod 分到 node 之後、真正綁上去之前的那一段。DRA 的 device 和 PV、PVC 在這段時間要先佔住，失敗了要還回去，幾個 bug 都出在這裡。

到 12 月 23 日為止 merge 了 4 個 PR，還有 2 個開著（[PR 清單](https://github.com/apache/yunikorn-k8shim/pulls?q=is%3Apr+author%3Athc1006)）。另外開了 8 張 JIRA（[清單](https://issues.apache.org/jira/issues/?jql=project%20%3D%20YUNIKORN%20AND%20reporter%20%3D%20thc1006%20AND%20created%20%3E%3D%202026-12-01%20AND%20created%20%3C%202027-01-01)），review 了 1 個 PR。

YuniKorn 的 PR 是由 committer 壓成一個 commit 推上去再關掉，GitHub 上會顯示 Closed，所以下面都附 commit。這 4 個修改也都進了 branch-1.11。

## 兩個 pod 拿到同一個 device

[YUNIKORN-3605](https://issues.apache.org/jira/browse/YUNIKORN-3605)，[#1162](https://github.com/apache/yunikorn-k8shim/pull/1162)，commit [23f7a65](https://github.com/apache/yunikorn-k8shim/commit/23f7a65c743bad053703765b0fd99827a3c31166)

一個 node 上有 gpu-0 和 gpu-1，兩個 pod 各要一個。照理會各拿一個，但兩個 pod 同時在等的時候，常常都拿到 gpu-0。我接上真的 core 和 DRA plugin 跑了 20 次，有 14 次是這樣。

問題在 Reserve 太晚執行。它原本放在負責 bind 的 goroutine 裡，跑到的時候 `UpdateAllocation` 可能已經回到 core，core 就接著排下一個 pod。DRA 的 Filter 這時還看不到第一個 device 有人要。

我把 Reserve 移到 `UpdateAllocation` 裡，接在 `AssumePod` 後面。core 的排程迴圈會等這個呼叫結束，下一個 pod 進來時 device 已經標成佔用，kube-scheduler 也是這個順序。同樣的情境再跑 20 次，兩個 pod 每次都拿到不同的 device。

移過去之後，多了幾種要收尾的情況。pod 在 bind 之前被刪掉，先前的 Reserve 要撤銷。Reserve 自己失敗時要退回 allocation，但不能把 task 改回 Scheduling，因為它可能已經結束了。

有一種情況這次沒處理到。gang scheduling 裡，正式的 pod 如果沒有放在 placeholder 原本的 node 上，core 會在排程迴圈外才確認，還是可能撞到。這個另外記在 [YUNIKORN-3632](https://issues.apache.org/jira/browse/YUNIKORN-3632)。

這個 PR 補了單元測試，`make test_all` 有過。e2e 我沒有在本機跑，CI 的檢查有過。

## 其他 merge 的 PR

上面那張和這裡的三張 JIRA 都是廷堯開的，我接來修。

[YUNIKORN-3607](https://issues.apache.org/jira/browse/YUNIKORN-3607)（[#1158](https://github.com/apache/yunikorn-k8shim/pull/1158)，commit [2903f80](https://github.com/apache/yunikorn-k8shim/commit/2903f80cc5daaa42a9953d94a7bfd19188311321)）會讓 scheduler 直接退出。DRA plugin 可能分到帶有 binding conditions 的 device，PreBind 接著會呼叫 `EventRecorder`，shim 給的 handle 不支援這個呼叫，記一筆 fatal log 就結束程式。現在啟動時會先把這個 feature 關掉。這樣只避開了 crash，功能本身還沒支援，需要這種 device 的 pod 會停在 pending。

[YUNIKORN-3606](https://issues.apache.org/jira/browse/YUNIKORN-3606)（[#1157](https://github.com/apache/yunikorn-k8shim/pull/1157)，commit [2799d6d](https://github.com/apache/yunikorn-k8shim/commit/2799d6d0176aa5dc507708d82be53204b5e14781)）是 lock 的問題。shim 呼叫 DRA plugin 時一直拿著 context 和 cache 的 read lock，而 PreBind 和 Unreserve 可能要等 API server，這段時間 pod 和 node 的事件都得等。拿 lock 的順序也有問題：bind 的 goroutine 先拿 task lock 再要 context lock，`UpdatePod` 剛好相反，pod 在 Reserve 途中被更新就可能 deadlock。plugin 在這幾步不會讀 cache，所以改成呼叫時兩把 lock 都不拿。

[YUNIKORN-3608](https://issues.apache.org/jira/browse/YUNIKORN-3608)（[#1155](https://github.com/apache/yunikorn-k8shim/pull/1155)，commit [cdf3f6e](https://github.com/apache/yunikorn-k8shim/commit/cdf3f6ed17754816ffe07e6f6e27180bb8e54196)）和 volume 有關。綁定途中 pod 或 node 被刪掉時，原本的還原函式會先去 cache 找它們，找不到就直接結束，PV 和 PVC 的 assumption 便留在 volume binder 裡，有些可能要到 scheduler 重啟才會消失。現在 `AssumePod` 會先把 volume 的資料存下來，還原時直接用，不必再找 pod 和 node。

## 還沒 merge 的

[YUNIKORN-3612](https://issues.apache.org/jira/browse/YUNIKORN-3612)（[#1169](https://github.com/apache/yunikorn-k8shim/pull/1169)）原本要修 volume 綁定重試失敗的問題。討論時我提到可以像 DRA 那樣直接走 K8s 的 plugin，只是改動會大很多。Manikandan 和 Wilfred 討論後覺得該往這個方向走，開了 [YUNIKORN-3679](https://issues.apache.org/jira/browse/YUNIKORN-3679) 讓我接，#1169 就先停著。

[#1175](https://github.com/apache/yunikorn-k8shim/pull/1175) 是接下來的 PR，拿掉 shim 自己的 volume binder，改由 VolumeBinding plugin 處理。Filter 和 Reserve 之後會看同一份資料，PV 被第一個 pod 佔住後，第二個 pod 在 Filter 就會被擋下。這個 PR 動到 21 個檔案，還在等 review。

它目前有一個地方比 master 差。DaemonSet pod 的 volume 還不能用時，會一直 allocate 又退回，本機測試裡 6 秒內退回了幾千次。要在 shim 加 back-off，還是交給 core 處理，我在 PR 裡問了，還沒有結論。

## Review

[#1173](https://github.com/apache/yunikorn-k8shim/pull/1173)（[YUNIKORN-3627](https://issues.apache.org/jira/browse/YUNIKORN-3627)）

這張 JIRA 是我開的，想拿掉 event handler 裡不必要的 context write lock。我在 JIRA 裡寫 `deleteYuniKornPod` 只讀 applications map，漏看了一件事，Hungchih 照著改之後我才發現。`AssumePod` 和 `ForgetPod` 會先從 cache 拿出 pod，晚一點再寫回去，中間就是靠這把 lock 擋住刪除。拿掉之後，刪掉的 pod 會被寫回 cache，後面也不會再有 delete event 來清。

我讓刪除和這兩個函式同時跑，各 3000 次。在那個版本上，其中一次分別有 103 個和 284 個已刪除的 pod 留在 node 上，master 是 0。後來又看出 `deleteForeignPod` 也需要這把 lock，我附了一個會失敗的測試。Hungchih 把兩處都改回來，PR 現在只動 PriorityClass 的 handler。

Manikandan 想知道 [#1159](https://github.com/apache/yunikorn-k8shim/pull/1159) 併進來之後還會不會這樣。我 23 日在本機把兩個 PR 合起來再跑，保留 lock 時沒有 pod 留下；拿掉 lock 跑十次，每次還是有 59 到 132 個，所以 `deleteYuniKornPod` 的 lock 要留著。廷堯和我都 approve 了，還沒 merge。

看這段的時候發現 master 上也有類似的空隙，另外開了 [YUNIKORN-3674](https://issues.apache.org/jira/browse/YUNIKORN-3674)。

## 這個月開的 JIRA

8 張目前都還是 Open。

- [YUNIKORN-3629](https://issues.apache.org/jira/browse/YUNIKORN-3629)、[3631](https://issues.apache.org/jira/browse/YUNIKORN-3631)、[3632](https://issues.apache.org/jira/browse/YUNIKORN-3632)：DRA 遇到 DaemonSet 或 gang scheduling 時的問題。前兩張在 claim 放得進該 node 的情況下，#1175 會一起修掉
- [YUNIKORN-3630](https://issues.apache.org/jira/browse/YUNIKORN-3630)：bind 失敗時，已經 Completed 的 task 可能被改回 Scheduling
- [YUNIKORN-3651](https://issues.apache.org/jira/browse/YUNIKORN-3651)：用 extended resource 的寫法要 DRA device 的 pod 會一直 pending
- [YUNIKORN-3674](https://issues.apache.org/jira/browse/YUNIKORN-3674)：node 註冊途中刪掉的 pod 會被加回 cache
- [YUNIKORN-3626](https://issues.apache.org/jira/browse/YUNIKORN-3626)、[3627](https://issues.apache.org/jira/browse/YUNIKORN-3627)：lock 拿的範圍太大，已經分別由 Logan 和 Hungchih 接手

## AI 工具

上面 6 個 PR 都用了 Claude Code 協助分析問題、寫 patch 和測試，PR 描述裡都有註明。
