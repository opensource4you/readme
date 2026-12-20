# Apache YuniKorn 開源貢獻紀錄 by Eason09053360（2026 年 11 月）

- GitHub：[@Eason09053360](https://github.com/Eason09053360)
- JIRA：[eason905](https://issues.apache.org/jira/secure/ViewProfile.jspa?name=eason905)
- 專案：[apache/yunikorn-core](https://github.com/apache/yunikorn-core)、[yunikorn-k8shim](https://github.com/apache/yunikorn-k8shim)、[yunikorn-web](https://github.com/apache/yunikorn-web)、[yunikorn-site](https://github.com/apache/yunikorn-site)、[yunikorn-scheduler-interface](https://github.com/apache/yunikorn-scheduler-interface)、[yunikorn-release](https://github.com/apache/yunikorn-release)
- Slack：https://opensource4you.slack.com/team/U0BQPAPCQ57
- 日期：2026 年 11 月 1 日 ~ 2026 年 11 月 30 日

## Highlight：queue cleaner 刪掉正要放進 application 的 dynamic queue（[YUNIKORN-3539](https://issues.apache.org/jira/browse/YUNIKORN-3539) → [3547](https://issues.apache.org/jira/browse/YUNIKORN-3547) → [3557](https://issues.apache.org/jira/browse/YUNIKORN-3557)）

**簡介**：YuniKorn 在背景定期跑 queue cleaner，把空的 dynamic queue 刪掉。新增 application，或是把已完成的 application 復活（revive）時，cleaner 可能剛好在「找到 / 建立 queue」和「把 application 放進 queue」之間把 queue 刪掉。application 會被放進一個已經不在 queue 樹上的 queue，永遠不會被排程，然後也沒有任何錯誤訊息；如果 queue 還在建立中，cleaner 會因為 `queueEvents` 是 nil 而 panic。

**為什麼會這樣**

1. `AddApplication` 從找到 / 建立 dynamic queue 到加入 application，全程拿著 partition lock，用意就是不讓 cleaner 在中間刪 queue。但 `cleanQueues` 本身從來沒拿這把 lock，所以這個保護根本沒有作用。
2. revive 路徑也一樣：`resolveRevivedQueue` 在 lock 裡找到或重建 queue，但 `RestoreQueue` 和 `queue.AddApplication` 是放開 lock 之後才做的。
3. 修好第 2 點之後還有一個洞：dynamic queue 的 limit（max resource、guaranteed resource、max apps）是從 application 的 tag 讀出來的，只存在 queue 上。cleaner 刪掉空 queue 之後，revive 重建 queue 時不會再讀 tag，重建出來的 queue 就沒有任何 limit。

**修法裡的判斷**

- **[#1206](https://github.com/apache/yunikorn-core/pull/1206)：cleaner 只在「檢查是否為空 + 刪除」這段拿 partition lock**，並在 `PartitionContext` 的 lock 註解寫明這是例外。
- **revive 路徑刻意不在 #1206 一起修**：照當時 `PartitionContext` 註解的規則，拿著 partition write lock 時不能動 application，要修就得重排 revive 的步驟，看起來會動到 YUNIKORN-3218 的設計，所以先在 PR 描述註明不在這次範圍內。review 時 reviewer 指出，這條規則的理由（scheduling 拿著 application lock 再跟 partition 要 node list）從 YUNIKORN-807 之後就不成立了，因為 node lookup 已經不拿 partition lock。[#1214](https://github.com/apache/yunikorn-core/pull/1214) 照這個方向，只把那兩行搬進 lock 裡，不用重排 revive 流程，並把 lock 註解改成現在真正的規則：拿著 application 或 queue lock 的程式不能等 partition lock。
- **[#1218](https://github.com/apache/yunikorn-core/pull/1218)：只有重建 queue 時才套用 tag 的 limit**：把 `AddApplication` 裡處理 tag 的邏輯抽成 `setQueueLimitsFromTags`，只在 revive 真的重建 queue 時呼叫。已存在的 queue 保留原本的 limit（就算原本沒有 limit 也不動），recovery queue 和 managed queue 不受影響。

**怎麼一路追下去的**

- #1206 的 PR 描述先註明 revive 路徑有同樣的問題 → reviewer 請我開 follow-up → YUNIKORN-3547（#1214）
- #1214 的 review 中，另一位 reviewer 指出重建的 queue 會丟掉 tag 的 limit → YUNIKORN-3557（#1218）

**驗證**：#1206 的 `TestCleanQueuesAddApplication` 讓 cleaner 在背景不停跑，同時新增 / 移除 1,000 個 application，沒有修正時會 fail；#1214 的 `TestCleanQueuesReviveApplication` 對 revive 做同樣的事；#1218 用 table-driven 測試涵蓋重建的 queue、既有的 queue、recovery queue 三種情況。

---

## 總覽

- PR：19 個 merged（[全部 PR](https://github.com/search?q=is%3Apr+org%3Aapache+YUNIKORN+in%3Atitle+author%3AEason09053360&type=pullrequests)）+ 1 個 review 中
  - yunikorn-core 11、yunikorn-k8shim 4、yunikorn-web 1、yunikorn-site 1、yunikorn-scheduler-interface 1、yunikorn-release 1
- JIRA：開了 11 張（[清單](https://issues.apache.org/jira/issues/?jql=project%20%3D%20YUNIKORN%20AND%20reporter%20%3D%20eason905%20AND%20created%20%3E%3D%202026-11-01%20AND%20created%20%3C%202026-12-01)）
- Code Review：15

### Merged PR 分類（依區域）

| 分類 | 數量 |
| --- | --- |
| Scheduler（queue / partition / application / placement） | 8 |
| 測試穩定性 / coverage | 4 |
| 依賴 CVE 升級（4 個 repo） | 4 |
| E2E 測試指令 / 文件 | 2 |
| Web UI | 1 |

主軸是 **scheduler core 裡的並行與狀態一致性問題**：queue cleaner 的 race、REST 讀取時的 data race、application 結束後沒有清掉的 queue mapping 等等。另外修了幾個讓 `codecov/project` 在無關 PR 上隨機 fail 的不穩定測試。

## PR（merged）

### Scheduler

- [YUNIKORN-3539 Take the partition lock in the queue cleaner before removing a queue (#1206)](https://github.com/apache/yunikorn-core/pull/1206)：`Bug 修正`
  - 見 Highlight
- [YUNIKORN-3547 Add a revived application to its queue under the partition lock (#1214)](https://github.com/apache/yunikorn-core/pull/1214)：`Bug 修正`
  - 見 Highlight
- [YUNIKORN-3557 Set the tag limits on a queue recreated by a revival (#1218)](https://github.com/apache/yunikorn-core/pull/1218)：`Bug 修正`
  - 見 Highlight
- [YUNIKORN-3545 Compare the placement filter type case insensitively (#1212)](https://github.com/apache/yunikorn-core/pull/1212)：`Bug 修正`
  - placement rule 的 filter 寫成 `type: Deny` 或 `DENY` 會通過驗證，卻被建成 allow filter：本來要擋的使用者被放行，其他人反而全部被擋
  - 驗證用的 `checkPlacementFilter()` 不分大小寫，建 filter 的 `newFilter()` 卻分大小寫 → 改用 `strings.EqualFold`，跟驗證一致
  - PR 有寫明行為變化：既有 mixed-case `Deny` 的設定，之後會照設定擋人
- [YUNIKORN-3563 Count only placeholders when the placeholder timer fires (#1220)](https://github.com/apache/yunikorn-core/pull/1220)：`Bug 修正`（commit 標題為 Check type of pod in placeholder timeout）
  - gang scheduling 的 placeholder timer 觸發時，`timeoutPlaceholderProcessing` 會把每個 pending request 都算進 `TimedOut`。沒有 placeholder data 的真實 ask 會讓 timer goroutine 直接 panic，有 data 的則被誤算成 timed out placeholder
  - PR 描述有說明觸發條件很窄，還沒在 cluster 上看過：application 在 placeholder 全部配置後仍停在 Accepted（例如 LimitRange 的預設值改了 placeholder pod 的 resource）
- [YUNIKORN-3609 Remove the app to queue mapping when an application terminates (#1239)](https://github.com/apache/yunikorn-core/pull/1239)：`Bug 修正`
  - `AddApplication()` 會在 `appQueueMapping` 加一筆，但只有 `removeApplication()` 會刪，而 k8shim 只在少數情況才會送這個移除。正常完成或失敗的 application 走的是 `moveTerminatedApp()`，所以每個提交過的 application 都會留下一筆，連已經刪掉的 dynamic queue 也一起留在記憶體裡
  - 改成 application 離開 active list 時（`moveTerminatedApp()`、`cleanupExpiredApps()`）就刪掉，revive 時由 `resolveRevivedQueue()` 加回來；測試涵蓋 cleanup 先跑和 revive 先跑兩種順序
- [YUNIKORN-3598 Send the new max in the QUEUE_MAX event of the root queue (#1236)](https://github.com/apache/yunikorn-core/pull/1236)：`Bug 修正`
  - root queue 的 max 會隨 node 新增、移除、容量改變而更新，但 `SetMaxResource()` 在存入新值之前就用舊值送 `QUEUE_MAX` event，所以每個 event 回報的都是改變前的 max，第一個還是空的
  - 其他 queue 走的 `setResources()` 本來就送新值 → 兩個分支都改成送新的 max
- [YUNIKORN-3540 Return a copy of the placeholder data in GetAllPlaceholderData() (#1207)](https://github.com/apache/yunikorn-core/pull/1207)：`Bug 修正`
  - `GetAllPlaceholderData()` 直接回傳 application 內部的 `PlaceholderData`，REST handler 在放開 application lock 之後才讀 `Count` / `Replaced` / `TimedOut`，而 scheduler 同時在 lock 下改這些欄位 → `-race` 會報 data race
  - 改成回傳 copy；`MinResource` 建立時就 clone 過、之後不會再改，所以 shallow copy 就夠

### Web UI

- [YUNIKORN-3554 Show the running application counts in the queue details (yunikorn-web#287)](https://github.com/apache/yunikorn-web/pull/287)：`Bug 修正`
  - 從 YUNIKORN-2254 之後，queue 詳細頁的 Max Running Apps 和 Running Apps 不管 core 回報什麼都顯示 0，因為 `SchedulerService` 從來沒讀 REST 回傳的這兩個欄位。想查「為什麼 application 卡在滿的 queue」的人，會看到沒有 limit、也沒有東西在跑
  - core 在值為 0 時會省略欄位：缺 running 就顯示 0，缺 max 則跟 Max 那一列一樣顯示 `n/a`（0 代表 queue 沒有自己的 limit）

### 測試穩定性

- [YUNIKORN-3548 Use unique allocation keys in the objects test helpers (#1213)](https://github.com/apache/yunikorn-core/pull/1213)：`測試`
  - `TestReplaceAllocationTracking` 在 macOS 上單獨跑 1,000 次會 panic 394 次：test helper 用 `time.Now().UnixNano()` 當 allocation key，macOS 時鐘只有微秒精度，連續建立的 allocation 會撞 key
  - 改用 UUID 後 1,000 / 1,000 通過
- [YUNIKORN-3538 Test both input orders in the application priority sorters (#1205)](https://github.com/apache/yunikorn-core/pull/1205)：`測試`
  - 自己的 #1203、#1207 被 `codecov/project` 判 fail，但兩個 PR 都沒碰 `sorters.go`：`sortApplications()` 的輸入來自 map，迭代順序每次不同，有些分支只在部分執行裡會跑到
  - 新測試用固定的 list，正反兩種順序呼叫三個 sorter，每個分支每次都會跑到
- [YUNIKORN-3542 Test stopping the dispatcher during async dispatch (yunikorn-k8shim#1130)](https://github.com/apache/yunikorn-k8shim/pull/1130)：`測試`
  - `asyncDispatch()` 的 `case <-stop: return` 只有碰巧的時序才會在 `TestExceedAsyncDispatchLimit` 跑到，讓 #1129 的 `codecov/project` fail
  - 新測試先卡住 handler、塞滿 event channel 再呼叫 `Stop()`，讓 goroutine 只能從 stop channel 離開
- [YUNIKORN-3562 Test a node event for another node during node registration (yunikorn-k8shim#1138)](https://github.com/apache/yunikorn-k8shim/pull/1138)：`測試`
  - `registerNodesInternal()` 裡 unknown node 的 `return` 只有碰巧的時序才會跑到，coverage 每次不同，讓 `codecov/project` 在無關的 PR（例如 #1137）上 fail

### E2E 測試 / 文件

- [YUNIKORN-3560 Pass E2E_TEST after the flags in make e2e_test (yunikorn-k8shim#1137)](https://github.com/apache/yunikorn-k8shim/pull/1137)、[Fix the ginkgo commands in the e2e test guide (yunikorn-site#589)](https://github.com/apache/yunikorn-site/pull/589)：`Bug 修正` `文件`
  - `make e2e_test E2E_TEST=<suite>` 直接 `Malformed arguments`：Ginkgo 不接受 package list 後面的 flag
  - e2e 測試文件裡的 `ginkgo -r user_group_limit -v -- ...` 也是同樣問題；`ci` 指令指向已經不存在的 `test/e2e/ci`；「Launching all the tests」少了 `cd test/e2e/`，從 repo 根目錄跑會連 `pkg/` 的 unit test 一起跑
  - 註明 open 中的 #1049 也帶了一樣的一行修改，並確認兩者 merge 不會衝突

### 依賴 / CVE

- YUNIKORN-3541 Update golang.org/x/net to v0.62.0 for CVE fixes：`改善`（[core#1209](https://github.com/apache/yunikorn-core/pull/1209)、[k8shim#1129](https://github.com/apache/yunikorn-k8shim/pull/1129)、[scheduler-interface#180](https://github.com/apache/yunikorn-scheduler-interface/pull/180)、[release#249](https://github.com/apache/yunikorn-release/pull/249)）
  - `golang.org/x/net` v0.61.0 有 CVE-2026-78661、CVE-2026-97045，四個 repo 一起升到 v0.62.0
  - 10 月 review scheduler-interface 升級 Go compiler 的 CVE PR（[#179](https://github.com/apache/yunikorn-scheduler-interface/pull/179)）時，也提醒 v0.61.0 仍受到影響

## PR（review 中）

- [YUNIKORN-3610 Inherit the child template again on config reload (#1240)](https://github.com/apache/yunikorn-core/pull/1240)：`Bug 修正`（12/2 由 [commit](https://github.com/apache/yunikorn-core/commit/db7991772d71f2ccd53f597dca160dfd5410a931) 修正並關閉 PR；PR 本身未 merge，算在 12 月）
  - 沒有自己 child template 的 parent queue，只有在建立時會繼承上層的 template。config reload 時 `ApplyConf()` 會用它自己設定裡的 template（nil）蓋掉，之後在底下建立的 dynamic leaf queue 就沒有任何 limit，直到 scheduler 重啟
  - review 時 reviewer 指出，只看 queue 物件分不出 template 是繼承來的還是自己設定的 → 把繼承移進 `ApplyConf()`，跟套用設定一起做，不再依賴呼叫順序

## Code Review

- [YUNIKORN-3507 Account for preempting resources in quota preemption (#1210)](https://github.com/apache/yunikorn-core/pull/1210)
  - 找到另一個會讓 scheduler crash 的問題：in-flight victim 已經涵蓋 parent queue 的超出量時，`tryAcquirePreemption` 仍用原始的 allocated 判斷而通過，但 `parentPreemptableResource` 是 nil
  - 在 master 和這個 PR 上都用 allocated=150、preempting=60、parent max=100 重現，並提出修法（`tryPreemption` 在 parent 分支前用 `IsEmpty()` 提早 return）；作者同意另開 follow-up
- [YUNIKORN-3533 Include foreign allocations in regular node preemption (#1222)](https://github.com/apache/yunikorn-core/pull/1222)
  - 本地測試發現會比 master 多 preempt 一個 pod：容量 15 的 node 上有 alloc1、alloc2（各 5，queue 超過 guarantee）和一個低優先權 foreign pod（5），一個有 headroom 的 queue 要 5 → master 只 preempt alloc2，這個 PR 會 preempt foreign pod **和** alloc2，但其實只要 foreign pod 就夠了
  - 原因：`TryPreemption` 補 victim 的迴圈用的 `totalVictimsResource` 現在不含 foreign victim
- [YUNIKORN-3544 Release reservations held past a maximum time (#1216)](https://github.com/apache/yunikorn-core/pull/1216)
  - 指出 preemption 產生的 reservation 也會被新的 timeout 取消：victim 退出得比等待時間久，reservation 就被取消，而這個 ask 已經 `HasTriggeredPreemption`，不會再 preempt 一次
  - 作者確認新的 quarter-wait timeout 讓情況比 master 更糟，改成已觸發 preemption 的 ask 不套用 quarter-wait，只受 max reservation time 限制
- [YUNIKORN-3513 Prevent restoring non-revivable applications (#1215)](https://github.com/apache/yunikorn-core/pull/1215)
  - 指出 historical 路徑用 `IsCompleted()` 會漏掉已經回到 Running 的 app（late allocation 在 `moveTerminatedApp` 歸檔前通過 lookup）。master 上下一個 late ask 會把它救回來，這個 PR 則會讓它一直卡住
  - 作者改用跟 active 路徑相同的判斷，並補上回歸測試
- [YUNIKORN-3568 Validate node and resources before reviving completed applications (#1224)](https://github.com/apache/yunikorn-core/pull/1224)
  - 把 `partition.go` revert 回 base commit 跑新測試，29 個 check 只有 13 個 fail，其餘 16 個在舊程式碼上也會過 → 建議只留沒修正就會 fail 的 check
  - 作者照做，五個 subtest 在舊程式碼上全部 fail
- [YUNIKORN-3528 Add e2e tests for application rejection (yunikorn-k8shim#1131)](https://github.com/apache/yunikorn-k8shim/pull/1131)
  - `WaitForPodEvent` 用 `strings.Contains` 比對 reason，後面的檢查迴圈卻用完全相等：reason 一旦改名，wait 仍然成功、迴圈跳過所有 event，type 和 message 的檢查都不會跑，spec 卻是 pass
  - 建議沒檢查到任何 event 時就 fail；作者採納
- [YUNIKORN-3543 Run go fix to modernise the source code (#1231)](https://github.com/apache/yunikorn-core/pull/1231)
  - checkout 後跑 `go build` / `go vet`（含 `-tags graphviz`）、用 `go fix -diff` 確認沒有剩餘修改、`go test ./pkg/...` 全過後 approve
- [YUNIKORN-3567 Skip the preemption victim walk without a guarantee on the ask path (#1223)](https://github.com/apache/yunikorn-core/pull/1223)
  - approve，並提出是否要把 PR 描述裡的 partition-level probe 加成回歸測試
- Approve：[#1211](https://github.com/apache/yunikorn-core/pull/1211), [#1219](https://github.com/apache/yunikorn-core/pull/1219), [#1227](https://github.com/apache/yunikorn-core/pull/1227), [#1232](https://github.com/apache/yunikorn-core/pull/1232), [yunikorn-k8shim#1140](https://github.com/apache/yunikorn-k8shim/pull/1140)
- 其他：[#1217](https://github.com/apache/yunikorn-core/pull/1217), [yunikorn-k8shim#1136](https://github.com/apache/yunikorn-k8shim/pull/1136)
