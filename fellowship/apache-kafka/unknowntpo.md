# unknowntpo

- GitHub：https://github.com/unknowntpo
- Slack：https://opensource4you.slack.com/team/U05NXH9131U

## 2026-12-01

提名人 chia7712 · 本月加發 1 萬

- [x] 關係人宣告：提名人與被提名者無親屬、僱傭、財務、業務合作或其他可能影響公正判斷之利害關係

- 讓一個 KIP 不需要存在：Streams 的 restore buffer 會一直長大到 OOM，社群原本的解法是 KIP-1325，加一個新參數來限制 buffer，而且投票已經通過。他接手實作時先去查 buffer 到底什麼時候會長大，發現只有一種 standby task 會，而且這是 2.5.0 重構時弄丟的行為（[dev@ 討論](https://lists.apache.org/thread/q62cszw361b26wd80fw6cln5124rmnw8)）
- 把弄丟的行為補回來，OOM 就自己消失了：不加參數、不改 public API，production code 只動一個檔案（[#23815](https://github.com/apache/kafka/pull/23815)，KAFKA-21276）。他用 60 萬筆資料重現，修正前每次都 OOM，修正後都正常。KIP-1325 因此撤回，使用者不用多學一個參數。修正也進了 4.4、4.3、4.2（[#24580](https://github.com/apache/kafka/pull/24580)、[#24686](https://github.com/apache/kafka/pull/24686)、[#24687](https://github.com/apache/kafka/pull/24687)）
- Review 來回時不只改被指出的地方，還順著多找出兩個 bug：reassignment 完成時，被移除的 replica 可能被放進 ELR（[#23895](https://github.com/apache/kafka/pull/23895)，KAFKA-21266）；partition 0 正在 reassignment 時新增 partition，會拿到過多的 replica（[KAFKA-21489](https://issues.apache.org/jira/browse/KAFKA-21489)）
- 提議把 socket buffer 的預設值交給 OS 決定，並附上量測：在 0.3 ms 的網路上，單一 consumer 的讀取速度約為原本的 2.3 倍（[#24314](https://github.com/apache/kafka/pull/24314)，KAFKA-21587，review 中）
- 實作 KIP-1279 的 MIRROR_PID_RESET 時，找出兩個 KIP 沒寫到的情況並回頭和作者確認（[#24689](https://github.com/apache/kafka/pull/24689)，KAFKA-21502，review 中）

### 加發 1 萬理由

社群以為要靠 KIP 加新參數才能解決的 OOM，他追到根因是一個 regression，修正現有行為就解決了，KIP-1325 因此撤回（[#23815](https://github.com/apache/kafka/pull/23815)）

## 2026-11-01

提名人 chia7712 · 建議等級 2 萬

- [x] 關係人宣告：提名人與被提名者無親屬、僱傭、財務、業務合作或其他可能影響公正判斷之利害關係

- 社群評分品質分排名第 5，兩個月留言 41 則，review 數量不多但每個都有實質意見，而且作者都照著改了（[reviewed PRs](https://github.com/apache/kafka/pulls?q=is%3Apr+reviewed-by%3Aunknowntpo+updated%3A2026-09-13..2026-11-12)）
- Review NetworkClient 重構時直接點出設計問題：新抽出的 ApiVersionNegotiator 與 NetworkClient 互相依賴，作者因此收回該抽象；接著指出測試裡永遠不會失敗的 assertion、列出 BootstrapResolver 沒被測到的路徑，還提出把狀態收進 ClusterConnectionStates 的替代設計（[#23673](https://github.com/apache/kafka/pull/23673)）
- 自己從 controller 程式碼裡挖出 bug：effective min ISR 一律拿 partition 0 的 replica 數去算，會讓其他 partition 的 ELR 太早被清掉（[#23895](https://github.com/apache/kafka/pull/23895)，KAFKA-21266）；新增 partition 時 replication factor 取決於 hash 順序而不是 partition 0（[#23858](https://github.com/apache/kafka/pull/23858)，KAFKA-21252）
- 追 Streams standby 的 OOM：standby 會一直抓超過 limit offset 的 changelog，restore buffer 無限長大。他一路追到這是 2.5.0 重構時掉的行為，並補上整合測試證明修正前後的差異（[#23815](https://github.com/apache/kafka/pull/23815)，KAFKA-21276）
- 處理 consumer heartbeat 的 busy loop：heartbeat 還在飛而 timer 已過期時，network thread 與 application thread 會空轉。被 review 十幾則後把多餘的註解、測試、1 ms floor 全部砍掉，只留必要的修正（[#23357](https://github.com/apache/kafka/pull/23357)，KAFKA-21031）
- 修 flaky 的 system test 都是找到根因才動手：LogCompactionTester 遇到空 poll 就停（[#23572](https://github.com/apache/kafka/pull/23572)，已 merge，附 24 次全過的結果）、舊版 smoke-test client 的 changelog 被 retention 刪掉（[#23615](https://github.com/apache/kafka/pull/23615)）、share consumer benchmark 讀到 0 筆也算通過（[#23781](https://github.com/apache/kafka/pull/23781)、[#23894](https://github.com/apache/kafka/pull/23894)）
- 清掉測試裡漏關的資源，第一個 PR 修完後主動把同樣的 pattern 掃過其他測試（[#23604](https://github.com/apache/kafka/pull/23604)、[#23929](https://github.com/apache/kafka/pull/23929)）
- Review AGENTS.md 的 PR description 規範時提出具體改寫建議，與作者討論後被採納並 merge（[#23739](https://github.com/apache/kafka/pull/23739)）