# Apache Airflow 中文社群與貢獻知識庫

> 本文件將 [Airflow 中文會議記錄](./meetings.md)（會議當下的筆記寫在 [Google Doc](https://docs.google.com/document/d/1i0xRWXTYc8UFqWGkklnFVQgK8C3NPmAnY7XUKweZCos/edit?tab=t.0)）中依日期記錄的討論，重整為依主題查閱的知識庫，供新成員快速了解 Airflow 社群、專案方向、貢獻流程與測試慣例。
>
> 會議內容整理至 2026-12-16，並納入 OpenSource4You Slack `#apache-airflow` 頻道至 2026-12-17 的討論；Airflow 3 架構、Language SDK、AIP-103 與 Breeze 指令另依本機 `apache/airflow` main（2026-08-19）核對，2026-09 之後新增的 Issue／PR 狀態與 Dag Bundle versioning 現況依 GitHub（2026-12-17）核對。版本號、分支、標籤、發佈節奏、待辦事項與維護者分工都可能改變；實際操作前，請再以 Airflow 官方文件、GitHub 與 Dev List 的最新資訊為準。
>
> 本文件與 [`meetings.md`](./meetings.md) 是 Airflow 組的主要資料來源。發現過時或錯誤的內容，歡迎直接發 PR 修正；即時討論請到源來適你 Slack 的 [`#apache-airflow`](https://opensource4you.slack.com/archives/C07D4L435B5) 頻道。

## 快速導覽

- 想開始貢獻：先讀「[新貢獻者的建議路線](#新貢獻者的建議路線)」、「[如果要從 0 開始貢獻 Airflow 要怎麼被看見](#如果要從-0-開始貢獻-airflow-要怎麼被看見)」與「[如何選題](#如何選題)」。
- 準備送出或審查 PR：看「[PR 的實作與審查原則](#pr-的實作與審查原則)」與「[測試別人的 PR](#測試別人的-pr)」。
- 修改 Provider：看「[Core 與 Provider 的相容性](#core-與-provider-的相容性)」與「[跨 Core 版本測試](#跨-core-版本測試)」。
- 不確定 Backport 或 Milestone：看「[版本、發佈、Backport 與 Milestone](#版本發佈backport-與-milestone)」。
- 想理解 Airflow 3 的發展：看「[核心技術方向](#核心技術方向)」與「[重要 AIP 索引](#重要-aip-索引)」。
- 想參與 PR 以外的貢獻（Dev List、RC 測試與投票、Slack）：看「[如何參與 Dev List](#如何參與-dev-list)」與「[RC 測試與投票](#rc-測試與投票)」。
- 被擋在 5 個 open PR 的上限：看「[Open PR 數量上限](#open-pr-數量上限)」。

## 社群入口與資訊來源

- [Open Source 4 You — Airflow 中文會議](https://opensource4you.tw/airflow/meeting)
- [Apache Airflow Slack 加入頁面](https://apache-airflow-slack.herokuapp.com/)
- [Apache Airflow 官方文件](https://airflow.apache.org/)
- [Apache Airflow GitHub](https://github.com/apache/airflow)
- [Apache Airflow Dev List](https://lists.apache.org/list.html?dev@airflow.apache.org)
- [Airflow Summit](https://airflowsummit.org/)

不同管道的用途大致如下：

| 管道 | 適合處理的事情 |
| --- | --- |
| 官方文件 | 確認使用方式、支援版本與正式行為 |
| GitHub Issue／PR／Project | 追蹤工作、實作、程式碼審查與 CI |
| Dev List | 討論跨模組、方向尚未完全確定、需要形成社群共識的設計 |
| Slack | 即時交流、找相關領域的人、詢問既有討論位置 |
| 中文會議 | 用中文交換近期動態、貢獻經驗與 PR review |
| OpenSource4You Slack `#apache-airflow` | 中文社群的題目認領、互相 review、會議公告與活動資訊 |
| 官方 Dev Call | Airflow 官方線上會議，主要同步 release timeline 等進度，較少深入討論技術；會議連結會轉貼在中文頻道 |

中文會議原則上**雙週週三 20:30（台灣時間）**舉行，時間異動、主題投票與會議連結都會先在 OpenSource4You Slack 的 `#apache-airflow` 頻道公告。官方 Slack 也有台灣使用者的 [`#user-taiwan`](https://apache-airflow.slack.com/archives/C041CP0UUF3) 頻道。

在 OpenSource4You 貢獻 Airflow 的成員，可以在頻道請管理者邀請加入 [opensource4you GitHub 組織](https://github.com/opensource4you)，讓 [Clip](https://opensource4you.github.io/clip/) 彙整大家的 PR。

**如果有 PR 需要 review，請在 Slack 的 `#apache-airflow` 頻道提出，不要私訊（DM）個別成員！** 公開提出能讓有空或熟悉該領域的人接手，也讓其他成員看得到討論脈絡。

涉及新 Provider、架構調整或範圍較大的功能時，不要只在 GitHub 寫程式；先搜尋既有討論，必要時到 Dev List 提案並取得方向共識。

### 身分與工作流程慣例

- **GitHub、Gmail（寄 Dev List 用的信箱）與 Slack 的頭貼與 ID 盡量一致**，讓維護者能把你在不同管道的參與連在一起。
- Airflow 的 issue 與 PR 都在 GitHub 上處理，不走 Jira。

### 如何參與 Dev List

1. **訂閱**：依 [Airflow Community 頁面](https://airflow.apache.org/community/)的「Join the Dev list」步驟操作。
2. **回覆討論串**：在信箱中對該封信「Reply All」；約 5–10 分鐘後到 [Dev List 網頁](https://lists.apache.org/list.html?dev@airflow.apache.org)確認自己的回覆有出現。
3. **開新的討論串**：直接寄信到 `dev@airflow.apache.org`。

Dev List 上常見的三類討論：

| 類型 | 內容 | 一般貢獻者可以怎麼參與 |
| --- | --- | --- |
| Release | Core（2.x、3.x）、Provider、Python Client、Language SDK 的 RC 公告 | 依 RC 公告測試並回報，投 non-binding 票（見「[RC 測試與投票](#rc-測試與投票)」） |
| Vote | Release、AIP 等需要社群決議的事項 | 投 non-binding 票表達測試結果或意見 |
| Discuss | 大功能 PR、AIP 的疑慮、新 Provider、社群治理（例如 2026-09 以 lazy consensus 通過的「[Open PR 數量上限](#open-pr-數量上限)」） | 理解關鍵架構後提出想法 |

在 Discuss 討論串提出有深度的工程觀點，很容易被維護者看見，也能從中學到大家看待工程問題的方式。

### AIP 是什麼

[AIP（Airflow Improvement Proposal）](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/89066602/Airflow+Improvement+Proposals)用於非常重大、直接影響使用者，且很可能帶來 breaking change 的功能。AIP 會說明 Why、How、What，以及端到端的變更（例如各個 model 的寫入與讀取路徑）。讀 AIP 是學習 Airflow 核心機制與未來方向最有效的方式之一；常見 AIP 請見「[重要 AIP 索引](#重要-aip-索引)」。

### 官方 Slack 的參與方式

依 [Airflow Community 頁面](https://airflow.apache.org/community/)的「Join the community on Slack」加入。除了發問，也可以幫忙回答問題：

- `#new-contributors`、`#contributors`：適合練習幫其他 contributor 回答問題或 code review。
- `#user-troubleshooting`：回答使用者的問題。願意回答的人不多，所以主動回答很容易被注意到。
- [CI／CD failure 頻道](https://apache-airflow.slack.com/archives/C015SLQF059)：有人會監控 `main` 的 CI 失敗，其中約一半是 package dependency 問題（某套件發了含 breaking change 的新版）。可以偶爾幫忙修，但不建議以此作為主要貢獻；自己的 PR 遇到完全無關的 CI failure 時，可以到這裡確認是否已知問題，再順手修正。

## 新貢獻者的建議路線

### 先熟悉流程，再建立專長

1. 從範圍清楚的小 issue、測試、文件、型別或相容性修正開始，熟悉專案結構、CI、review 節奏與社群溝通方式。
2. 多讀程式碼、TODO、Issue 與 PR 裡的設計討論，理解功能端到端如何運作，而不是只累積零散 patch。
3. 選一個可持續投入的領域，例如 Task SDK、Provider 相容性、Observability、Assets、UI 測試或 KubernetesExecutor。
4. 逐步承接「需求清楚，但實作方向仍需討論」且能拆成多個子任務的題目。
5. 在 Dev List 公開說明問題、限制與方案，持續回應 review，並協助審查同領域的其他 PR。

### 被社群看見的關鍵是信任

從會議中的 contributor 案例來看，能見度不只取決於 PR 數量。少數但具技術深度、影響範圍大、需要社群共同設計的貢獻，更容易讓其他維護者記得你，也更容易成為該領域會被主動邀請 review 的人。

值得培養的行為包括：

- 清楚說明問題與使用者影響。
- 寫好 PR description，讓 reviewer 能快速理解背景、變更與驗證方式；內容要完整，但不要過長或過度冗贅。
- 在動手前找到正確的設計討論場所。
- 願意把大題目拆成可審查、可驗證的小步驟。
- 對 reviewer 意見持續追蹤，不留下半成品。
- 不只送 PR，也認真 review 別人的變更；即使作者是 Committer 或 PMC，仍應同樣仔細檢查。
- 在熟悉領域持續累積知識，讓社群知道可以找你討論或 review。

代表案例與實際做法，見下一節「[如果要從 0 開始貢獻 Airflow 要怎麼被看見](#如果要從-0-開始貢獻-airflow-要怎麼被看見)」。

Committer／PMC 是長期信任與持續參與的結果，沒有單一 PR 數量公式。可參考社群的 [Committer 提名公告](https://lists.apache.org/thread/x0lznm4korqdc5o1dmpf2v050o9vr2tl)了解實際案例。

### 如果要從 0 開始貢獻 Airflow 要怎麼被看見

> 以下是劉哲佑的個人經驗分享（最後更新：2026-06-20），僅代表個人想法，不一定是最佳路線。

最近蠻多人問我一個問題：**「你當時／要怎麼在 Apache Airflow 生態系裡比較容易被看見？」**

#### 我當時怎麼被看到

對我來說，關鍵是在「很前期就被重要的人看到」，例如當時我是被 Airflow PMC [Jarek](https://github.com/potiuk)（Airflow 暖男，[永遠的榜一](https://github.com/apache/airflow/graphs/contributors?all=1)）看到。當時整體環境也有一些優勢：

- 還沒有現在這麼多 AI 噪音，大家注意力相對比較集中在專案本身。
- 社群正在趕 Airflow 3.0 這種「好幾年才一次」的 major release，有超多 issues 可以參與。
- 就算只是幫忙做 refactor、把 2.0 的程式碼搬到 3.0，只要穩定接 issue、認真處理 review，其實就很容易被核心 maintainer 記住。

#### 如果是「從現在開始」，我會怎麼做

以 ASF 專案來說，我現在會選擇這樣的路線：

1. 先找一個「**實作方向有點模糊、需求清楚、規模夠大**」的題目。
2. 然後把這個題目丟到專案的 Dev List 上討論。

這麼做有幾個好處：

- 很快就會在 Dev List 上被大家認識，因為你是主動拋出「有企圖心的大題目」的人。
- 題目一旦成形，後面可以拆成很多子任務，自己可以持續深耕；即使不能拆成很多小題目，在 Dev List 多發幾個大題目也會被記住。

#### 一些近期我很佩服的 Airflow 案例

- **Move connection testing to workers 的 Anish**：做這個題目時應該還沒有貢獻超過 5 個 PR，但應該所有 committer、PMC 都認識這位 contributor。見 [Dev List 討論串](https://lists.apache.org/thread/xd7zmyp95y77cw36mb5wjp17dyynz100)與[對應 PR #62343](https://github.com/apache/airflow/pull/62343)。
- **解 OTel 的 Chris**：以整體數量和貢獻時間來說不算很多，但都是跟 Airflow OTel integration 相關的重要題目。即使 Chris 目前還不是 committer，社群的 committer 改動到 OTel 時反而會主動 tag Chris 幫忙 review。見 [Chris 的 PR 列表](https://github.com/apache/airflow/issues?q=is%3Apr+author%3AxBis7)。

我很喜歡這兩個例子，原因是：

- 這兩位都沒有在衝「貢獻數量」，而是專心做少數幾個難度高、影響力大的題目。
- 題目本身很有代表性：技術深度夠、範圍夠大，又需要跟社群來回討論設計。
- **做完一個這樣的題目之後，自然而然就會變成大家「記得名字的人」，而不是「眾多小 patch 裡其中一個 ID」**，而且是值得**社群信賴的人**。

#### 回到「如何找大題目」或「如何找題目」

- 很認同嘉平老大樸實無華的看法：多看 code。
- 前期可以接一些簡單的 issue，了解貢獻專案的運作模式。
- 接著了解專案的真實架構，理解端對端的運作原理。
- codebase 裡的很多 TODO 都可能是一個大題目，活躍貢獻者在 issue／PR 內的討論也常是大題目（會開成 issue 的反而很多時候只是小題目）。

### PR 與 Code Review 以外的貢獻方式

以下方式需要對 Airflow 核心架構有一定了解，屬於稍微進階的參與：

- **測試 RC 並在 Dev List 投票**：依 RC 公告實測，找出應該 -1 的問題（見「[RC 測試與投票](#rc-測試與投票)」）。
- **參與 Dev List 的 Discuss 與 AIP 討論**：理解架構後提出具體的工程觀點。
- **在官方 Slack 回答問題**：`#user-troubleshooting`、`#new-contributors`、`#contributors`。
- **修 `main` 上與自己無關的 CI failure**：偶爾為之即可。
- **互相 review 中文社群成員的 PR**：頻道很鼓勵大家把 PR 貼上來交叉 review。認領 Language SDK 同類題目時，也曾約定「接 Java 的人幫忙 review TypeScript 與 Go 的 PR」，讓每個人的貢獻不只有送 PR。
- **補 UI 翻譯**：見「[UI 與國際化](#ui-與國際化)」。

社群每月會在 Dev List 投票選出 PR of the Month。從被選中的例子（例如 [#72783](https://github.com/apache/airflow/pull/72783)）可以看到，好的 PR 不一定要有大量程式碼或困難技術，只要對使用者與專案有實質影響即可。

## 如何選題

### 近期較受重視的方向

以下是會議記錄在 2026 年反覆提到的方向；開始前仍要確認最新狀態與是否已有人進行：

1. **Language Task SDK（Python、Java、Go、TypeScript）**：Airflow 3 透過 Task SDK 與 Language Coordinator 擴展多語言任務，仍有不少 hardening、驗證與跨語言一致性工作。先讀 [AIP-108](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Language+Task+SDK+and+the+Language+Coordinator+Layer)。各 SDK 的程式入口如下：

   | 語言 | 使用者／Bundle 入口 | Monorepo 入口 |
   | --- | --- | --- |
   | Python | 安裝 `apache-airflow-task-sdk`，從 `airflow.sdk` 匯入 Dag authoring API | [`task-sdk/`](https://github.com/apache/airflow/tree/main/task-sdk) |
   | Java／JVM | Maven artifact `org.apache.airflow:airflow-sdk`；bundle 的 `main` 呼叫 `Server.create(args).serve(bundle)` | [`java-sdk/`](https://github.com/apache/airflow/tree/main/java-sdk) |
   | Go | Go module `github.com/apache/airflow/go-sdk`；bundle 實作 `bundlev1.BundleProvider`，由 `bundlev1server.Serve(...)` 啟動 | [`go-sdk/`](https://github.com/apache/airflow/tree/main/go-sdk) |
   | TypeScript | Package `@apache-airflow/ts-sdk`；以 `serveDags(new DagRegistry(...))` 啟動 bundle | [`ts-sdk/`](https://github.com/apache/airflow/tree/main/ts-sdk) |

   Java、Go 與 TypeScript task 都可透過 coordinator 執行；Go 另外提供 Edge Worker 模式。非 Python SDK 是否仍需 Python stub Dag、SDK 的成熟度與發佈方式，應以各目錄 README 為準。使用者文件見 [Language SDKs](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/language-sdks/index.html)（2026-11 時仍在 staging site，預計隨 3.4.0 發佈）。

   2026-09～12 會議與頻道中提到的具體題目：

   - **補齊 Language SDK 與 Python SDK 的功能落差**：頻道曾以「大鍋菜」形式釋出多組題目，由不同人分別認領 TypeScript、Go、Java，例如 variable write、task state store、asset state store（以 Go SDK 的 task state store [#73420](https://github.com/apache/airflow/pull/73420) 與 Java SDK 的 [#73464](https://github.com/apache/airflow/pull/73464) 為例）。這類題目常刻意不開成 GitHub issue，以免被機器人或其他人瞬間搶走，因此要在頻道對應的討論串留言認領，避免重工。

   - **Go SDK 範例重構（中低難度）**：目前範例偏向測試用情境，可讀性不佳。見 [#77731](https://github.com/apache/airflow/issues/77731) 與後續的 [#79138 Examples refurbish: walk-through examples](https://github.com/apache/airflow/issues/79138)，細節整理在「[Language SDK 範例的設計方向](#language-sdk-範例的設計方向)」。
   - **Language SDK 與 Python SDK 的行為一致性**：例如 `execution_timeout`（見「[案例：Language SDK 的 execution_timeout](#案例language-sdk-的-execution_timeout)」），以及 [#75184](https://github.com/apache/airflow/pull/75184) 讓 Language SDK task 的 XCom 也走設定的 XCom backend。Python 端的自訂 task state backend 目前由 task runner 端實作，若要讓所有語言共用，可能需要調整 Core 架構，仍待設計討論。
   - **feature freeze 後的跨語言 bug hunt**：3.4.0 feature freeze（2026-10-12）之後，`main` 已支援只用 Go、TypeScript 或 Java 撰寫 Dag。可以自己設計情境實際撰寫 Dag，找出各語言行為不一致之處，例如 Java／TypeScript SDK 未檢查 task ID 是否與 task group 重複（Java 已由 [#74781](https://github.com/apache/airflow/pull/74781) 修正）。
   - **Providers in any Language SDK**：讓非 Python SDK 也能使用 Provider 的能力，仍在發想階段。

2. **Common AI Provider**：較新、能見度高，也是當時社群主推的方向之一。參考[使用文件](https://airflow.apache.org/docs/apache-airflow-providers-common-ai)與[原始碼](https://github.com/apache/airflow/tree/main/providers/common/ai)。
3. **Airflow CLI／airflowctl**：目標是讓 Core REST API 有相對應的 CLI command；會議也提醒此區 reviewer 資源較集中，合併與發佈速度可能受維護者可用時間影響。由於是從 client 端下手、不需要先懂 scheduler 內部，2026-11 會議將它列為新手友善的題目。
4. **AIP-103 Task Store 與 Durable Execution**：`task_store` 提供跨 retry 保留的 task-instance scope durable state；`ResumableJobMixin` 可讓同步 operator 在 worker crash 後重新連回既有外部工作，而不是重複提交。這不會釋放 worker slot，因此不能取代 deferrable operator。參考 [AIP-103](https://cwiki.apache.org/confluence/display/AIRFLOW/Draft%3A+AIP-103%3A+Task+State+Management)。
5. **Common Message Queue**：將訊息系統整合到共同介面；歷史題目包含 Kinesis、MSK 與 Azure Message Bus。參考 [AIP-82 meta issue](https://github.com/apache/airflow/issues/52712)。
6. **Observability**：OpenTelemetry、trace ID 傳遞、Airflow metrics、官方 dashboard，以及第三方整合的端到端驗證。
7. **Object Store Dag Bundle 的 versioning**：讓 S3／GCS／WASB 等 object store 上的 Dag Bundle 支援版本化，也就是實作 `supports_versioning = True`。這原本被視為需要先追完 [#73010](https://github.com/apache/airflow/issues/73010) 與[相關 Dev List 討論](https://lists.apache.org/thread/ogy01ywgmz5j3jrthk3sxwtvc8tw26f1)、再到 Dev List 提出設計的長期題目。後來 [#73015 Add S3ArchiveDagBundle](https://github.com/apache/airflow/pull/73015)（已合併）提供了更簡單的切入點：以單一 archive object staging 整個 bundle。下一步是讓 `S3ArchiveDagBundle` 支援 versioning，並在 [WASB 版 #75657](https://github.com/apache/airflow/pull/75657) 與 [GCS 版 #75566](https://github.com/apache/airflow/pull/75566) 合併後比照處理。會議評估實作難度中等，但要理解 Dag Bundle versioning 的 context 偏難。截至 2026-12-17，`main` 上的 S3、GCS、WASB bundle 仍是 `supports_versioning = False`，可參考已支援 versioning 的 Git bundle 與 `manifest_bundle.py`。
8. **CI static check 加速**：static checks 整體約需 20 分鐘，追蹤於 [#75205](https://github.com/apache/airflow/issues/75205)。可行方向包括分組平行執行、把非必要的 `prek` hook 改成 unit test、收緊範圍寫得太寬的 hook、單獨優化最耗時的 hook，以及在 CI／CD 頻道加上耗時監控。這會由多個 PR 組成，相關 PR 可到官方 Slack 的 CI／CD 頻道與 Jarek 討論。
9. **Task-level Deadline Alert**：原本只支援 Dag-level Deadline Alert。這題需要與 AWS 團隊協調，也要考慮各 Provider 的整合，屬於長期題目。截至 2026-12-17，AWS 的貢獻者已送出 [#78751 Add task-level deadline alerts](https://github.com/apache/airflow/pull/78751)，可以協助 review 與驗證。

### 適合用來熟悉專案的工作

- Flaky tests 與 CI 穩定性。
- UI 的 Playwright／E2E 測試與前端測試覆蓋率。
- MyPy、SQLAlchemy 2、Ruff 規則、`pytest.mark.parametrize` 樣式等機械式但跨範圍的改善。
- Provider 的版本相容層與 connection UI metadata YAML 遷移。
- 文件與實際指令不一致的修正。
- Stale PR 的接手、重現與補測試。
- 新版本剛發佈後出現的 regression。
- 為新功能補 integration 或 e2e test，例如 Task Loop（先確認目前是否已有測試），或替 TypeScript／Java SDK 補上與既有 Go SDK 測試相同情境的 e2e test。
- 需要先做研究、可能以關閉 issue 作結的題目，例如 [#72129](https://github.com/apache/airflow/issues/72129)：要 benchmark Trigger 的 execution path，判斷 async state store accessor 是否真的需要 async (de)serialization。
- 需要細心驗證的中等題目，例如 [#78545](https://github.com/apache/airflow/issues/78545) 與 [#78546](https://github.com/apache/airflow/issues/78546)（Asset ref 在 async task 中的解析與快取）。
- 新 Python 版本的支援（例如 Python 3.15）：有趣，也容易被注意到；即使結論是「還不行」，知道哪裡還不行也有價值。

可從 [Airflow Project #403](https://github.com/orgs/apache/projects/403)、GitHub issues、PR 討論內的 TODO，以及 Dev List 的 contribution opportunity 尋找題目。2026-11 會議分享的例子是 [#76425 Move the remaining sync DB lookups off the API server event loop](https://github.com/apache/airflow/issues/76425)，它是可拆成多個小 PR 的 meta issue。Issue 標成 good first issue 並不代表永遠可接；開始前先確認 assignee 與近期留言。

### 從近期 PR 歸納出的 Hardening 檢查面向

這些問題常藏在 happy path 之外，也很適合拿來檢查新功能：

- **併發與鎖**：是否因高頻 asset 註冊造成 lock contention？多個 task 同時排入同一 asset 的 downstream Dag 時是否 deadlock？
- **記憶體與資料量**：scheduler 或 API server 是否一次載入過多資料？日誌是否應串流或限制 tail 行數？
- **輸入驗證一致性**：Dag ID、task ID、mapped task、不同語言 SDK，以及不同模組提供的同類入口，是否套用相同規則？跨模組修改時，要主動搜尋並檢查所有平行實作。
- **錯誤處理**：記錄錯誤本身失敗時，是否會覆蓋原始 exception（例如 task timeout）？
- **升級與自訂設定**：migration 是否只在預設設定下成立？自訂 Dag bundle、logging 或啟動初始化順序是否會破壞升級？
- **效能與快取**：重複查詢 latest Dag、Asset-triggered Dag run 或大量 log 讀取是否有明顯瓶頸？
- **系統測試環境**：外部服務、系統 Dag、Provider 與不同 Core 版本組合是否真的跑過？
- **Execution API 的熱路徑成本**：Execution API route 是否為了取一個欄位就載入整個 serialized Dag（一個 Dag 可能有 1–2 MB）？在持有 row lock 的 sync route 中發生 cache miss，是否會在併發下拖垮有限的 DB connection？
- **Async route 中的同步 I/O**：API server 的 async route 是否使用 sync DB engine 而阻塞 event loop？見 [#76425](https://github.com/apache/airflow/issues/76425)。
- **不同資料庫的語意差異**：例如 PostgreSQL、MySQL、SQLite 的整數範圍與 overflow 行為（MySQL 在非 strict mode 寫入時可能截斷）；輸入驗證要考慮 Airflow 支援的所有資料庫與版本。

## 核心技術方向

### Airflow 3 架構變更：Core 與 Task SDK 分離

Airflow 3 最重要的架構邊界之一，是將控制平面的 Airflow Core，與 Dag authoring／task execution 所需的 Task SDK 分離：

- `airflow-core/` 包含 scheduler、API server、CLI、資料模型與控制平面邏輯。
- `task-sdk/` 提供較輕量的 `airflow.sdk` 公開介面，以及 worker 執行 Python task 所需的 runtime。
- Worker 透過 Task SDK 呼叫 Execution API，不直接存取 metadata database。
- Core 與 Task SDK 能各自演進，因此 Execution API 必須處理 client／server 版本相容性。
- Task execution protocol 不再綁定 Python Core，Java、Go、TypeScript 等 runtime 才能透過 coordinator 接入。

主要元件與責任邊界如下：

| 元件 | 主要責任與邊界 |
| --- | --- |
| Dag author／Task SDK | 使用 `airflow.sdk` 定義 Dag 與 task，不應依賴 Airflow Core 的內部實作 |
| Dag Processor | 在隔離的 process 解析使用者 Dag code，並將 serialized Dag 寫入 metadata database |
| Scheduler | 讀取 serialized Dag、建立 DagRun 與 task instance；不直接執行使用者 Dag code |
| Worker／Task SDK runtime | 執行 task，透過 Execution API 取得或回報執行資料；不直接連 metadata database |
| API Server | 提供 Core API、Execution API 與 React UI，集中處理 client 和 database 的互動 |
| Triggerer | 在隔離的 process 中評估 deferred task／sensor 的 trigger |

```text
Dag code → Dag Processor → serialized Dag → metadata DB → Scheduler
Worker／Task SDK → Execution API → API Server → metadata DB
UI／其他 client → Core API → API Server → metadata DB
```

這個分離方式是理解 Airflow 3 多數新功能的起點：Task SDK、Language SDK、Execution API versioning、worker isolation，以及跨版本 compatibility 都建立在這些邊界之上。

### 安全模型：Dag 只來自可信任的 Dag Bundle

依 [Airflow Security Model](https://airflow.apache.org/docs/apache-airflow/stable/security/security_model.html)，Airflow cluster 只信任 Dag Bundle（例如 GitHub repository 或某個 S3 bucket）裡的 Dag，不信任使用者從其他途徑提交的 Dag。

2026-12 會議討論過「能否在 UI 上直接修改 Dag」：自行 fork 可以做到，但從社群角度不太可能被接受。允許在 UI 修改 Dag，等於讓使用者執行任意程式碼；而且並非所有 Airflow cluster 都部署在企業內網深處，也有多團隊共用、甚至可從 WAN 存取 Airflow cluster 的情境。提出會放寬信任邊界的功能前，應先對照 Security Model。

### Task SDK 與多語言任務

Airflow 3 將任務執行介面逐步抽離成 Task SDK。Language Coordinator Layer 讓 Java、Go 等語言可以透過協調器執行任務，未來 Dag 的形式與使用者族群也可能因此更多元。

閱讀起點：

- [AIP-108：Language Task SDK and the Language Coordinator Layer](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Language+Task+SDK+and+the+Language+Coordinator+Layer)
- [Subprocess coordinator](https://github.com/apache/airflow/blob/main/task-sdk/src/airflow/sdk/coordinators/_subprocess.py#L355)
- [JavaCoordinator 範例](https://github.com/apache/airflow/blob/6132261fb49e6ffd46846b6c4cee9832fc472b96/task-sdk/src/airflow/sdk/coordinators/java/coordinator.py#L170)

跨語言實作時要特別注意協定 framing、模型版本、ID 驗證、例外語意與不同 SDK 的行為一致性。

#### 以 XCom 讀寫路徑理解 Language SDK 底層

2026-10 會議以 XCom 的讀寫路徑為例，追蹤 Language SDK 的底層行為。相關 PR：

- [#75184 Apply the configured XCom backend to language SDK task XComs](https://github.com/apache/airflow/pull/75184)（已合併）：在此之前，所有非 Python SDK 都無法直接寫入 [Common IO 的 object storage XCom backend](https://airflow.apache.org/docs/apache-airflow-providers-common-io/stable/xcom_backend.html)。
- [#74869 Enforce execution_timeout for tasks run by a language SDK](https://github.com/apache/airflow/pull/74869)（已合併至 `main`，`v3-4-test` 已 revert）：可作為「Airflow 執行一個 task 前要準備哪些狀態」的參考；Benny 另有一份[補充筆記](https://hackmd.io/@ADncnP3QT_G2483zUBoXzA/BkKyHdE6be)。
- [#75267 Fix task config defaults for language SDKs](https://github.com/apache/airflow/pull/75267)（2026-12-17 時仍開啟）。

這些 PR 共同反映一個常見問題：Python Task SDK 已有的行為（XCom backend、timeout、task 預設設定），在 Language SDK 路徑上不一定自動生效，需要逐項確認與補齊。相較之下，Remote Logging 由 Core 端設定後，在任何 SDK runtime 都能使用。

#### 案例：Language SDK 的 execution_timeout

這是 2026-10～12 在頻道中持續最久的一條設計討論，很適合用來理解 task execution critical path 的複雜度：

1. 3.4.0 feature freeze 後，社群發現 Language SDK 不會強制執行 `execution_timeout`，`@task.stub` 與 native Language SDK Dag 都有此問題（[#74716](https://github.com/apache/airflow/issues/74716)、[#74717](https://github.com/apache/airflow/issues/74717)）。
2. [#74869](https://github.com/apache/airflow/pull/74869) 改成由 Execution API 的 `TIRunContext` 提供 timeout，並由 supervisor 統一計時。合併後才發現 Python mapped task 的 edge case，以及 Execution API route 會為此載入整個 serialized Dag 造成記憶體與效能 regression，因此在 `v3-4-test` 以 [#75469](https://github.com/apache/airflow/pull/75469) revert，延到後續版本。
3. 後續修正包括：Python task 改由 task runner 把 timeout 傳給 supervisor（[#75387](https://github.com/apache/airflow/pull/75387)）；`ti_run` 只在 stub task 時才載入 serialized Dag（[#75795](https://github.com/apache/airflow/pull/75795)）；Go SDK 的 timeout 支援（[#76359](https://github.com/apache/airflow/pull/76359)、[#77489](https://github.com/apache/airflow/pull/77489)）。截至 2026-12-17，stub task 使用 worker 預設值的 [#78629](https://github.com/apache/airflow/pull/78629)、讓 supervisor 成為唯一計時來源的 [#75394](https://github.com/apache/airflow/issues/75394)，以及 Java SDK 的部分仍在進行。

過程中浮現、值得延伸討論的設計問題：timeout 應該用 `SIGUSR1` 還是 `SIGTERM` 通知（後者讓 Python runner 無法分辨是否為 timeout）；收到 timeout 後 task 若仍完成，是否一律視為失敗；各 runtime 的寬限期是否應與 `killed_task_cleanup_time` 一致。

#### Language SDK 範例的設計方向

2026-12 會議針對 Go SDK 範例（[#77731](https://github.com/apache/airflow/issues/77731)、[#79138](https://github.com/apache/airflow/issues/79138)）討論出的方向：

1. **先把 example 與 e2e test fixture 拆開**。
2. **每個 example 是一個獨立目錄**，內含 README、`main.go`、Dag、Tasks 等；README 可由 docstring 產生，並附上 Mermaid 圖等說明。
3. **先寫設計文件列出所有要涵蓋的 pattern**，再到 Dev List 邀請大家討論。會議原本建議以 ADR PR 進行（可參考 [`airflow-core/adr/`](https://github.com/apache/airflow/tree/main/airflow-core/adr) 的格式），實際送出的 [#78116](https://github.com/apache/airflow/pull/78116) 經 review 後，規劃內容改移到 Confluence 的 [Examples Refurbish](https://cwiki.apache.org/confluence/display/AIRFLOW/Examples+Refurbish) wiki 集中討論。
4. **範例分等級，不按 Airflow feature 逐一示範**：
   - **通用 workflow pattern**：例如多層 if-else 分支、Dead Letter Queue、Submit Job＋Durable Execution，並說明分別使用哪些 Airflow 功能實作。新使用者不必先知道 Airflow 有哪些 feature，可以從 pattern 反過來學到 feature。
   - **完整 scenario**：具有完整 storyline 的範例，參考 [#52478 New example along storyline](https://github.com/apache/airflow/issues/52478)。
5. 可參考其他專案的範例組織方式，例如 Apache Beam 與 AWS SDK code examples（`aws-doc-sdk-examples`）。

將範例與 [Airflow Registry](https://airflow.apache.org/registry/) 整合，會是另一個更大的題目，動手前要先和社群（Kaxil）討論。

### Execution API 版本化

Task SDK 是 client，Execution API 是 server。兩者分離後，不同版本的 client 可能同時連到同一個 server，因此 server 必須知道 request payload 對應的資料模型版本，再回傳相容的 response。

例如：

- v1 沒有 `run_after`。
- v2 加入 `run_after`。
- v3 將 `run_after` 改名為 `ran_after`。

Execution API 不能只服務最新模型；它需要針對 v1～v3 client 做相容轉換。Airflow 採用類似 Stripe 的 API versioning 思路，並使用 Cadwyn 類型的 migration 機制處理 schema 演進。

延伸閱讀：[Stripe API versioning](https://stripe.com/blog/api-versioning)、[Cadwyn](https://github.com/zmievsa/cadwyn)。

### AIP-103 Task Store 與 Durable Execution

AIP-103 為 task execution context 增加可跨 retry 保留的 durable key/value state：

- `context["task_store"]` 以 task instance 為 scope；同一個 task instance 的 retry 共享資料。
- `context["asset_store"]` 以 Asset 為 scope，適合需要跨 Dag run 保存的 watermark 等狀態。
- Worker 端 accessor 仍透過 supervisor 與 Execution API 存取資料，不會直接碰 metadata database。
- `ResumableJobMixin` 會保存外部 job ID。Worker crash 後 retry 時，可查詢並重新連回仍在執行的工作，避免提交重複工作。
- Durable execution 不等於 deferrable execution：前者讓同步 operator crash 後恢復，後者則是在等待期間釋放 worker slot。

這類功能的 hardening 重點包括 state scope、retention、JSON serialization、mapped task、外部 job submit 與 state persist 之間的 race window，以及不同 backend 下的 recovery 行為。

### Provider 的分工

- **Common AI**：AI 整合的共同能力；會議中提到與 Pydantic AI 的方向。
- **Common IO**：Object Storage、Asset 等共同 I/O 能力。
- **Common Compat**：Provider 內部使用的相容層，用來隔離 Core 不同版本的 import path 或 API 差異。
- **一般 Provider**：AWS、Google、訊息系統等外部服務整合，各自有獨立發佈週期與 Core 版本相容需求。

### Assets、事件驅動與 Human in the Loop

- [AIP-82 External Event Driven Scheduling](https://github.com/apache/airflow/issues/52712)：以外部事件與訊息系統驅動排程。
- [AIP-90 Human in the Loop](https://github.com/orgs/apache/projects/508)：讓工作流程包含需要人工介入的步驟；可搭配[中文介紹](https://blog.wei-lee.me/posts/tech/2025/07/aip-90-human-in-the-loop/)閱讀。
- [AIP-93 Asset Watermarks](https://cwiki.apache.org/confluence/display/AIRFLOW/%5BDRAFT%5D+AIP-93+Asset+Watermarks)：探討 incremental processing 與 watermark metadata。

Assets 相關功能常牽涉事件量、資料庫鎖、scheduler 記憶體與重複排程，review 時不能只驗證單一 task 的正確性。

### Task lifecycle 與 AI workload

長時間或昂貴的 AI workload 需要特別留意 task lifecycle 與資源釋放：

- 可延後執行的工作要理解 `defer=True` 的行為與 trigger lifecycle。
- 建立暫時性資源後，要用 teardown 機制確保成功、失敗或取消時都會清理。
- 會議記錄提到 Airflow 3.3.0 加入 `trigger.on_kill`，用來處理 deferred task 被終止時的 trigger 清理；使用前請依實際安裝版本確認 API。

### UI 與國際化

Airflow 3 的 UI 也是持續有貢獻機會的領域。會議曾追蹤 Gantt chart、Dag Calendar、Human in the Loop UI、Audit Log filter，以及 DagRun／Asset filter 等功能。這類 PR 通常需要 API、前端與 Playwright E2E tests 一起驗證。

UI 的繁體中文翻譯是門檻較低、也持續有需求的工作。新字串加入 `main` 或準備 patch release 時，zh-TW 的完成度常會掉到 100% 以下，可以用以下指令檢查缺漏：

```bash
breeze ui check-translation-completeness --language zh-TW
```

翻譯時請遵守 zh-TW 的翻譯規則檔，例如 placeholder（`{{variable}}`、`$t()`）前後的空格規則（見 [#77644](https://github.com/apache/airflow/pull/77644)），並留意 zh-CN 是否已有相同修正。母語者反而常需要花更多時間斟酌用字，可參考 [Wei 關於 Airflow 多語系的文章](https://blog.wei-lee.me/posts/tech/2025/05/airflow-multilingual/)。

文件國際化方面，社群曾建立 Copilot translation framework。自動翻譯仍需要全域詞彙規則與人工 review，例如專案慣例將 `DAG` 統一寫作 `Dag`。可參考 [Apache 對 Airflow AI 翻譯協作的介紹](https://news.apache.org/foundation/entry/ai-and-open-source-expanding-apache-airflows-global-impact-through-collaboration)與[實作 PR #55917](https://github.com/apache/airflow/pull/55917)。

### Deadline Alert

Deadline Alert 用來在工作流程超過指定期限時觸發通知。其定義橫跨 Task SDK、Core model 與 serialization，實際通知則交由 Notifier 生態系發送到 Email、Slack、HTTP 或其他服務。

修改 Deadline 共同行為時，除了 Core 的時間與序列化語意，也要確認各 Provider Notifier 的參數、錯誤處理與通知結果維持一致。

截至 2026-12，Deadline Alert 只支援 Dag-level；Task-level Deadline Alert 是 AWS 團隊成員在 Airflow Summit 2026 提到的未來方向，實作見 [#78751](https://github.com/apache/airflow/pull/78751)。頻道討論這題時的建議也適用於其他「別人可能也在做」的大題目：

- 先查 Dev List 與相關作者近期的 PR，確認是否已有人主導。
- 直接在 Dev List 開新討論串說明要一起做；最好先附上寫好 ADR 的 draft PR，表示會認真投入。
- 說明 timeline（目標版本）、如何拆分與追蹤進度、使用者介面，以及有無 breaking change。
- 公開討論，不要私訊，避免工作被默默接手或訊息不了了之。

### Observability 與日誌

會議中出現的工作範圍包括：

- Task instance 儲存 `trace_id`，以及從觸發 DagRun 的 REST API 傳遞 trace context。
- OpenTelemetry integration 的本機啟動與驗證。
- 擴充 CPU、記憶體、磁碟、網路 I/O、swap 等 metrics，並評估官方 Grafana dashboard。
- KubernetesExecutor 的執行中 task log 串流與 tail 行數限制，避免 API server 延遲或 OOM。
- 將每次執行解析出的 log ID template 傳給 worker，讓 Elasticsearch／OpenSearch Provider 行為一致。
- Logging 設定 contract 與 remote task log 的文件化。

這一類變更通常跨 Core、Task SDK、Executor 與 Provider，應做端到端測試，而不只測單一函式。

## 開發環境與工具

### Airflow monorepo 與 Breeze

[Breeze](https://github.com/apache/airflow/tree/main/dev/breeze) 是 Airflow contributor 在 monorepo 中啟動完整環境、執行整合測試與重現 CI 的主要工具。

- 測試用 Dag 放在 `files/dags/your_dag.py`。
- 啟動 Core／SDK 變更的基本環境：

  ```bash
  breeze start-airflow --backend postgres
  ```

- `--use-airflow-version` 可接受 Airflow semantic version、PR number 或 `owner/repo:branch`。
- Provider 原始碼與測試要掛載時使用 `--mount-sources providers-and-tests`。
- `scripts/ci/docker-compose/integration-<name>.yml` 定義 Breeze 可啟用的服務整合，例如 OpenTelemetry、OpenLineage、Keycloak、Kafka、Elasticsearch、OpenSearch、LocalStack、MongoDB 與 Redis。
- 可重複指定 `--integration` 啟用多個服務；`all-testable` 則啟用所有可自動測試的整合。

常見啟動範例：

```bash
# 驗證 traces／metrics
breeze start-airflow --backend postgres --integration otel

# 驗證 authentication manager
breeze start-airflow --backend postgres --integration keycloak

# 驗證 lineage event
breeze start-airflow --backend postgres --integration openlineage
```

常見測試範例：

```bash
# Task SDK test suite
breeze testing task-sdk-tests

# 單一 Provider 的 tests
breeze testing providers-tests --test-type "Providers[amazon]"

# 啟用所有可測試的 Core integrations
breeze testing core-integration-tests --db-reset --integration all-testable

# 驗證特定 Provider integration
breeze testing providers-integration-tests --db-reset --integration opensearch

# 平行執行 Core DB tests
breeze testing core-tests --run-db-tests-only --run-in-parallel
```

Contributor Docs 應是驗證方式的 source of truth。Breeze 是完整環境與整合測試的主要工具，但許多 unit tests 也可用 `uv run --project <project> pytest ...`；請依受影響的 distribution、system dependency 與官方 contributor 文件選擇方式。

### Kubernetes 開發

`breeze k8s dev` 結合 kind／Kubernetes 與 Skaffold hot reload，可同步 host 的 Airflow source code 與 Dag 到 pod，避免每次改動都重建並上傳 image。這特別適合 KubernetesExecutor、worker pod 與 in-cluster 行為的反覆驗證。

### 測試 Airflow 新功能或建立個人本機環境

如果目標是從一般使用者角度驗證已發佈／候選版本的新功能，或建立個人的 Airflow project，而不是修改 Airflow monorepo，可使用 [Astro CLI](https://www.astronomer.io/docs/astro/cli/develop-project/)建立較接近使用者工作流的本機環境。

- 需要更新序列化 Dag 時，可使用 `airflow dags reserialize`；先確認 command 的正確參數與作用範圍。
- 驗證新功能時，仍要寫一個真正使用該功能的 Dag，實際 trigger 並觀察結果。
- Kubernetes production 常用 `git-sync` 提供 Dag；參考 [Helm Chart 文件](https://airflow.apache.org/docs/helm-chart/1.7.0/manage-dags-files.html#mounting-dags-using-git-sync-sidecar-with-persistence-enabled)。
- 貢獻 Airflow Core、Task SDK、Provider 或 Breeze 時，仍以 monorepo 的 Breeze／uv contributor workflow 為主。

## PR 的實作與審查原則

### 實作者應交付的內容

- 問題與使用者影響，而不只是「改了哪些檔案」。
- 為什麼採用這個設計，以及考慮過哪些相容性或替代方案。
- 能重現舊行為並驗證新行為的測試。
- 依影響範圍執行 unit、integration、system、UI 或跨版本測試。
- 文件、型別、release note、Provider metadata 等必要配套。
- 若是大功能，先有 Dev List／AIP／Issue 的設計共識。

### Open PR 數量上限

2026-09 起，社群以 lazy consensus 通過 [#73469](https://github.com/apache/airflow/pull/73469)：**沒有 write access 的貢獻者，同時最多只能有 5 個 open PR**。完整規則以官方文件 [Limit on open Pull Requests](https://github.com/apache/airflow/blob/main/contributing-docs/32_open_pull_request_limit.rst) 為準，重點如下：

- 原因是 reviewer 的注意力是最稀缺的資源：open PR 超過 1,000 個時，維護者已無法對每個 PR 做初步 review。生成程式碼變便宜之後，送出 PR 也不再代表作者理解 Airflow 或願意持續投入。
- 達到上限時 GitHub 會拒絕開新 PR；PR 被合併或關閉後才會釋出名額。這只限制「同時開啟」的數量，不限制總貢獻量。
- Draft PR 目前因 GitHub 不支援而暫不計入，但官方明言之後會計入，不要用 draft 規避。未完成的工作請先放在 fork 的 branch。Draft 改為 ready for review 時就會計入，達到上限時連維護者也無法代為切換。
- 政策上線時，超過上限者的 PR 曾被一次性關閉並標上 `closed because of open PR limit`；已有維護者參與 review 的 PR 則保留開啟。被關閉的 PR 不會自動重開，有名額後可用 `gh pr reopen <PR_NUMBER> --repo apache/airflow` 重開；若 branch 已被 force push 或刪除，就重新 push 並開新 PR，在描述中連回舊 PR。
- 參與 fork CI pilot 的使用者可豁免（見「[在自己的 fork 跑 CI](#在自己的-fork-跑-ciaip-120)」）。

實務上，達到上限是「該聚焦」的訊號：把現有 PR 推到能合併的狀態，關掉不打算完成的 PR，並把時間投入 review、issue triage 與回答問題。官方文件也明說，維護者決定邀請誰成為 committer 時，看重的正是這些貢獻。

### Reviewer 的檢查方向

- 不因作者是 Committer 或 PMC 就降低審查標準。
- 先判斷變更是明顯的小修，還是需要領域專家確認的中大型改動。
- 檢查 failure path、併發、資料量、升級、自訂設定與跨版本行為。
- CI 通過只是基本條件；仍要確認測試是否真的覆蓋 PR 宣稱的情境。
- 對 Provider 或外部服務整合，優先要求可重現的端到端驗證步驟。

### AI 輔助貢獻

Airflow 社群已公開討論 AI-slop 防治、AI 產生 PR 的限制，以及自動 triage。新成員應以最新的 PR template 與 Dev List 決議為準，並遵守以下底線：

- 作者必須理解並能解釋每一項變更。
- AI 不能取代問題重現、設計討論、測試與人工 review。
- 不要大量送出未驗證、缺乏上下文或只做表面修改的 PR。
- CI 未通過的 PR 可能被自動標為 Draft。

OpenSource4You 頻道對長期貢獻、取得社群信任的補充建議，已整理在 [AI 輔助貢獻的心法](../../articles/mindset-ai-assisted-contribution/README.md)與[社群禮儀](../../articles/mindset-community-etiquette/README.md)兩篇文章：

- **PR description 只寫重點，盡量不要有 AI 感**：一句話能講完就不要貼上 agent 列出的所有驗證步驟（例如所有跑過的 unit tests，CI 本來就會驗證），只列關鍵測試案例。假設 reviewer 沒耐心看長篇大論。
- **耐心看過每一行 production code path**：對有一定規模的功能或修正，要從上層模組、整個 component，乃至整個 Airflow 架構的角度確認是否合理。
- **Code review 可以用 agent，但它是第二道防線，不是第一道**：agent 不一定能指出架構層級的缺失。不要只留一個 LGTM 就 approve；親自掃過每一行，很容易找出可以更好的地方。
- **確認以上都做到了，再把 PR 開成 open to review**。
- **記得自己在改的是重要的開源基礎建設**：不夠嚴謹的 patch 會導致更長遠的 regression。
- **Review 留言要簡短、有人味**：例如要求 agent 產生的留言不超過 20 字；只有經「人」判斷為低風險的改動，才完全交給 agent 審查。

當某個 issue 底下不斷出現 AI 產生、最後都被關閉的 PR（例如 [#74025](https://github.com/apache/airflow/issues/74025)），代表方向還沒有共識。此時應先在 issue 留言提出具體方向並取得維護者同意，不要直接再送一個 PR。這個例子最後的結論是：在 `DagRun.conf` 放 12 MB 的資料屬於 anti-pattern，因此改為補文件說明（[#76437](https://github.com/apache/airflow/pull/76437)），而不是修改程式行為。

相關討論：[AI-slop prevention](https://lists.apache.org/thread/xo6rsg3csmdtqw9s74t6mzkzsddxdbcq)、[AGENTS.md overhaul 與自動偵測](https://lists.apache.org/thread/szygtjs2t7mb6c2kk4zjygslxf0d4od8)、[Airflow should not create PR using AI](https://lists.apache.org/thread/g34gx1tv8slorfy9hw7ks8wkkk86nxq0)。

## 測試別人的 PR

### 基本流程

1. Checkout PR：

   ```bash
   gh pr checkout <PR_NUMBER>
   ```

2. 讀 PR、Issue 與 diff，確認它聲稱修正的情境、影響範圍及適用版本。
3. Core、Task SDK 或 Breeze 的變更，可先用 PostgreSQL 啟動完整環境：

   ```bash
   breeze start-airflow --backend postgres
   ```

4. 寫一個真正使用該功能的 Dag，放到 `files/dags/`。
5. 從 UI 實際 trigger Dag，觀察 DagRun、task state、log、資料庫狀態與外部副作用是否符合預期。
6. Provider 或 Core＋Provider 變更，再做跨 Core 版本的 compatibility testing。
7. 補跑和改動直接相關的 unit／integration／system tests 與 static checks。

### 跨 Core 版本測試

Provider 通常支援多個 Airflow Core 版本，因此至少要涵蓋：

1. PR 對應、尚未發佈或預計發佈的版本。
2. 目前最新的已發佈主線版本。
3. 仍在支援範圍內的上一個主線版本。

會議記錄曾使用以下歷史版本作為示例；這些不是固定測試版本：

```bash
# PR 版本
breeze start-airflow --use-airflow-version <PR_NUMBER> \
  --backend postgres --mount-sources providers-and-tests

# 當時最新版本的例子
breeze start-airflow --use-airflow-version 3.1.6 \
  --backend postgres --mount-sources providers-and-tests

# 當時上一個支援版本的例子
breeze start-airflow --use-airflow-version 2.11.0 \
  --backend postgres --mount-sources providers-and-tests
```

也可用 `--use-airflow-version owner/repo:branch` 測試尚未合併的分支。實際版本矩陣應依官方的 [Supported versions](https://airflow.apache.org/docs/apache-airflow/stable/installation/supported-versions.html)與該 Provider metadata 決定。

### CI 小技巧

- 遇到 flaky CI failure 時，可以把 PR 切成 Draft 再改回 Ready for review，CI 就會重跑。注意 Draft PR 仍會跑部分 CI；而且在 open PR 數量達到上限時，Draft 無法改回 Ready for review（見「[Open PR 數量上限](#open-pr-數量上限)」）。
- CI 還在跑卻先收到 failure 通知，或 GitHub Actions 異常時，先確認是否為 GitHub 端的問題，再判斷是否與自己的變更有關。
- 如果失敗與自己的變更完全無關，先到官方 Slack 的 [CI／CD failure 頻道](https://apache-airflow.slack.com/archives/C015SLQF059)確認是否為已知問題。

### 在自己的 fork 跑 CI（AIP-120）

[AIP-120: Run CI for external contributions in contributor forks](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/451974711/AIP-120+Run+CI+for+external+contributions+in+contributor+forks) 讓外部貢獻者的 PR 在自己的 fork 上跑 CI，以減輕 apache/airflow 的 GitHub Actions 負擔。截至 2026-12-17 仍是 opt-in 的 pilot 階段（`.github/fork-ci-gate.toml` 的 `enabled = false`），pilot 參與者也豁免 open PR 數量上限。設定方式見 contributor 文件的 [CI in your fork](https://github.com/apache/airflow/blob/main/contributing-docs/18_contribution_workflow.rst#ci-in-your-fork)，設計細節見 [Fork CI for external contributors](https://github.com/apache/airflow/blob/main/dev/breeze/doc/ci/08_fork_ci_for_external_contributors.md)。

### Selective Checks 注意事項

- `breeze ci selective-check` 的 stdout 與 stderr 曾有混在一起的問題，解讀輸出時要留意。
- `area:*` label 由 bot 加上，但歷史上不一定直接參與 Selective Checks 判斷。
- 不確定為什麼某組 CI 有跑或沒跑時，應檢查最新的 [Selective Checks rules](https://github.com/apache/airflow/blob/26a9d3b81b1d514ac00476885ba29676cd8f27e6/dev/breeze/src/airflow_breeze/utils/selective_checks.py#L448)與 contributor 文件，不要只根據 label 猜測。

## Core 與 Provider 的相容性

Provider 與 Core 分開發佈，因此 Provider 變更不能只在 `main` 的 Core 上成功。

### 程式碼層

當 API 或 import path 隨 Core 版本改變時，將差異集中到相容層。會議記錄中的例子：

- Airflow 3.0：`airflow.configuration.conf`
- Airflow 3.1：`airflow.sdk.conf`
- Provider 內統一透過 `airflow.providers.common.compat.conf` 使用

歷史上常見兩種寫法：

- `try`／`except ImportError`
- `AIRFLOW_V_3_3_PLUS`、`AIRFLOW_V_3_2_PLUS` 等明確版本條件

選擇時要讓相容範圍清楚、集中且可測試，避免每個 Provider 到處複製版本判斷。

### 套件層

- 用 package dependency 與 constraint file 限制可安裝的組合。
- 程式碼條件只能解決 API 差異，不能取代正確的 dependency metadata。
- 新增或修改 Provider 功能時，要用實際 Dag 與外部服務驗證每個支援的 Core 版本。

### 發佈順序

會議記錄指出 Provider 採 batch、約每週一次的節奏發佈，並可能先針對尚未發佈的 Core 補上 Provider 修正，讓 Core 正式發佈時已有相容版本。這是歷史慣例而非永久保證；送 PR 前要確認最新 release issue 與 RM 公告。

## 版本、發佈、Backport 與 Milestone

### 名詞與分支概念

- `main`：下一個開發版本。
- `vX-Y-test`：對應維護線的測試分支。
- `vX-Y-stable`：已發佈版本的穩定分支。
- **RC**：Release Candidate（候選版本），正式發佈前提供社群驗證與投票的候選 build，例如 `3.3.0rc1`。
- **RM**：Release Manager。

例如會議在 2025-08 記錄的 `main → 3.1.x`、`v3-0-test`、`v3-0-stable` 只用來說明模式，現在不可直接照抄版本號。

### RC 測試與投票

需要 release 的對象包括 Airflow Core（2.x、3.x）、Provider（AWS、GCP、各種資料庫與雲端服務等）、Python Client（Airflow REST API 的 Python client），以及 Language SDK（Go、Java、TypeScript）。

1. RM 在 Dev List 發出 RC，例如 `3.4.0rc1`，訂閱者都會收到通知，可以開始測試、找問題。
2. 若沒有發現「大 bug」，就直接以這個 RC 正式發佈；若有，就修正後再出 RC2、RC3，依此類推。
3. 什麼算需要新 RC 的「大 bug」：
   - 該 release 主推 feature 的關鍵路徑出錯，例如 XCom，或 3.3.0 的 Task State Store 在某些設定下完全不能用。
   - Wei 的經驗：上一版正常、這一版壞掉的 regression，通常都可以投 -1。
4. 投票規則：

   | 投票場合 | Binding | Non-binding |
   | --- | --- | --- |
   | Release | 僅 PMC member | 所有貢獻者都歡迎投，代表自己的測試結果 |
   | AIP | PMC member 與 Committer | 所有貢獻者都歡迎投，表達意見 |

Andrew 在 2026-11 分享的 RC 測試方式是搭配 coding agent 做 loop engineering，例如給 agent 類似「`/goal Don't stop until you find a critical issue that we should -1 on the dev list`」的目標。Claude Code／Codex 的用量重置前若還有剩餘額度，很適合拿來驗證 RC。agent 找到的問題仍要自己重現並確認，才在 Dev List 回報或投 -1。

3.4.0 的實際經驗（2026-10～11）：

- **Beta 與 RC 期間是能見度最高的貢獻時機之一**：此時提出的重大問題，尤其是上一版正常、這一版壞掉的 regression，基本上都會被重視。RM 通常會在 Dev List 列出該版的重要 feature，可依此規劃測試範圍。
- Language SDK 也有自己的 pre-release，例如 Go SDK `1.0.0-beta4`、TypeScript SDK `1.0.0-beta1`、Java SDK `1.0.0-SNAPSHOT`，搭配 Airflow 3.4.0 beta／RC 一起測試，公告都在 Dev List。
- 中文社群成員找到 RC1 regression，並回報在 [RC 測試狀態追蹤 issue #75865](https://github.com/apache/airflow/issues/75865)，因此出了 RC2；RC2 期間又找到 API server async route 使用 sync DB engine 的 blocker（[#76425](https://github.com/apache/airflow/issues/76425)）。
- 到了後期的 RC（3.4.0 為 RC3），維護者可能請大家先不要回報非關鍵問題，等正式版發佈後再開 issue，並在下一個 patch release（3.4.1）修正。
- Release branch（例如 `v3-4-test`）有收 patch 的截止日。若修正風險太高或來不及充分 review，寧可先在 release branch revert，延到下一版，避免更大的 regression（例如 [#75469](https://github.com/apache/airflow/pull/75469)）。

### Backport 判斷原則

依 2026-02 會議共識：

| 變更類型 | 一般是否 Backport |
| --- | --- |
| Core bug fix／patch | 是 |
| Core feature | 否 |
| Core refactor／optimization | 否 |
| CI dependency bump／GitHub Actions 修正 | 視維護線需要 |
| Breeze 本身 | 通常否，可用 `--use-airflow-version` |
| Provider | 不走 Core 的 backport 流程，透過 Provider 自己發版 |

加入 `backport-to-vX-Y-test` label 後，bot 會建立 backport PR，但仍需要人工 approve 並跑 CI。遇到安全修正、重大 regression 或 release manager 特別指示時，以當下維護政策為準。

### Milestone

- CI 與 Provider 通常不加 Core milestone。
- Core、Helm Chart 等變更要加對應 milestone。
- Core feature／refactor 放入下一個包含該變更的 feature release milestone。
- Core backport 放入對應 patch release milestone。

會議中的 `3.2.0`、`3.1.8` 是當時的例子，不是現行固定值。

## 品質工具與供應鏈安全

- Airflow 已由 `pre-commit` 轉向 Rust 實作的 [`prek`](https://github.com/j178/prek)。
- Airflow 專案自行撰寫了許多 `prek` hooks 作為客製 static checks，用來守住跨模組一致性、檢查同步產物，並避免後續修改逐漸產生 drift。
- 如果某項規則可以透過 unit test 守住，應優先撰寫 unit test，而不是新增 `prek` hook。自訂 hook 更適合 repository-wide、可機械式判定，而且一般測試不容易完整涵蓋的結構性規則。
- 常見品質工作包含 MyPy、Ruff、SQLAlchemy 2 型別遷移、pytest 參數化樣式與 Provider 相容性清理。
- 新增 dependency 時要留意 dependency chain attack；uv 提供 [dependency cooldowns](https://docs.astral.sh/uv/concepts/resolution/#dependency-cooldowns)降低剛發佈惡意版本被立即採用的風險。
- 工具輸出與 CI 通過不能取代語意 review；尤其自動化或 AI 產生的修改仍需人工驗證。

## 重要 AIP 索引

完整清單與正式狀態請查閱 [Airflow Improvement Proposals 官方索引](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/89066602/Airflow+Improvement+Proposals)。下表只整理會議中反覆出現、適合新成員先建立概念的 AIP。

| AIP | 主題 | 與貢獻者的關係 |
| --- | --- | --- |
| [AIP-59](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-59+Performance+tests+framework) | Performance tests framework | 效能變更的可重現 benchmark |
| [AIP-67](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-67+Multi-team+deployment+of+Airflow+components) | Multi-team deployment | 大型組織拆分 Airflow 元件與責任邊界 |
| [AIP-82](https://github.com/apache/airflow/issues/52712) | External Event Driven Scheduling | Common Message Queue 與事件驅動排程 |
| [AIP-90](https://github.com/orgs/apache/projects/508) | Human in the Loop | 人工介入 operator 與 UI |
| [AIP-93](https://cwiki.apache.org/confluence/display/AIRFLOW/%5BDRAFT%5D+AIP-93+Asset+Watermarks) | Asset Watermarks | Incremental processing |
| [AIP-94](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-94+Ability+to+make+use+of+read-only+DB+connections) | Read-only DB connections | Read replica 與資料庫負載 |
| [AIP-95](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-95+Provider+lifecycle+update+proposal) | Provider lifecycle | Provider 治理與支援週期 |
| [AIP-102](https://lists.apache.org/thread/sxnjv27cpm9yr5d0rbqobgvcgmhn7yfd) | AI benchmarks and conformance | AI 能力的可重現 benchmark |
| [AIP-103](https://cwiki.apache.org/confluence/display/AIRFLOW/Draft%3A+AIP-103%3A+Task+State+Management) | Task Store and Durable Execution | 跨 retry 狀態與外部工作的 crash recovery |
| [AIP-108](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Language+Task+SDK+and+the+Language+Coordinator+Layer) | Language Task SDK | Java／Go／TypeScript 等多語言任務與 coordinator |

AIP 的 Draft、Accepted 或實作進度會變動；此表用於建立概念索引，不代表目前狀態。

## 常用名詞

| 名詞 | 說明 |
| --- | --- |
| Core | Airflow 核心套件與服務 |
| Provider | 與外部系統整合、可獨立發佈的套件 |
| Task SDK | Airflow 3 中供 task author／runner 使用的執行介面 |
| Execution API | Task SDK 與 Airflow server 溝通的 API |
| Breeze | Airflow contributor 的開發、測試與環境管理工具 |
| Dag Bundle | Dag 的載入、版本與部署單位 |
| Asset | 可觸發或描述資料相依關係的資料資產概念 |
| Backport | 將已合併到新版本線的修正移植到仍維護的舊版本線 |
| RC | Release Candidate（候選版本），正式版本發佈前供測試、驗證與投票的版本 |
| RM | Release Manager，協調 release 的負責人 |
| PMC | Apache 專案管理委員會成員 |
| Committer | 取得專案 commit 權限並長期參與維護的貢獻者 |

## 尚待持續追蹤的問題

會議提出但未形成定論的題目，可作為研究或 Dev List 討論起點：

- Dag Version 與 Bundle Version 並存時，如何 backfill 多個歷史 Dag 版本。
- `asyncio.sleep` 在長時間 while loop 中的最佳實務。
- 是否補齊 `airflow_metrics.json`，並發展成官方 dashboard。
- Asset watermark 的 metadata、lock 與 incremental processing 語意。
- 從 Trigger DagRun REST API 完整傳遞 trace ID。
- Provider lifecycle、舊版 Core 的 drop 時點，以及各 Provider 的實際支援矩陣。
- Language SDK 範例與 [Airflow Registry](https://airflow.apache.org/registry/) 的整合（需先與 Kaxil 討論）。
- Providers in any Language SDK：非 Python SDK 如何使用 Provider。
- Java SDK 端的 `execution_timeout` 支援（2026-12 會議提到 Java SDK 也要做），以及讓 supervisor 成為唯一計時來源（[#75394](https://github.com/apache/airflow/issues/75394)）。
- Airflow 近期的 CI 發展，以及在自己的 fork repo 上跑 CI 的實際經驗（AIP-120 pilot；會議中等 Andrew 在頻道分享）。
- Language SDK 是否能共用 Python 端設定的自訂 XCom／task state backend，或需要調整 Core 架構。

這些項目可能已在後續完成或改變方向。接手前先搜尋 GitHub、官方文件與 Dev List，確認目前狀態，避免重複提案。

## 附錄

### GSoC 與新貢獻者計畫

Google Summer of Code（GSoC）並非常態活動，但 Airflow 會在參與年度透過它帶新成員進入社群。會議記錄中的專案重點之一，是把 Contributor Docs 建成驗證 Airflow 功能的 source of truth，並將常見驗證流程整理成可供 coding agent 使用的 skills，減少反覆摸索環境所花的時間與 token。

- [Airflow GSoC tracking issue #62500](https://github.com/apache/airflow/issues/62500)
- 申請與討論通常可從 tracking issue、Dev List 與 Slack 的 `#gsoc` 頻道追蹤。
- 正式規則、時程、參與資格與名額每年都會改變，應以當年度公告為準。
