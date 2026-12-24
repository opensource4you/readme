# Parkerhiphop

- GitHub：https://github.com/Parkerhiphop
- Slack：https://opensource4you.slack.com/team/U0855NXK291

## 2026-12-01

提名人 chia7712 · 本月加發 1 萬

- [x] 關係人宣告：提名人與被提名者無親屬、僱傭、財務、業務合作或其他可能影響公正判斷之利害關係

- 處理 Kafka 讀取 record 的老路徑：`DefaultRecordBatch.iterator()` 會先把整個壓縮的 batch 解開、全部放進一個 list 才開始讀，既浪費記憶體，遇到損壞的 record count 也不夠穩健（[#24239](https://github.com/apache/kafka/pull/24239)，KAFKA-21510）
- 用一個簡單的道理處理一個很大的改動：把 `iterator()` 拿掉，呼叫的地方一律換成本來就有的 `streamingIterator()`，用完就關。整個 patch 動了 66 個檔案，但幾乎都是同一種機械式的替換，reviewer 容易檢查，也避開了大幅重新設計的風險
- 讓 cluster ID 不一致的問題查得到：KRaft 節點拒絕請求時，log 會寫出是哪個節點送的、兩邊的 cluster ID 各是什麼（[#24677](https://github.com/apache/kafka/pull/24677)，KAFKA-19022，review 中）
- 把 Scala 的 SASL 測試改寫成 Java 時，自己找到並修掉測試裡的 race（[#22907](https://github.com/apache/kafka/pull/22907)，review 中）

### 加發 1 萬理由

把一條用了很多年的讀取路徑從整批解開改成逐筆讀取，用機械式的替換完成 66 個檔案的改動，效能和穩健性都變好，風險也壓得很低（[#24239](https://github.com/apache/kafka/pull/24239)）

## 2026-10-01

提名人 chia7712 · 建議等級 2 萬

- [x] 關係人宣告：提名人與被提名者無親屬、僱傭、財務、業務合作或其他可能影響公正判斷之利害關係

- 社群評分排名第 5，兩個月 review 12 個 PR、留言 83 則，其中 9 個是非 committer 的 PR，常常是第一個留實質意見的人（[reviewed PRs](https://github.com/apache/kafka/pulls?q=is%3Apr+reviewed-by%3AParkerhiphop+updated%3A2026-08-08..2026-10-07)）
- 參與「PR 換學分」校園課程（[#pr2學分](https://opensource4you.slack.com/archives/C0C5U1370ES)），準備擔任大學講師，Kafka 教材已經動工：從「Kafka 是什麼」一路講到 Consumer Group、資料保存與故障、Retry 與可靠性共七章，並用 Marp 產出簡報，作業設計中（[readme#27](https://github.com/opensource4you/readme/pull/27)，3500 多行）
- 幫 4.4 release 打下手：負責 trunk bump 到 4.5.0-SNAPSHOT 並處理 MetadataVersion 的連帶問題，發現漏洞後自己開 follow-up 收尾（[#23125](https://github.com/apache/kafka/pull/23125)、[#23244](https://github.com/apache/kafka/pull/23244)、[#23254](https://github.com/apache/kafka/pull/23254)），並把 unstable MetadataVersion 的規則寫成註解留給後人（[#23522](https://github.com/apache/kafka/pull/23522)）
- 啃大骨頭：重構 NetworkClient，抽出 ApiVersionNegotiator 把 API version 協商邏輯獨立出來，改動 1600 多行（[#23673](https://github.com/apache/kafka/pull/23673)，KAFKA-20855）
- 把文件裡寫死的版本號全部改成 `{version}`，本地用 kafka-site 逐一驗證連結（[#23524](https://github.com/apache/kafka/pull/23524)、[#23671](https://github.com/apache/kafka/pull/23671)），review 新手的 Quickstart 文件 PR 時也要求照同樣規則修（[#23598](https://github.com/apache/kafka/pull/23598)、[#23526](https://github.com/apache/kafka/pull/23526)、[#23536](https://github.com/apache/kafka/pull/23536)）
- 遇到別人搶走自己 JIRA 的 PR，沒有情緒，先把社群禮儀講清楚，再因為 patch 本身沒問題直接 approve（[#23308](https://github.com/apache/kafka/pull/23308)）
- 把 Scala 整合測試搬到 clients-integration-tests，被來回 review 二十幾則仍耐心逐條改完（[#22907](https://github.com/apache/kafka/pull/22907)）
