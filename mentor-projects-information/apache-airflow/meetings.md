# Open Source 4 You \- Airflow 中文會議

[**https://opensource4you.tw/airflow/meeting**](https://opensource4you.tw/airflow/meeting)

**官方 Airflow Slack Channel**: [https://apache-airflow-slack.herokuapp.com/](https://apache-airflow-slack.herokuapp.com/)

**[Airflow 中文社群與貢獻知識庫](./README.md)**：依主題整理的版本，建議新成員先讀。

會議當下的筆記寫在 [Google Doc](https://docs.google.com/document/d/1i0xRWXTYc8UFqWGkklnFVQgK8C3NPmAnY7XUKweZCos/edit?tab=t.0)，會後再同步到這裡。

[如果要重新開始從 0 貢獻 Airflow 要怎麼拿到 committer 頭銜](./README.md#如果要從-0-開始貢獻-airflow-要怎麼被看見)

# 2026-12-16

**Go-SDK Example**

* [https://github.com/apache/airflow/issues/79138](https://github.com/apache/airflow/issues/79138)   
* 可以跟 [https://airflow.apache.org/registry/](https://airflow.apache.org/registry/) 整合變成另一個大題目  
  * 不過要先跟社群(Kaxil)討論完再進行  
* Execution Timeout  
  * Java-SDK 也要做  
* 看有沒有熟在 fork repo 跑 CI 的大大分享 Airflow 近期的 CI 發展  
  * 等 Andrew 在頻道分享  
* Providers in any Lang-SDK  
* 在 UI 改 Dag 的可能性？  
  * [https://airflow.apache.org/docs/apache-airflow/stable/security/security\_model.html](https://airflow.apache.org/docs/apache-airflow/stable/security/security_model.html)   
  * Airflow cluster 只信任 DagBundle (e.g. GitHub, S3 上某個 Bucket) 不信任任何 users 來的 Dag  
  * 可以魔改，但從 community 出發不太可能被接受，因為換句話說是可以跑任何 user code，並且並非所有 Airflow cluster 都被部署在企業深處。  
  * 有許多多團隊共用或甚至是可以從 WAN access Airflow Cluster 的 case

# 2026-12-01

**Go-SDK Example**

* Context:  
  * [https://opensource4you.slack.com/archives/C07D4L435B5/p1795879543533329](https://opensource4you.slack.com/archives/C07D4L435B5/p1795879543533329)   
  * [https://github.com/apache/airflow/issues/77731](https://github.com/apache/airflow/issues/77731)   
* Next step  
  * 第一步把 example 跟 e2e fixture 拆開  
  * **每個 example 都變成 dir 內包含 README, [main.go](http://main.go), Dag, Tasks, 等**  
  * 從 docstring generate 成該 dir 的 README \- 生出 mermaid diagram 之類的  
  * **可以開一個 PR 紀錄 ADR (**https://github.com/apache/airflow/tree/main/airflow-core/adr/example**) 列出所有 pattern … 然後再 Dev list 請大家過去 PR 上討論**  
* 分各個等級  
  * 不需要按照各個 Airflow feature 給 example  
  * **所有常見的通用的 workflow pattern \+ 要用哪些 Airflow 的功能實作出來**  
    * 以新用戶的角度出發，不用先了解 Airflow 有哪些 feature，可以從找 pattern 中學到 Airflow 的 feature  
    * 2-3 層 if-else  
    * Dead Letter Queue  
    * Submit Job \+ Durable execution  
    * …  
  * **完整的 Scenario**  
    * 很完整的 storyline  
    * [https://github.com/apache/airflow/issues/52478](https://github.com/apache/airflow/issues/52478)   
* Example from other projects  
  * Beam  
  * Aws-doc–sdk-examples

**Versioning Object Store DagBundle**

* [**https://opensource4you.slack.com/archives/C07D4L435B5/p1795014360468729**](https://opensource4you.slack.com/archives/C07D4L435B5/p1795014360468729)  
* 實作難度：中等，要了解 context：偏難  
* 實作 supports\_versioning \= True

# 2026-11-19

* non-Python SDKs  
  * Go-SDK  
    * 中低難度  
    * 重構 exmple Dag 目前的範例都有點醜、偏向給測試用的情境  
    * 可能可以想一個全新且合理的情境來改寫所有的範例  
  * 新手友善的題目： airflowctl, airflow CLI 從 client 端下手  
* Airflow Meetup with Jarek:  
* 11/23 晚餐聊聊天 \- [https://www.meetup.com/taipei\_py/events/317356353/?slug=taipei\_py\&isFirstPublish=true](https://www.meetup.com/taipei_py/events/317356353/?slug=taipei_py&isFirstPublish=true)  
* 11/24 大家一起寫寫扣 \- [https://www.meetup.com/taipei\_py/events/317356353/?slug=taipei\_py\&isFirstPublish=true](https://www.meetup.com/taipei_py/events/317356353/?slug=taipei_py&isFirstPublish=true)  
* [https://www.meetup.com/taipei\_py/events/317157591/?member\_id=187952302](https://www.meetup.com/taipei_py/events/317157591/?member_id=187952302)

# 2026-11-04

* 測 RC 分享 by Andrew  
  * Loop engineering  
  * Prompt template (somehow like) `/goal Don’t stop until you find critical issue that we should -1 on the dev list`  
  * 在 Claude Code / Codex reset usage 前還有很多 token 會是很好的機會去驗證 RC  
* 目前有的 Good First issues  
  * [https://github.com/apache/airflow/issues/76425](https://github.com/apache/airflow/issues/76425)  
* 3.4.0  
* [https://airflow.staged.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/language-sdks/index.html](https://airflow.staged.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/language-sdks/index.html) 

# 2026-10-23

* Language SDK 底層探討，以 XCom 讀寫路徑延伸，相關的 PRs  
  * [https://github.com/apache/airflow/pull/75184](https://github.com/apache/airflow/pull/75184)   
    * 所有 SDK 都還沒辦法直接寫入 [https://airflow.apache.org/docs/apache-airflow-providers-common-io/stable/xcom\_backend.html](https://airflow.apache.org/docs/apache-airflow-providers-common-io/stable/xcom_backend.html)   
  * [https://github.com/apache/airflow/pull/74869](https://github.com/apache/airflow/pull/74869) – 可以作為 Airflow 執行一個 task 的前置狀態的參考  
    * Additional reference by Benny – [https://hackmd.io/@ADncnP3QT\_G2483zUBoXzA/BkKyHdE6be](https://hackmd.io/@ADncnP3QT_G2483zUBoXzA/BkKyHdE6be)   
  * [https://github.com/apache/airflow/pull/75267](https://github.com/apache/airflow/pull/75267)  
* 

# 2026-09-23

* 非 PR 與 Code review 的貢獻方式（稍微進階，因為需要知道 Airflow 的核心架構）  
* **GitHub、Gmail、Slack 的頭貼與 ID 要一樣**  
* **這邊都是到 GitHub 不會走 Jira**  
* **What is** **Dev List？**  
  * [https://lists.apache.org/list.html?dev@airflow.apache.org](https://lists.apache.org/list.html?dev@airflow.apache.org)  
1. **Release** – Airflow Core (2.x.x, 3.3.1, 3.4.0 ) or Provider (AWS, GCP, xx Database, xx Cloud service, etc), Python Client (Airflow RESTful API Python Client), Language SDKs (Go, Java, TypeScript)  
   1. Release Candidate – 3.4.0-RC1 – 如果沒有出什麼 “大 bug” 就會直接發佈這個 Release Candidate。 但如果有人找出一些這個 RC 版本的大 bug 就會有 RC2, RC3 以此類推  
   2. 會收到新的 RC 的通知 — 大家就可以來找碴  
   3. 什麼樣算需要有新的 RC 的 “大 bug”  
      1. 該 release 要推的 feature 中關鍵路徑的 bug 才算是 (例如 XCom, 3.3.0 Task State Store 在某些設定直接不能用)  
      2. By Wei: 通常上一版沒問題的，這一版出錯都可以-1  
2. **Vote**  
   1. 所有 ASF 專案都很常需要投票  
      1. **在 release 時**  
         1. (binding) \+1 / \-1 — 只有 PMC member 才算 binding,  
         2. (non-binding)  \+1 / \-1 — 歡迎所有貢獻者一起投票，測試  
      2. **在 AIP 投票時**  
      3. (binding) \+1 / \-1 — 只有 PMC member / Committer 才算 binding  
      4. (non-binding)  \+1 / \-1 — 歡迎所有貢獻者一起投票表達想法  
   2. 例如要不要 Release, 測試 RC  
3. **Discuss**  
   1. 某個 PR 要引入大功能、討論 AIP 的 concern 等  
      1. 了解關鍵架構後提供想法參與討論  
      2. 很明顯可以看到大家思考的深度對於工程問題的看法  
      3. 會很容易被大佬看見  
   2. 社群治理(如 [https://opensource4you.slack.com/archives/C07D4L435B5/p1790011815529109](https://opensource4you.slack.com/archives/C07D4L435B5/p1790011815529109) – 要限制大家只能有 5 個 opening PRs)  
   3. 新的 provider  
        
4. **要如何訂閱 Dev List** – 按照 [https://airflow.apache.org/community/](https://airflow.apache.org/community/) 的 “Join the Dev list”   
5. **如何寄參與 Dev List 上的討論串** – Gmail, “Reply All” 過 5-10 分鐘到 [https://lists.apache.org/list.html?dev@airflow.apache.org](https://lists.apache.org/list.html?dev@airflow.apache.org) 網站上看有沒有自己的回覆  
6. **如何在 Dev List 上開一個新的討論串** – Gmail, 直接寄信給 [dev@airflow.apache.org](mailto:dev@airflow.apache.org)  
* **What is AIP?**  
  * [**https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/89066602/Airflow+Improvement+Proposals**](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/89066602/Airflow+Improvement+Proposals)  
    * 非常重大與 Users 直接相關的 feature  
    * 很可能會有 breaking change  
    * Why, How, What, 端對端的改變 (各個 model 的寫入與讀取路徑）  
    * 可以學到非常多 Airflow 核心機制與未來方向  
* **官方 Slack 頻道**  
  * 按照 [**https://airflow.apache.org/community/**](https://airflow.apache.org/community/) “Join the community on Slack”

  By Wei:

  * Slack有個問問題的地方，也可以去回  
    * 因為大家都不想回，你去回就會被注意到  
      * \#new-contributors 和 \#contributors 很適合大家練習去幫忙其他 contributor code review  
      * 回答 \#user-troubleshooting 上的問題  
  * 有一些人會去監控（？）CI CD failure，那個也可以去修  
    * [https://apache-airflow.slack.com/archives/C015SLQF059](https://apache-airflow.slack.com/archives/C015SLQF059)  
      * 一半會是 package dependencies issue ( A packge 發了新版本，有 breaking change，prod code 就掛了)  
      * 可以偶爾修，但不建議只做這個作為主要貢獻  
      * 如果自己的 PR 遇到“真的毫不相關的 CI failure” 可以過來看看，再順手修  
        * Tips by Andrew: 遇到 flaky CI failure 可以切成 draft 再重開 就會自己重跑 CI

# 2026-08-31(airflow summit day 1\)

# 2026-08-14

* Taming AI workloads in Apache Airflow  
  * defer=True, teardown, 3.3.0 introduces `trigger.on_kill`

# 2026-07-28

* 有趣的 PR – [Reduce task success asset registration lock contention- \#66854](http://github.com/apache/airflow/pull/66854)  
* [Add AssetEventSensor to standard provider- \#70225](http://github.com/apache/airflow/pull/70225) \- Doesn’t make sense to Wei

# 2026-07-15

* **社群目前主推的方向**  
  * **Lang-SDK (Java, Go, TypeScript SDK)**  
    * 目前可以做的 Hardening (請 AI 找 Bug  
    * 都是目前 A 社在推方向，所以這邊的 PRs 都一定會上車  
  * **Common AI provider**  
    * [**https://airflow.apache.org/docs/apache-airflow-providers-common-ai**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai) **(user docs)**  
    * [**https://github.com/apache/airflow/tree/main/providers/common/ai**](https://github.com/apache/airflow/tree/main/providers/common/ai) **(codebase)**  
    * **是近期主推、也很新、能見度高的 feature 之一，算蠻適合貢獻的方向**  
    * **目前主要是 Kaxil (Apache Airflow Rank 2\) PMC 大大在顧**  
  * **AirflowCTL (把所有相對應有的 Core REST API 都在 CTL 有一個 command)**  
    * 這邊只有 [@bugraoz93](https://github.com/bugraoz93) 大大會看  
    * 這個不算是 A 社在推方向，所以所有 CTL release 進度都取決於 B 大  
* **PR review 週試辦**  
* PRs from Jason  
  * [Clarify logging\_config\_class contract and document REMOTE\_TASK\_LOG \#67104](http://github.com/apache/airflow/pull/67104) \-- adds a warning, docs, and docstrings clarifying the logging setup contract; should close 3 open issues.  
  * [Guard 2 to 3+ migration against custom Dag bundle configs using startup-based initialization \#63185](http://github.com/apache/airflow/pull/63185) \-- fixes flaky errors during 2.x to 3.0+ upgrades when a non-default Dag bundle name is configured.  
  * [Add streaming task log support to KubernetesExecutor \#69300](http://github.com/apache/airflow/pull/69300) \-- makes API-server reads of running k8s executor task logs over 11x faster by streaming.  
  * [Add running\_pod\_log\_lines config option to KubernetesExecutor \#69301](http://github.com/apache/airflow/pull/69301) \-- makes the k8s executor's max tail line count configurable (unblocked by \#69300), so large logs no longer OOM the API server.  
  * [Deliver the per-run log ID template to workers via TIRunContext \#69688](http://github.com/apache/airflow/pull/69688) \-- the core \+ task-sdk change needed for the Elasticsearch/OpenSearch providers to respect the log ID template resolved before the task runs.  
* From Henry  
  * [https://github.com/apache/airflow/pull/68682](https://github.com/apache/airflow/pull/68682)  
  * https://github.com/apache/airflow/pull/68616  
  * [https://github.com/apache/airflow/pull/67911](https://github.com/apache/airflow/pull/67911)  
  * [https://github.com/apache/airflow/pull/67323](https://github.com/apache/airflow/pull/67323)  
  * [https://github.com/apache/airflow/issues/65587](https://github.com/apache/airflow/issues/65587)

* PRs from PoAn  
  * [Fix @asset reserved keys with default value](https://github.com/apache/airflow/pull/69642#top)  
  * [Add airflowctl tasks clear command](https://github.com/apache/airflow/pull/69320#top)  
  * [Add airflowctl tasks states-for-dag-run command](https://github.com/apache/airflow/pull/69366)  
  * [Add airflowctl tasks failed-deps command](https://github.com/apache/airflow/pull/69397#top)  
  * [\[AIP-94\] airflowctl jobs: add check command](https://github.com/apache/airflow/pull/68534#top)  
  * [Split airflowctl dags state argument into run\_id and \--logical-date](https://github.com/apache/airflow/pull/69915#top)  
* PRs from Vic  
  * [Speed up repeated latest Dag lookups](https://github.com/apache/airflow/pull/69815)  
  * [Avoid Vertex AI Feature Store system Dag import timeout](https://github.com/apache/airflow/pull/69823)  
  * [Reduce scheduler memory for asset-triggered Dag runs](https://github.com/apache/airflow/pull/69849)  
  * [Fix documented Breeze selective checks command](https://github.com/apache/airflow/pull/69861)  
  * [Fix google gke system dag deprecations](https://github.com/apache/airflow/pull/69876)  
* PRs from Andrew  
  * [Fix short-read handling in task-sdk IPC framing](https://github.com/apache/airflow/pull/69253)  
  * [Preserve AirflowTaskTimeout when timeout logging fails](https://github.com/apache/airflow/pull/69713)  
  * [Validate Dag and task IDs in the Java SDK](https://github.com/apache/airflow/pull/69937)  
  * [Validate Dag and task IDs in the Go SDK](https://github.com/apache/airflow/pull/69965)  
  * [Fix deadlock when concurrent tasks queue the same asset's downstream dags](https://github.com/apache/airflow/pull/70128)   
  * [Fix mapped tasks does not validate task\_id](https://github.com/apache/airflow/pull/70135)  
* PRs from Aaron  
  * 簡單級，應該可以放心merge  
    * [https://github.com/apache/airflow/pull/69893](https://github.com/apache/airflow/pull/69893)  
      * 一個顯而易見的邏輯錯誤  
      * 給定 input 以及 tolerance 可以計算上下界的函數  
      * 例如 input=100, tolerance=0.1  
      * 要算出 lower=100 \* (1 \- 0.1)，upper=100 \* (1 \+ 0.1)  
      * 但當 input \= \-100 時會發生數學不合理的bug  
      * 變成 lower \= \-100 \* (1 \- 0.1)，upper \= \-100 \* (1 \+ 0.1)  
    * [~~https://github.com/apache/airflow/pull/69810~~](https://github.com/apache/airflow/pull/69810)  
      * ~~用戶使用 \`airflow dags reserialize\` 發生他不預期的結果~~  
      * ~~但我覺得是他使用錯誤，因此更新文件，說明正確用法~~  
  * 中等以上，需要看一眼  
    * 下次再給

# 2026-07-01

* [https://lists.apache.org/thread/x0lznm4korqdc5o1dmpf2v050o9vr2tl](https://lists.apache.org/thread/x0lznm4korqdc5o1dmpf2v050o9vr2tl) – 恭喜 Henry 變成 committer\!\!\!   
* **Common AI provider**  
  * [**https://airflow.apache.org/docs/apache-airflow-providers-common-ai**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai) **(user docs)**  
  * [**https://github.com/apache/airflow/tree/main/providers/common/ai**](https://github.com/apache/airflow/tree/main/providers/common/ai) **(codebase)**  
  * **是近期主推、也很新、能見度高的 feature 之一，算蠻適合貢獻的方向**  
  * **目前主要是 Kaxil (Apache Airflow Rank 2\) PMC 大大在顧**  
* **有關 Core & Provider 的一些 convention**  
  * Provider release cycle: 每週一次、以 batch 的形式  
  * Provider 會先 release 對還沒有 unreleased core 的 patch  
    * 這樣的話 core release 時就已經有 provider 的 patch 了  
  * [https://github.com/apache/airflow/pull/69015](https://github.com/apache/airflow/pull/69015)  
  * **Common AI \-\> Pydantic AI**  
  * **Common provider \-\> Common IO (object store, Asset), Common compat (internal provider):** e.g. 3.0.0 `airflow.configuration.conf` , 3.1.0 `airflow.sdk.conf`  
    * 1\. Try / catch  
    * 2\. If AIRFLOW\_V\_3\_3\_PLUS … else … / and if AIRFLOW\_V\_3\_2\_PLUS  
    * Common compat \-\> `airflow.provider.compat.conf`

# 2026-06-09

* [https://lists.apache.org/thread/g34gx1tv8slorfy9hw7ks8wkkk86nxq0](https://lists.apache.org/thread/g34gx1tv8slorfy9hw7ks8wkkk86nxq0) – Airflow should not create PR using AI  
* [https://lists.apache.org/thread/p5nw74h3oshn683kypg05rq0sz18z0gw](https://lists.apache.org/thread/p5nw74h3oshn683kypg05rq0sz18z0gw) – 也要好好 review committer / PMC 的 PRs  
* [https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Language+Task+SDK+and+the+Language+Coordinator+Layer](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Language+Task+SDK+and+the+Language+Coordinator+Layer)  
* Subprocess coordinator: [https://github.com/apache/airflow/blob/main/task-sdk/src/airflow/sdk/coordinators/\_subprocess.py\#L355](https://github.com/apache/airflow/blob/main/task-sdk/src/airflow/sdk/coordinators/_subprocess.py#L355)  
* JavaCoordinator: [https://github.com/apache/airflow/blob/6132261fb49e6ffd46846b6c4cee9832fc472b96/task-sdk/src/airflow/sdk/coordinators/java/coordinator.py\#L170](https://github.com/apache/airflow/blob/6132261fb49e6ffd46846b6c4cee9832fc472b96/task-sdk/src/airflow/sdk/coordinators/java/coordinator.py#L170)  
* 

# 2026-04-08

* **3.2 Release \!\!\!** [https://airflow.apache.org/blog/airflow-3.2.0/](https://airflow.apache.org/blog/airflow-3.2.0/)  
* 好用的 Vibe Coding 工具推薦：[https://github.com/slopus/happy](https://github.com/slopus/happy)  
* 避免 Dependency Chain Attack: [https://docs.astral.sh/uv/concepts/resolution/\#dependency-cooldowns](https://docs.astral.sh/uv/concepts/resolution/#dependency-cooldowns)  
* Review TODO: [https://github.com/apache/airflow/pull/64054/changes](https://github.com/apache/airflow/pull/64054/changes)

# 2026-03-25

* GSoC Update  
  * [https://github.com/apache/airflow/issues/62500](https://github.com/apache/airflow/issues/62500)  
  * Contributor Docs as Source of Truth 不單純只以 Breeze CLI  
    * 因為 `uv run –project <project> pytest …` 也可以跑的動很多 unit tests 沒有一定要在 Breeze 才能跑  
  * Project 要解決的痛點：Agent 花了很多時間 & Token 才 figure out 正確驗證某個 feature / patch 的正確性  
  * 要加的 Skills 理論上要可以避免以上的 interation，透過 Skiils 讓 Agent 變得”聰明”  
* 目前有多少人申請 GSoC  
  * [https://github.com/apache/airflow/issues/62500](https://github.com/apache/airflow/issues/62500) 上有留言的這些人  
  * [Airflow Slack \#gsoc](https://apache-airflow.slack.com/archives/CSC0FLNJF) 的這些人  
  * 當然還有很多私下做的人  
* 用魔法對付魔法：用 AI 對付 AI  
  * [breeze pr auto-triage](https://github.com/apache/airflow/blob/67ec9552d8e44408c43f17df68d8ba327969065e/dev/breeze/src/airflow_breeze/commands/pr_commands.py#L6340) TUI 讓 committers 來 review / 過濾所有 PR  
  * 沒過 CI 都 mark 成 Draft  
* New Airflow Improvement Proposal  
  * [AIP-103: Task State Management](https://cwiki.apache.org/confluence/display/AIRFLOW/Draft%3A+AIP-103%3A+Task+State+Management)

# 2026-03-12

一些跟 Execution API 為什麼需要做 Versioning / 加 Migration 的原因：

這邊的 Client 是指 TaskSDK，Server 是指 Execution API

因為採用 Client / Server 分離架構  
Server 會透過 Client 的 request payload 來知道 Client 相對應的 Data Model 版本  
才能回傳對 Client 是 compatible 的 response

e.g. v1 還沒 run\_after, v2 有 run\_after, v3 把 run\_after 改名成 ran\_after  
Execution API Server 要同時 serve 有 v1\~v3 的 Client  
要如何讓各個 Client 都拿到 compatible 的 response

Airflow 這邊的做法是採用 Stipe-like versioning 來達到

* https://stripe.com/blog/api-versioning  
* https://github.com/zmievsa/cadwyn

# 2026-02-25

* **Airflow GSoC Project ?\!**  
  * [https://lists.apache.org/thread/q5f6j3xj90h82qhwjmpd49js4nnhfhxy](https://lists.apache.org/thread/q5f6j3xj90h82qhwjmpd49js4nnhfhxy)  
  * 多少獎金：[https://developers.google.com/open-source/gsoc/help/student-stipends](https://developers.google.com/open-source/gsoc/help/student-stipends)  
* **News**  
  * AI-slop prevention: [https://lists.apache.org/thread/xo6rsg3csmdtqw9s74t6mzkzsddxdbcq](https://lists.apache.org/thread/xo6rsg3csmdtqw9s74t6mzkzsddxdbcq)  
  * [AGENTS.md](http://AGENTS.md) refactor: [New: AGENTS.md overhaul \+ Copilot catches AI-slop PRs automatically](https://lists.apache.org/thread/szygtjs2t7mb6c2kk4zjygslxf0d4od8)  
  * [Official Airflow Provider Registry](https://lists.apache.org/thread/7n4pklzcc4lxtxsy9g69ssffg9qbdyvb)  
  * [\[DISCUSS\] AIP-102: Reproducible Benchmarks and Conformance for AI Capabilities](https://lists.apache.org/thread/sxnjv27cpm9yr5d0rbqobgvcgmhn7yfd)  
* **近期可以貢獻的題目**  
  * [**\[CONTRIBUTION OPPORTUNITY\] Migrating provider connection UI metadata to YAML**](https://lists.apache.org/thread/nvpzhvbhlfmyr7sjvwnr8yhb8z991yp6)  
  * [**Multi-team \- Testing**](https://lists.apache.org/thread/pw0kxyp1ol7hbl611st8wqn581jr8t9o)  
* **PR Review**  
  * [Add async connection testing via ExecutorCallback dispatch to workers](https://github.com/apache/airflow/pull/62343)  
  * [Executor Synchronous callback workload](https://github.com/apache/airflow/pull/61153)  
* **討論事項**  
  * `asyncio.sleep` in while loop 的 best practice?  
  * [https://opensource4you.slack.com/archives/C07D4L435B5/p1772014026585739](https://opensource4you.slack.com/archives/C07D4L435B5/p1772014026585739)

# 2026-02-11

* **近期可以貢獻的題目**  
  * 剛 release `3.1.7` 多出來的 bugs  
  * [AIP-82: Add common messaging system providers \#52712](https://github.com/apache/airflow/issues/52712)  
    * Amazon Kinesis  
    * Amazon MSK  
    * Azure Message Bus \- CommonMessageQueue Interface  
* **Merge PR 前的檢查事項**  
  * **Backport**: 什麼時候要加 `backport-to-vX-Y-Z` 的 label?  
    * **For Core:**  
      其實就只有 Patch 和 CI 需要 backport 就好

    任何 Feature, Refactor 都不用 Backport  
      	假設是 optimization 那也屬於 Refactor 所以不用 Backport

* **For CI**:  
  也只有 Bump dependencies 或 GitHub Action 相關的改動需要 backport

  主要就讓 v3-1-test CI 跑得過然後跟 main 講量一致就行

  Breeze 本身都不用，因為本身就可以用 `--use-airflow-version`

  * **For Provider:**

			不用

* **Milestone**: 除了 CI / Provider 都要加 (e.g. Core, Helm Chart)  
  * **For Core** 且 **New Feature / Refactor**:  
    加到 **Major / Patch** 的 Milestone

    對 2 升 3 來說: 加到 `3.0.0` 的 Milestone

			對現在來說 (stable 3): 加到 `3.2.0` 的 Milestone

* **For Core** 且 **Backport**:  
  加到 **Patch** 的 Milestone

			對現在來說 (stable 3): 加到 `3.1.8` 的 Milestone

# 2026-01-28

* **Airflow 的未來（？**  
  * [https://www.astronomer.io/blog/localized-orchestrators-will-lock-you-out-of-enterprise-ai/](https://www.astronomer.io/blog/localized-orchestrators-will-lock-you-out-of-enterprise-ai/)  
  * [https://www.astronomer.io/airflow/3/](https://www.astronomer.io/airflow/3/) \-\> TaskSDK \-\> 更多語言 \-\> 之後的 Dag 形勢更多元 (更多 users ?)   
  * [https://www.linkedin.com/posts/alighodsi\_this-post-explains-why-weve-seen-massive-activity-7404906254503993345-XyGJ/](https://www.linkedin.com/posts/alighodsi_this-post-explains-why-weve-seen-massive-activity-7404906254503993345-XyGJ/)  
  * [Provider lifecycle policy](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-95+Provider+lifecycle+update+proposal)  
  * 語言 v.s. VM  
  * Data OS  
* **乖乖地用 AI**  
  * [https://github.com/apache/airflow/commit/aff8252c49884ccc96a237723b574c4506590007?fbclid=IwY2xjawPmuk9leHRuA2FlbQIxMABicmlkETFLNkQ3NlR3Q0NFRVJYaGZlc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHogSpsf9pfkeEsyRt3klXy1yrGGCnMY\_9t4epamA-pL96AO-eBVvfCsx3exK\_aem\_J8QgEfxbQnPdS7QwdKSEKg](https://github.com/apache/airflow/commit/aff8252c49884ccc96a237723b574c4506590007?fbclid=IwY2xjawPmuk9leHRuA2FlbQIxMABicmlkETFLNkQ3NlR3Q0NFRVJYaGZlc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHogSpsf9pfkeEsyRt3klXy1yrGGCnMY_9t4epamA-pL96AO-eBVvfCsx3exK_aem_J8QgEfxbQnPdS7QwdKSEKg)  
  * [https://github.com/apache/airflow/pull/60557\#event-22294191678](https://github.com/apache/airflow/pull/60557#event-22294191678)  
  * [https://github.com/apache/airflow/pull/60761\#event-22294188078](https://github.com/apache/airflow/pull/60761#event-22294188078)  
  * [https://github.com/apache/airflow/blob/e06164776fca28d2bc727396de80a7c6f4c069be/.github/PULL\_REQUEST\_TEMPLATE.md\#L22-L32](https://github.com/apache/airflow/blob/e06164776fca28d2bc727396de80a7c6f4c069be/.github/PULL_REQUEST_TEMPLATE.md#L22-L32)  
* **近期可以貢獻的題目**  
  * [Flaky tests](https://github.com/orgs/apache/projects/403) x N  
  * [i18n Slack Bot](https://lists.apache.org/thread/btpkk2y00b8ybnv5sgnm1fw40q3g3vdj) x 1  
  * Stale PRs  
    * API \<-\> Frontend Filters  
    * UI E2E tests  
    * [Test(UI): Add E2E test for Calendar tab functionality \#60436 API](https://github.com/apache/airflow/pull/60436)  
    * [Add consuming and producing asset filters on list DagRuns \#56022](https://github.com/apache/airflow/pull/56022)  
    * 優化 start-airflow pnpm, compile UI assets 的段落

### 如何測試別人的 PR 到底有沒有 Work ?

1. `gh pr checkout xxx`  
2. 如果只有改 Core/SDK/ Breeze itself \-\> `breeze start-airflow –backend postgres` (不用其他 flags )  
3. 如果是改 Provider (或同時改 Core \+ Provider) \-\> 按照下方的 Compatibility testing …

### Compatibility testing across different Airflow Core versions

1. 需要寫一個真的有使用到 PR 內新增、改動到 feature 的 Dag 然後放在 `<your-airflow-project-root>/files/dags`

2. 用 `breeze start-airflow …` 跑起整個 Airflow，並從 UI 實際 trigger Dag 看有沒有如預期 ( 以 [https://github.com/apache/airflow/pull/60810](https://github.com/apache/airflow/pull/60810) 來說，就是看透過 TriggerDagRunOperator tigger 的 DagRun 有沒有顯示 note )

3. 需要跑 3 個版本的 ( 未來要 release 的主版本號、目前最新的主版本號、目前最新的上一個主版本號 ）  
* 該 PR 的版本: `breeze start-airflow --use-airflow-version 60810 --backend postgres --mount-sources providers-and-tests`  
* 3.1.6 : `breeze start-airflow --use-airflow-version 3.1.6 --backend postgres --mount-sources providers-and-tests`  
* 2.11.0 : `breeze start-airflow --use-airflow-version 2.11.0 --backend postgres --mount-sources providers-and-tests`  
* `Note: --use-airflow-version owner/repo:branch`  
  * `uv pip install git+https://… (in container)`  
    * `docker exec (env, cmd)`

# 2026-01-14

* `breeze ci selective-check` stdout 跟 stderr 混在一起  
* `area:xxx` label (由 boring-cyborg Bot 標的) 沒有在 Selective Check 的判斷內 ( 可能需要到 dev mailing list 討論 & 更詳細檢查 Selective Checks Rules )  
* PR Labels:  
  * [https://github.com/apache/airflow/pulls?q=is%3Aopen+is%3Apr+label%3Aarea%3Adev-env](https://github.com/apache/airflow/pulls?q=is%3Aopen+is%3Apr+label%3Aarea%3Adev-env)  
  * [https://github.com/orgs/apache/projects/403](https://github.com/orgs/apache/projects/403)  
* Selective Checks Rules:  
  * [https://github.com/apache/airflow/blob/26a9d3b81b1d514ac00476885ba29676cd8f27e6/dev/breeze/src/airflow\_breeze/utils/selective\_checks.py\#L448](https://github.com/apache/airflow/blob/26a9d3b81b1d514ac00476885ba29676cd8f27e6/dev/breeze/src/airflow_breeze/utils/selective_checks.py#L448)  
* 3.2 ETA: March release  
* 3.3 \-\> ???  
* AI Proposal: [https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=406618285](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=406618285)  
* AI.rflow

# 2025-12-31

* **在 Kubernetes 開發 Airflow  的聖誕禮物**  
  * 不確定有沒有在社群的但是來自台灣的 [Aaron 大大](https://github.com/nailo2c)  
  * 增加了 [breeze k8s dev](https://github.com/apache/airflow/pull/59747) cmd 讓大家可以一鍵設定 Airflow 在 k8s 的開發環境  
  * 透過 [Skaffold](https://github.com/GoogleContainerTools/skaffold) 搭配 [Hot Reload CLI Flag](https://github.com/apache/airflow/pull/57741) 同步 host 的 airflow source code 和 dags 到 pods  
  * 不用每次重新測試都需要重 build \+ upload image 到 k8s  
  * 加速在 k8s 內迭代測試效率超過 10 倍！  
* **Airflow 官方文件的聖誕禮物**  
  * [官方文件](https://airflow.apache.org/)現在支援 Dark Mode！ 大家在看文件時不用特別開 Dark Reader 了  
  * 感謝 [Kaxil 的幫忙](https://github.com/apache/airflow-site/pull/1270)  
* **Airflow 社群的聖誕禮物**  
  * [New committers: David Blain, Dheeraj Turaga, Yeonguk Choo / New PMC member: Shahar Epstein](https://lists.apache.org/thread/r26yrozgnqny2dt82ptx05bxrdjoq3hp)  
  * 多了 3 位 Committer 和 1 位 PMC Member \!  
  * ( Airflow 真的是很友善的社群, 這是今年的第二波提名 )  
* **近期的 Good First Issues**  
  * 前幾天提的：[解決 Public Interface Expose Sensitive Values](https://github.com/apache/airflow/issues/59838) (但目前都被 assigned 完 )  
  * 今天多開的：解決 Core 升級 SQLA ORM 到 2.0, [所以 Provider 也要升級 2.0](https://github.com/apache/airflow/issues/59895) (還有 10 來個可以做！）

# 2025-12-03

* **近期可以貢獻的題目**  
  * e2e test cases:  
    * Playwright  
    * Airflow\_e2e\_tests  
  * OpenAI Airflow Submit 錄影  
    * [https://www.youtube.com/watch?v=VoXTY\_Xc4bE](https://www.youtube.com/watch?v=VoXTY_Xc4bE)  
  * \[WIP\] Add "persist\_xcom\_through\_retry" Parameter to Airflow Operators  
    * [https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=399278333](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=399278333)  
  * 

# 2025-11-05

* **近期可以貢獻的題目**  
  * **Mypy Improvement**  
    * [Sqlalchemy 2 migration \- Fix MyPy type errors in core Airflow \#56735](https://github.com/apache/airflow/issues/56735)  
    * [Sqlalchemy 2 migration \- Fix MyPy type errors in providers \#56738](https://github.com/apache/airflow/issues/56738)  
    * 改 Pydantic 的 schema 不要 list(...) copy  
  * [PT006 Rule](https://github.com/apache/airflow/pulls?q=is%3Apr+is%3Aopen+PT006): 修 parametrize 的 style  
  * 研究 Ruff Rules: e.g. [\#57700](https://github.com/apache/airflow/pull/57700/files#diff-50c86b7ed8ac2cf95bd48334961bf0530cdc77b5a56f852c5c61b89d735fd711)  
* **Breeze** start-airflow 支援 airflow-sementic-verison / pr-number / `owner/repo:branch`  
  * `breeze start-airflow --backend postgres --load-example-dags --mount-sources providers-and-tests --use-airflow-version 57665`  
* **Breeze** Observability  
  * scripts/ci/docker-compose/integration-\<name\>.yml  
  * `breeze start-airflow --backend postgres --integration otel`  
* **Airflow** Observability  
  * Core PR: [https://github.com/apache/airflow/pull/43941](https://github.com/apache/airflow/pull/43941)  
    * 有改 TI Table 的 column ( add trace\_id )  
  * TODO Feature:  
    * 從 Trigger dagRun 的 Rest API (FastAPI) 傳 trace\_id  
      * ( 目前還沒有 issue, 可以自己開 )  
  * 可以討論的:   
    * 要不要把 airflow\_metrics.json 做完整  
      * e.g. CPU, Mem, Disk, Network I/O, Swap  
      * 甚至變成 official dashboard (?  
      * scripts/ci/docker-compose/grafana/volume/dashboards/airflow\_metrics.json  
    * 加更完整的 Metrics ?  
      * [https://github.com/apache/airflow/pull/52815](https://github.com/apache/airflow/pull/52815)  
      * search `Stats.gauge`  
    * 

# 2025-10-22

* **近期可以貢獻的題目**  
  * [Sqlalchemy 2 migration \- Fix MyPy type errors in core Airflow \#56735](https://github.com/apache/airflow/issues/56735)  
  * [Sqlalchemy 2 migration \- Fix MyPy type errors in providers \#56738](https://github.com/apache/airflow/issues/56738)  
* [https://airflowsummit.org/](https://airflowsummit.org/)   
  * 包含 OpenAI, Anthropic 等公司的分享  
  * 之後會有 Side \+ Youtube 出來  
* Big Tech 都怎麼用 Airflow (2024 年的 side, 2025 年還沒出來)  
  * Uber: [https://airflowsummit.org/sessions/2024/evolution-of-airflow-at-uber/](https://airflowsummit.org/sessions/2024/evolution-of-airflow-at-uber/)  
    * Read Replica Proposal  
    * [https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-94+Ability+to+make+use+of+read-only+DB+connections](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-94+Ability+to+make+use+of+read-only+DB+connections)  
  * LinkedIn: [https://airflowsummit.org/sessions/2024/linkedin-s-continuous-deployment/](https://airflowsummit.org/sessions/2024/linkedin-s-continuous-deployment/)  
  * GCP Cloud Composer:   
    * [https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-59+Performance+tests+framework](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-59+Performance+tests+framework)  
    *   
* AWS OSS Airflow Team:  
  * [https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-67+Multi-team+deployment+of+Airflow+components](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-67+Multi-team+deployment+of+Airflow+components)  
  * [https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=323488182](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=323488182)  
  *   
* Uber Data Engineering Team  
* **明天有 Airflow Dev Call**  
  * [https://apache-airflow-slack.herokuapp.com/](https://apache-airflow-slack.herokuapp.com/)  
  * [https://apache-airflow.slack.com/archives/C07813CNKA8/p1761102066043509](https://apache-airflow.slack.com/archives/C07813CNKA8/p1761102066043509)  
* Airflow IDE  
  * [www.astronomer.io/docs/astro/ide-overview](http://www.astronomer.io/docs/astro/ide-overview)

# 2025-09-24

* [Annual Airflow Survey](https://astronomer.typeform.com/airflowsurvey25)  
* [\[Discuss\] Improving Airflow UI Testing Coverage](https://lists.apache.org/thread/hpbbmo2tokj6zzc9044vc66tdqcnbrjd)  
  * 加上前段測試覆蓋率的工具  
  * 增加測試覆蓋率  
* [\[DISCUSS\] Retry on parsing file in task runner](https://lists.apache.org/thread/0jxr0n8178rs8plogqzt4vc2nsrntfb2)  
  * Dag Bundle  
* Provider lifecycle  
  * [\[DISCUSS\] Updated Provider governance process](https://lists.apache.org/thread/qrv0j4dxp2yg09gds40vh49dhkbrj5q9)  
  * [Proposal on Confluence](https://cwiki.apache.org/confluence/display/AIRFLOW/Provider+lifecycle+update+proposal)  
* Copilot Translation Framework  
  * [https://news.apache.org/foundation/entry/ai-and-open-source-expanding-apache-airflows-global-impact-through-collaboration](https://news.apache.org/foundation/entry/ai-and-open-source-expanding-apache-airflows-global-impact-through-collaboration)  
  * 大家一起當 Prompt Engineers  
    * (global prompt) DAG \-\> Dag  
    * ()  
  * [Integrate Copilot for Automated Language Translation \#55917](https://github.com/apache/airflow/pull/55917)  
  * FastAPI Example  
    * [https://github.com/fastapi/fastapi/pull/13937/files](https://github.com/fastapi/fastapi/pull/13937/files)  
* [(PyCon TW 2025 Talk \- Sebastien) Apache Airflow: Synchronizing Datasets across Multiple instances](https://tw.pycon.org/2025/zh-hant/conference/talk/350)  
  * [簡報](https://speakerdeck.com/sebcr/apache-airflow-synchronizing-datasets-across-multiple-instances)

# 2025-08-27

* [PR of the Month 2025 Aug](https://lists.apache.org/thread/gpr5jcd69mh50vy61b3j1c7pc9b525b7)  
  * By Guan-Ming (冠銘)  
    * [PR\#51667: Add Gantt chart view](https://github.com/apache/airflow/pull/51667)  
    * [PR\#53035: Add UI for human in the loop operators](https://github.com/apache/airflow/pull/53035)   
  * By Roy-Lee (喆宸)  
    * [PR\#54252: Add Calendar view for Dag](https://github.com/apache/airflow/pull/54252)  
  * Others  
    * [PR\#54210: Add filtering support to Audit Log view](https://github.com/apache/airflow/pull/54210)  
    * [PR\#54769: Ensure that Connection extra can get masked without causing an](https://github.com/apache/airflow/pull/54769)  
      [error](https://github.com/apache/airflow/pull/54769)	  
* [Improve filtering support in Airflow 3.x UI Views \#53040](https://github.com/apache/airflow/issues/53040)  
* [3.1 launch, Deadline Alerts, and a call for help](https://lists.apache.org/thread/fsrglm251m0kdmlmftz9xg98746wrs7d)  
  * Email, Slack, HTTP Notifier  
  * [https://github.com/apache/airflow/pull/53831/files\#diff-62418653ac23f347c9a9e418c08286626ae36290c44dc72ce3b49f2bdebd972e](https://github.com/apache/airflow/pull/53831/files#diff-62418653ac23f347c9a9e418c08286626ae36290c44dc72ce3b49f2bdebd972e)  
  * Search “Notifier”  
    * AWS Chime, SNS, SQS  
    * Apprise  
    * Jira  
    * Discord  
    * OpsGenie  
    * PagerDuty  
    * Slack \-\> Done in \#5381  
    * SMTP (Email)  
  * 回信  
    * Title: 3.1 launch, Deadline Alerts, and a call for help  
    * Cc: 人  
* Incremental Processing (?)  
  * [\[DRAFT\] AIP-93 Asset Watermarks](https://cwiki.apache.org/confluence/display/AIRFLOW/%5BDRAFT%5D+AIP-93+Asset+Watermarks)  
  * Lock  ?  
  * Asset ( field, extra \-\> store timestamp metadata ) ?  
* New Common Queue Interface

# 2025-08-13

* News  
  * [Airflow 3.0.4 release](https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html#airflow-3-0-4-2025-08-08)  
  * Switch [`pre-commit`](https://github.com/pre-commit/pre-commit) to [`prek`](https://github.com/j178/prek) ( RIIR version ) [\#54258](https://github.com/apache/airflow/pull/54258)  
* Airflow Version Management  
  * main \-\> 3.1.x （還沒發行）  
  * 3.0.x \-\> `v3-0-test`   
  * 3.0.4 ( released 完的 ) \-\> `v3-0-stable`   
  * 什麼時候會 Drop 舊的主版本號  
    * [https://airflow.apache.org/docs/apache-airflow/stable/installation/supported-versions.html](https://airflow.apache.org/docs/apache-airflow/stable/installation/supported-versions.html)  
* 向後移植（Backport）  
  * 加上 `backport-to-v3-0-test` tag 就會由 bot 自動發 PR  
  * 但還是需要人工 approve \+ 跑 CI  
* Providers Release Management  
  * 以 Batch 的形式來 release  
  * 有 50-100 個 Provider PRs merged 後發版  
  * [Status of testing Providers that were prepared on August 07, 2025 \#54209](https://github.com/apache/airflow/issues/54209)  
* 版本相容介面（Compatible Interface ）  
  * Code Level \-\> if / else with `AIRFLOW_V_3_0_PLUS` ( `get_base_airflow_version_tuple() >= (3, 0, 0)` )  
  * Package Dependency Level \-\> **constraint file**  
* 如何測試第三方服務與版本相容介面  
  * [https://github.com/apache/airflow/pull/53821\#issuecomment-3172693426](https://github.com/apache/airflow/pull/53821#issuecomment-3172693426)  
* Term **RM** \-\> Release Manager, e.g. AWS 的 [@eladkal 大大](https://github.com/eladkal)

# 2025-07-16

* 近期的 **Good First Issue**   
  * [Cleanup Mypy Ignores \#53241](https://github.com/apache/airflow/issues/53241)  
  * [Move all BaseHook usages in providers to version\_compat \#52676](https://github.com/apache/airflow/issues/52676)  
* 用 Breeze 要跑 Dag 可以放在:  
  * files/dags/your\_dag.py  
* 現在支援 Dag Version \+ Bundle Version: 要如何 Backfill 很多版本的 Dag (?  
  * 目前還沒想法 xD  
* 

# 2025-07-02

* AIP-82 External Event Driven Scheduling  
  * Meta Issue: [https://github.com/apache/airflow/issues/52712](https://github.com/apache/airflow/issues/52712)  
* AIP-90 Human in the loop  
  * 李唯大大的 Blog: [https://blog.wei-lee.me/posts/tech/2025/07/aip-90-human-in-the-loop/](https://blog.wei-lee.me/posts/tech/2025/07/aip-90-human-in-the-loop/)  
  * AIP-90 GitHub Kanban: [https://github.com/orgs/apache/projects/508](https://github.com/orgs/apache/projects/508)  
* Airflow User 的開發環境設定  
  * Local / Dev  
    * Astro cli: ( DX 最舒服  
    * [https://www.astronomer.io/docs/astro/cli/develop-project/](https://www.astronomer.io/docs/astro/cli/develop-project/)  
    * Refresh Dags:  `airflow dags reserialize`  
  * Production ( on Kubernetes )  
    * git-sync:  
    * [https://airflow.apache.org/docs/helm-chart/1.7.0/manage-dags-files.html\#mounting-dags-using-git-sync-sidecar-with-persistence-enabled](https://airflow.apache.org/docs/helm-chart/1.7.0/manage-dags-files.html#mounting-dags-using-git-sync-sidecar-with-persistence-enabled)  
* 如何提新的 Provider  
  * 最近 Dev Mail 上討論要加 Ray Provider 的討論:  
  * [https://lists.apache.org/thread/b94cwcmfqh32q99r3zprmwq05x8qb9wj](https://lists.apache.org/thread/b94cwcmfqh32q99r3zprmwq05x8qb9wj)  
* Common Message Queue Provider 在 Dev Mail 的討論  
  * [https://lists.apache.org/thread/0r3krl7swl2bzztvn4wo77mm9by8nghh](https://lists.apache.org/thread/0r3krl7swl2bzztvn4wo77mm9by8nghh)
