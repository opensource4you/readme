# Apache YuniKorn 開源貢獻紀錄 by Eason09053360（2026 年 10 月）

- GitHub：[@Eason09053360](https://github.com/Eason09053360)
- JIRA：[eason905](https://issues.apache.org/jira/secure/ViewProfile.jspa?name=eason905)
- 專案：[apache/yunikorn-core](https://github.com/apache/yunikorn-core)、[yunikorn-k8shim](https://github.com/apache/yunikorn-k8shim)、[yunikorn-web](https://github.com/apache/yunikorn-web)、[yunikorn-site](https://github.com/apache/yunikorn-site)、[yunikorn-scheduler-interface](https://github.com/apache/yunikorn-scheduler-interface)、[yunikorn-release](https://github.com/apache/yunikorn-release)
- Slack：https://opensource4you.slack.com/team/U0BQPAPCQ57
- 日期：2026 年 10 月 27 日 ~ 2026 年 10 月 31 日

## 總覽

- PR：4 個 merged（[全部 PR](https://github.com/search?q=is%3Apr+org%3Aapache+YUNIKORN+in%3Atitle+author%3AEason09053360&type=pullrequests)）+ 7 個 review 中
  - yunikorn-core 3、yunikorn-k8shim 1
- JIRA：開了 8 張（[清單](https://issues.apache.org/jira/issues/?jql=project%20%3D%20YUNIKORN%20AND%20reporter%20%3D%20eason905%20AND%20created%20%3E%3D%202026-10-01%20AND%20created%20%3C%202026-11-01)），另外認領 1 張（YUNIKORN-3541）
- Code Review：3

## PR（merged）

### Scheduler

- [YUNIKORN-3530 Clear allocatingAcceptedApps on parent queues when an application is removed (#1201)](https://github.com/apache/yunikorn-core/pull/1201)：`Bug 修正`
  - application 在進入 Running 前被移除（例如 hard gang timeout），會在每一層 parent queue 永久佔掉一個 `maxApplications` 名額。漏掉的名額累積到 parent 的上限後，這個 parent 底下就再也跑不了新的 application，只能重啟 scheduler
  - `setAllocatingAccepted()` 會記錄在 leaf 和每一層 parent，但 `RemoveApplication()` 只清 leaf → 新增對應的遞迴 `removeAllocatingAccepted()`
- [YUNIKORN-3535 Update the parent before locking the queue in Inc/DecPreemptingResource (#1203)](https://github.com/apache/yunikorn-core/pull/1203)：`改善`
  - `Inc/DecPreemptingResource()` 拿著自己的 lock 去呼叫 parent，一次更新會從 leaf 一路鎖到 root，違反 [concurrency guide](https://yunikorn.apache.org/docs/developer_guide/concurrency/) 的「queue 不能拿著自己的 lock 呼叫 parent 或 children」
  - 現在沒有可觸發的 deadlock，但以後只要有 top-down 的走訪，就會跟 preemption 以 YUNIKORN-2548 同樣的方式 deadlock → 改成跟 `IncAllocatedResource()` 一樣，先呼叫 parent 再鎖自己

### Logging

- [YUNIKORN-3536 Keep the per-logger level in filteredCore.With() (#1204)](https://github.com/apache/yunikorn-core/pull/1204)、[YUNIKORN-3537（yunikorn-k8shim#1127）](https://github.com/apache/yunikorn-k8shim/pull/1127)：`Bug 修正`
  - `filteredCore.With()` 回傳的 inner core 沒有包 level filter，用 `log.Log(handle).With(...)` 衍生的 logger 會忽略 `log.<name>.level`，只套用 root level（所有 logger 裡最細的那個）
  - 目前還沒有程式碼這樣用，所以還沒有實際影響；k8shim 有一份一樣的程式碼，一起修

## PR（review 中）

以下 7 個都在 11 月 merge，內容寫在 [11 月報告](../November/report.md)：

- Scheduler：[#1206](https://github.com/apache/yunikorn-core/pull/1206)、[#1207](https://github.com/apache/yunikorn-core/pull/1207)
- 測試穩定性：[#1205](https://github.com/apache/yunikorn-core/pull/1205)、[yunikorn-k8shim#1130](https://github.com/apache/yunikorn-k8shim/pull/1130)
- 依賴 / CVE：[#1209](https://github.com/apache/yunikorn-core/pull/1209)、[yunikorn-k8shim#1129](https://github.com/apache/yunikorn-k8shim/pull/1129)、[yunikorn-release#249](https://github.com/apache/yunikorn-release/pull/249)

## Code Review

- [YUNIKORN-3524 Fix event-count tests that fail when run on their own (#1202)](https://github.com/apache/yunikorn-core/pull/1202)
  - 把三個測試單獨跑：master 上 fail、這個 PR pass，另外用 `-count=30` 和 `-race -tags deadlock` 確認
  - 建議在 `CollectEvents()` 迴圈加註解，說明它每次都會清空 store
- [YUNIKORN-3481 Fix orphan allocation when a removal races with scheduling (#1175)](https://github.com/apache/yunikorn-core/pull/1175)
  - approve，並指出註解描述不精確：guard 判斷的是 bind time 被清掉，不是 RM 有沒有看過這個 allocation（node 在 `allocate()` 前被移除時，沒交出去的 allocation 一樣會被追蹤）
- [YUNIKORN-3511 Update go compiler and net/x/http for CVE fixes (yunikorn-scheduler-interface#179)](https://github.com/apache/yunikorn-scheduler-interface/pull/179)
  - approve，並請作者順便把 `golang.org/x/net` 升到 v0.62.0（見 11 月報告的 YUNIKORN-3541）
