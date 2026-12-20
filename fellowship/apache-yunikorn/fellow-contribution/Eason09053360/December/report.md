# Apache YuniKorn 開源貢獻紀錄 by Eason09053360（2026 年 12 月）

- GitHub：[@Eason09053360](https://github.com/Eason09053360)
- JIRA：[eason905](https://issues.apache.org/jira/secure/ViewProfile.jspa?name=eason905)
- 專案：[apache/yunikorn-core](https://github.com/apache/yunikorn-core)、[yunikorn-web](https://github.com/apache/yunikorn-web)
- Slack：https://opensource4you.slack.com/team/U0BQPAPCQ57
- 日期：2026 年 12 月 1 日 ~ 2026 年 12 月 20 日

## 總覽

- JIRA：開了 4 張（[清單](https://issues.apache.org/jira/issues/?jql=project%20%3D%20YUNIKORN%20AND%20reporter%20%3D%20eason905%20AND%20created%20%3E%3D%202026-12-01%20AND%20created%20%3C%202027-01-01)）
- PR：4 個；其中 2 個已由後續 commit 修正並關閉，2 個仍開啟中
  - yunikorn-core 3、yunikorn-web 1

## PR 與修正

### Scheduler

- [YUNIKORN-3658 Don't apply the child template to the recovery queue (#1263)](https://github.com/apache/yunikorn-core/pull/1263)：`Bug 修正`（已由 [commit](https://github.com/apache/yunikorn-core/commit/6bd80dfac2cde43debcbac54f65d55fec5d45066) 修正並關閉 PR；PR 本身未 merge）
  - recovery queue 不應套用 root child template 的 quota，但 `addChildQueue()` 仍把 max resource、guaranteed resource、max applications 等 template 設定套上去，導致重啟後放進 recovery queue 的 application 受不該有的上限限制。
  - 在 `NewRecoveryQueue()` 集中清除 template 帶入的屬性與 limit，並重設相關 metrics。
- [YUNIKORN-3662 Apply user and group limits to queues configured with upper case letters (#1265)](https://github.com/apache/yunikorn-core/pull/1265)：`Bug 修正`（已由 [commit](https://github.com/apache/yunikorn-core/commit/3abd7372de8cbd1eec1323572a9488ed703f06da) 修正並關閉 PR；PR 本身未 merge）
  - scheduler 會把 queue 名稱轉成小寫，但 user/group limit 仍用設定檔中的原始大小寫作為 key，造成大寫 queue 上的 user、group 和 wildcard limits 都不生效。
  - 在 `internalProcessConfig()` 將 child queue 名稱正規化為小寫，並測試設定 queue 與其下 dynamic queue 在建立及 reload 後的 limits。
- [YUNIKORN-3667 Find upper case and implicit parent queues in placement validation (#1273)](https://github.com/apache/yunikorn-core/pull/1273)：`Bug 修正`（PR 開啟中）
  - placement validator 用未正規化的 queue 名稱比對小寫路徑，因此大寫 queue 可能被錯誤判定不存在；它也把有 child queue、但未明確設定 `parent: true` 的 queue 當成 leaf。
  - 將 queue 名稱轉小寫，並讓設定套用與 validator 共用 parent 判斷。

### Web UI

- [YUNIKORN-3672 Fix the misleading dev mode comment in the licenses modal (#293)](https://github.com/apache/yunikorn-web/pull/293)：`改善`（PR 開啟中）
  - 更新 licenses modal 中過時的註解：dev server 不會提供 `3rdpartylicenses.txt`，所以 dev mode 讀取 `LICENSE`。

## JIRA

- [YUNIKORN-3658](https://issues.apache.org/jira/browse/YUNIKORN-3658)：已 Resolved
- [YUNIKORN-3662](https://issues.apache.org/jira/browse/YUNIKORN-3662)：已 Resolved
- [YUNIKORN-3667](https://issues.apache.org/jira/browse/YUNIKORN-3667)：Open
- [YUNIKORN-3672](https://issues.apache.org/jira/browse/YUNIKORN-3672)：Open
