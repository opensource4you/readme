# Apache Airflow 開源貢獻紀錄 by ChickenBenny（2026-10 ～ 2026-12-18）

- GitHub：[@ChickenBenny](https://github.com/ChickenBenny)
- Slack：https://opensource4you.slack.com/team/U0C8ATNHW69
- 專案：[apache/airflow](https://github.com/apache/airflow)
- 日期：2026 年 10 月 16 日 ～ 2026 年 12 月 18 日

## 總覽

- PR: 23 Merged（[清單](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3AChickenBenny+is%3Amerged)）+ 2 Open
  - 其中 7 個被加上 `backport-to-v3-4-test`，回補到 3.4 系列
- Code Review: 16 個他人的 PR（[清單](https://github.com/apache/airflow/pulls?q=is%3Apr+reviewed-by%3AChickenBenny+-author%3AChickenBenny)）
- Issue: 開 14 個（3 個已由自己的 PR 修掉；6 個是 example 重整的規劃，[清單](https://github.com/apache/airflow/issues?q=is%3Aissue+author%3AChickenBenny)）
- RC Testing: 2（3.4.0rc2、3.4.1rc1）
- Security: 回報 1 個安全性問題給 Airflow security team，已分配 CVE（尚未公開，待修正釋出、advisory 發布後補上）

| PR 分類 | Merged | Open |
| --- | ---: | ---: |
| Task SDK / language SDK（`execution_timeout`、coordinator、Go SDK） | 8 | 1 |
| FAB auth manager / API server（權限、登入、public user、event loop） | 10 | 0 |
| Keycloak auth manager（登入、登出的錯誤處理） | 2 | 0 |
| Scheduler / Execution API（fail_fast） | 1 | 0 |
| Dev tools / Docker image | 2 | 0 |
| 文件（反向代理設定） | 0 | 1 |

### 貢獻主軸

1. **讓 language SDK（Go / TypeScript / Java）的 task 也遵守 `execution_timeout`**：原本只有 Python task 會被 timeout 停掉。從 supervisor 端強制執行開始，接著處理 Python 與 SDK 兩邊時間來源不一致、worker 預設值沒套用、Go runtime 收到 timeout 不會停等問題，前後 4 個 PR（[#74869](https://github.com/apache/airflow/pull/74869) → [#75387](https://github.com/apache/airflow/pull/75387) → [#76359](https://github.com/apache/airflow/pull/76359) → [#77489](https://github.com/apache/airflow/pull/77489)），後續 [#78629](https://github.com/apache/airflow/pull/78629) 審查中。
2. **FAB auth manager 在 Airflow 3 API server 上的正確性與安全性**：API 回錯的狀態碼、未登入使用者看不到 Dag、登入 rate limit 沒套用到 API、同步查詢卡住 event loop 等問題，FAB 相關的 PR 都由 FAB maintainer vincbeck 審查。12 月延伸到 Keycloak auth manager，修正 Keycloak 故障或拒絕登入時 API server 回 500 的問題（[#78633](https://github.com/apache/airflow/pull/78633)、[#78708](https://github.com/apache/airflow/pull/78708)）。
3. **推動 example Dags 重整**：在 dev list 上參與[整理 examples 的討論](https://lists.apache.org/thread/bygm4thwmbnsks6koks7ydp90s38vvj1)，先寫 ADR 提案把 example Dags 改成依「使用者遇到的問題」組織（[#78116](https://github.com/apache/airflow/pull/78116)），再依 review 意見把內容併入 Airflow wiki 的 [Examples Refurbish](https://cwiki.apache.org/confluence/display/AIRFLOW/Examples+Refurbish) 主頁面，接著開了 walk-through 的追蹤 issue（[#79138](https://github.com/apache/airflow/issues/79138)）和 5 個新 example 的 issue，並從第一個 Readings ingest 開始實作；也開 issue 規劃把 Go SDK 的 examples 與 e2e fixtures 分開（[#77731](https://github.com/apache/airflow/issues/77731)）。

[#77673](https://github.com/apache/airflow/pull/77673)、[#78278](https://github.com/apache/airflow/pull/78278) 附上修改前後的實測數據。

---

## Month: December 2026（12/01 ～ 12/18）

Summary:
- PR: 6 Merged、2 Open
- Code Review: 13
- Issue: 開 6 個
- RC Testing: 1

### PR

- [Apply the FAB login rate limit to the API login endpoints - #77931](https://github.com/apache/airflow/pull/77931)：FAB｜`安全強化`（+346 / −17，10 個檔案）<br>
  - 問題／影響：`[fab] auth_rate_limit` 只套用在 Flask 登入表單，`POST /auth/token`、`POST /auth/token/cli` 和 FAB security API login 都沒有限制，但文件寫的是「驗證請求都有 rate limit」。先回報給 Airflow security team，對方評估為 hardening 而非漏洞，建議直接開 public PR。
  - 解法：API 端點只計算失敗（401）的登入，避免擋到每次執行都要拿 token 的 script 和 CI；達到上限回 429。因為 Flask-Limiter 只能限制 Flask view，token endpoint 直接讀寫 Flask-Limiter 的 storage，共用同一個 `[fab] auth_rate_limit`。
  - Review：vincbeck 審查並合併。

- [Fix admin user creation in the Docker image at DEBUG log level - #77631](https://github.com/apache/airflow/pull/77631)：Docker image｜`Bug 修正`（+12 / −4，回補到 3.4）<br>
  - 問題／影響：設 `AIRFLOW__LOGGING__LOGGING_LEVEL=DEBUG` 時，docker-compose quick start 的 `airflow-init` 不會建立 admin 帳號，用 `airflow` / `airflow` 登不進去。
  - 原因：entrypoint 用 `airflow config get-value ... | grep -q` 判斷 auth manager。DEBUG 下指令會多印 log，`grep -q` 比對到就關掉 pipe，最後一行 log 寫入時 `BrokenPipeError`，在 `set -euo pipefail` 下整條 pipeline 被當成失敗，走到「跳過建立使用者」的分支。
  - 解法：拿掉 `-q`，讓 `grep` 讀完全部輸出；`breeze start-airflow` 用的 `entrypoint_ci.sh` 也一起修。

- [Run auth manager checks off the event loop - #78278](https://github.com/apache/airflow/pull/78278)：API server｜`效能` `Bug 修正`（+220 / −41，回補到 3.4，milestone 3.4.2）<br>
  - 問題／影響：pools、connections、variables 等授權檢查是 `async def`，但同步呼叫 auth manager。用 Keycloak auth manager 時每次檢查都是一個 HTTP request，Keycloak 回應慢時整個 API server 都會等，連 `/api/v2/monitor/health` 也一樣。
  - 實測：Keycloak 每次延遲 1 秒時，5 個並行請求要 5.04 秒且依序處理，同時送出的無關請求也要等 4.98 秒；改成在 threadpool 執行後 5 個請求 1.01 秒完成，無關請求不用等。
  - Review：vincbeck、pierrejeambrun 審查，由 pierrejeambrun 合併。

- [Go SDK stop a task at its execution_timeout - #77489](https://github.com/apache/airflow/pull/77489)：Go SDK｜`Bug 修正` `文件`（11/23 開，12/9 合併，+935 / −71，15 個檔案）<br>
  - 問題／影響：Go task 到了 timeout 不會收到任何訊號，要等 supervisor 60 秒後送 SIGTERM；若 task 這時回傳 `nil`，會被記成 **success**，retries 也被跳過。
  - 解法：timeout 時 cancel task 的 `ctx`，並提供 `sdk.TaskTimeout` 讓 task 分辨是 timeout 還是 shutdown。
  - Review：uranusjr、jason810496 審查，由 jason810496 合併。

- [Return 503 from Keycloak login and logout when Keycloak is down - #78633](https://github.com/apache/airflow/pull/78633)：Keycloak｜`Bug 修正`（12/15 合併，+79 / −30）<br>
  - 問題／影響：Keycloak 連不上或回 5xx 時，`/auth/login` 和 `/auth/logout` 會回 500。
  - 解法：改回 503「Keycloak is unavailable」，與 `/auth/login/cli`、`/auth/login_callback` 一致；登出時只有需要把 `id_token` 送給 Keycloak 才會連線。
  - Review：vincbeck 審查並合併。

- [Return 403 for every refused Keycloak password login - #78708](https://github.com/apache/airflow/pull/78708)：Keycloak｜`Bug 修正`（12/16 合併，+140 / −44，5 個檔案）<br>
  - 問題／影響：`/auth/token` 和 `/auth/token/cli` 只處理 Keycloak 的 401。帳號停用、帳號有待完成的動作、client 沒開 Direct Access Grants 時，Keycloak 回的是 400，API server 就變成 500。
  - 解法：Keycloak 拒絕登入時一律回 403，並在 log 記下回應碼、OAuth error 和說明；client、realm 或 server URL 設定錯誤時記成 error，其他記成 warning。Keycloak 回 408、429 時改回 503，避免 rate limit 看起來像密碼錯誤。在 Keycloak 26.3.0 和 23.0.6 上驗證過。
  - Review：vincbeck 審查並合併。

- [Stop recommending FORWARDED_ALLOW_IPS="*" behind a proxy - #78042](https://github.com/apache/airflow/pull/78042)：Helm chart / 文件｜`安全強化`（Open，+16 / −5）<br>
  - 文件和 Helm chart 範例建議在「受信任的環境」把 `FORWARDED_ALLOW_IPS` 設成 `"*"`，但搭配文件裡的 nginx ingress 設定，任何 client 都能自己決定 API server 看到的 IP，也就能繞過 #77931 的依 IP rate limit。改成只列出 proxy 的位址範圍，並說明 `*` 的風險。

- [Let stub tasks use the worker's default execution_timeout - #78629](https://github.com/apache/airflow/pull/78629)：Task SDK / Dag processing｜`Bug 修正` `文件`（Open，+124 / −6）<br>
  - 問題／影響：沒設 `execution_timeout` 的 stub task 會一直用 Dag processor 的預設值，而不是 worker 的；明確設成 `None` 也關不掉 timeout，因為 `None` 在序列化時會被丟掉。
  - 解法：`client_defaults` 不再帶 `execution_timeout`；stub 只在有設定時才存值，明確設 `None` 時存成 `0`，代表沒有 timeout。mapped stub 也一樣。

### PR（已關閉，內容移到 wiki）

- [Add an ADR for organizing example Dags around user problems - #78116](https://github.com/apache/airflow/pull/78116)：文件 / 提案<br>
  - 提案把 example 依「使用者遇到的問題」組織，所有語言共用一份清單，example 不再兼作 test fixture。jscheffl 審查後，規劃的部分改放到 wiki，讓大家只需要看一個地方，所以自行關閉這個 PR。

### Code Review

- [Exclude stale Dags when checking co-located Dag source permissions - #78637](https://github.com/apache/airflow/pull/78637)（shivakumar777-web，Open）<br>
  - 指出要求的 Dag 本身也是 stale 時，權限檢查會被跳過並回傳完整原始碼，指定舊的 `version_number` 時也一樣。在本地重現後，建議參考 #74576 的做法並為兩種情況補測試。
- [Return 422 for SQLite integer overflow in API requests - #78092](https://github.com/apache/airflow/pull/78092)（HankyStyle，Open）<br>
  - 用 PostgreSQL 實測，指出 `requires_access_backfill` 也有同樣的 integer overflow 問題。另外指出 `_UniqueConstraintErrorHandler` 遇到不處理的例外時會讓 Starlette 沒有回應，建議在 base class 一併改成 re-raise。
- [Delete a user's database sessions however large the session table is - #78269](https://github.com/apache/airflow/pull/78269)（potiuk，已合併）<br>
  - 建議先 commit 新密碼再清 session：密碼變更生效後舊 session 就會失效，不用等整張表掃完，也可以省掉第二次掃描。
- [TS SDK: Accept named cron lists and croniter aliases - #78444](https://github.com/apache/airflow/pull/78444)（guan404ming，已合併）<br>
  - 對照 Python 和 Go SDK，指出還缺 croniter 的 `R` 隨機值，以及大小寫不同的 alias（例如 `@Daily`）。
- [TS SDK: Honor doXcomPush for native Dag tasks - #78441](https://github.com/apache/airflow/pull/78441)（guan404ming，已合併）<br>
  - 指出 `doXcomPush: false` 時，下游 task 的錯誤訊息會誤導使用者，建議在訊息中提到這個設定。
- [Pin task_type and _task_module for Java SDK tasks - #78674](https://github.com/apache/airflow/pull/78674)（jason810496，已合併）<br>
  - 確認 core 只把這兩個欄位當字串比對、不會 import，並 Approve。
- [TS SDK: Keep the supervisor error detail in client errors - #78698](https://github.com/apache/airflow/pull/78698)（guan404ming，Open）：Approve。
- [Return NotImplemented from SerializedBaseDeadlineReference.\_\_eq\_\_ - #79016](https://github.com/apache/airflow/pull/79016)（itzzdev09，Open）：確認與 SDK 的 `BaseDeadlineReference` 行為一致，並 Approve。
- [Stop Dag processors failing on a team change another one made first - #77963](https://github.com/apache/airflow/pull/77963)（xchwan，Open）<br>
  - 指出 bundle 在同一次 sync 裡也有變動時，MySQL 上仍會 deadlock。用 3 個 Dag processor 在 MySQL 8.0 實測，60 輪中有 33 輪出現 error 1213（Postgres 沒問題）；建議載入 bundle 時先用 `with_row_locks` 鎖住，並驗證過在兩種資料庫上都能通過。
- [Serve the UI when a page load can't resolve the user - #79256](https://github.com/apache/airflow/pull/79256)（amoghrajesh，Open）<br>
  - 指出帶 cookie 時 `JWTRefreshMiddleware` 已經記過同一個錯誤的 traceback，建議不要重複記；另外建議把 "Invalid JWT token" 抽成共用常數，因為前端和 Keycloak middleware 也比對同一個字串，改了一處 redirect 就會壞掉。
- [Fix Go SDK connection URI for types containing underscores - #79066](https://github.com/apache/airflow/pull/79066)（henry3260，Open）<br>
  - 建議加一行註解說明 RFC 3986 不允許 URI scheme 有 `_`，不然 `_` 換成 `-` 看起來很隨意。
- [Stop a retried state update from killing a resumed deferred task - #77335](https://github.com/apache/airflow/pull/77335)（Andrushika，Open）<br>
  - 發現另一個 PR 修的是同一個問題，比較兩者後，列出這個 PR 做得比較好的三點（`pid` 必填、不改動 supervisor schema、409 回應共用 helper），並確認修改正確。
- [Reject a trigger rule that a fail_fast Dag ignores in the Go SDK - #78904](https://github.com/apache/airflow/pull/78904)（henry3260，Open）<br>
  - 建議把這個檢查也加到 server 端的 `DagSerialization.validate_serialized_dag`，讓 TypeScript、Java 和之後的 SDK 不用各自實作一份。

### Issue

- [#79138 Examples refurbish: walk-through examples](https://github.com/apache/airflow/issues/79138)：追蹤 wiki 上給新手的 walk-through，依閱讀順序列出每一步要新增的 example 和概念。
- 依 walk-through 開了 5 個新 example 的 issue，每個只介紹一個新概念：[#79140 Readings ingest](https://github.com/apache/airflow/issues/79140)（schedule）、[#79143 Readings retry](https://github.com/apache/airflow/issues/79143)（retries）、[#79144 Readings stored](https://github.com/apache/airflow/issues/79144)（更新 asset）、[#79145 Readings landed](https://github.com/apache/airflow/issues/79145)（依 asset 排程）、[#79147 City reports](https://github.com/apache/airflow/issues/79147)（dynamic task mapping）。目前從 Readings ingest 開始實作。

### RC Testing

- [Apache Airflow 3.4.1 測試 - #78178](https://github.com/apache/airflow/issues/78178)：用 docker-compose quick start 測試 3.4.1rc1，並與 3.4.0 對照，確認 #76191（fail_fast）和 #77631（建立 admin 帳號）的修正有效。

### Wiki / Dev List

- [Examples Refurbish](https://cwiki.apache.org/confluence/display/AIRFLOW/Examples+Refurbish)：接續 dev list 上[整理 examples 的討論](https://lists.apache.org/thread/bygm4thwmbnsks6koks7ydp90s38vvj1)，先寫草稿頁給 Jens Scheffler（jscheffl）看過，12/13 併入主頁面。主要內容：給新手的 walk-through、依問題列出 example 的頁面、用 tags 依功能篩選，以及一份 Go、TypeScript、Java SDK 也能照著做的 example 清單。

---

## Month: November 2026

Summary:
- PR: 13 Merged
- Code Review: 3
- Issue: 開 4 個
- RC Testing: 1
- Security: 回報 1 個

### PR：FAB auth manager

- [Reduce FAB permission queries per parsed Dag from 21 to 1 - #77673](https://github.com/apache/airflow/pull/77673)：FAB｜`效能`（+44 / −4）<br>
  - 問題／影響：Dag processor 每解析一次 Dag 就會呼叫 `sync_dag_perms`，對 7 個 Dag 權限各跑 3 個 SELECT，權限早就存在時這 21 個查詢都是白做。
  - 解法：一次查出這個 Dag 已有的 `(action, resource)`，只對缺的呼叫 `create_permission`。查詢同時用 action 和 resource 名稱過濾，因為只用 resource 名稱的版本在 SQLite、10,000 個 Dag 時反而比 `main` 慢。
  - 實測：

    | Backend | Before | After |
    | --- | --- | --- |
    | SQLite | 21 queries, 5.66 ms/Dag | 1 query, 0.29 ms/Dag |
    | Postgres 14 | 21 queries, 11.70 ms/Dag | 1 query, 0.65 ms/Dag |
    | MySQL 8.0 | 21 queries, 18.76 ms/Dag | 1 query, 0.53 ms/Dag |

- [Fix FAB user auto-registration failing with a 500 when add_user fails - #76746](https://github.com/apache/airflow/pull/76746)：FAB｜`Bug 修正`（+228 / −16）<br>
  - provider 3.2.0 起 `add_user` 失敗時改成拋 `FabException`，但 provider 和 Flask-AppBuilder 裡的呼叫端都是用 `if not user:` 處理失敗。OAuth 等自動註冊遇到重複帳號或 DB 斷線時，不會顯示「登入失敗」，而是 500。

- [Fix FAB role rename to an existing name returning 200 - #76972](https://github.com/apache/airflow/pull/76972)：FAB｜`Bug 修正`（+151 / −15）<br>
  - 把 role 改成已存在的名稱時回 200，實際上只有權限被改、名稱沒改。改成先改名再改權限，名稱衝突回 409，與 `create_role` 一致。

- [Fix FAB PATCH users rejecting a user's own username - #77234](https://github.com/apache/airflow/pull/77234)：FAB｜`Bug 修正`（+124 / −16）<br>
  - `find_user` 比對帳號不分大小寫，但衝突檢查分大小寫，只改自己帳號大小寫或 URL 用小寫時會被誤判成 409；不在 `update_mask` 裡的欄位也會被檢查。
  - 後續 [#77445](https://github.com/apache/airflow/pull/77445) 補上直接打真實 FAB app 與 DB 的測試，因為原本的測試都 mock 掉 `find_user`，抓不到這種 bug。

- [Fix FAB public user seeing no Dags with per-Dag permissions - #77311](https://github.com/apache/airflow/pull/77311)：FAB｜`Bug 修正`（+66 / −36）<br>
  - 設定 `[fab] auth_role_public` 且 public role 只能讀部分 Dag 時，Dag 列表是空的，但直接打開該 Dag 的網址又可以看。`get_authorized_dag_ids` 對匿名使用者直接回空集合，改成和其他檢查一樣讀 `user.perms`。

- [Fix FAB public access in the API server without a Flask app context - #77538](https://github.com/apache/airflow/pull/77538)：FAB｜`Bug 修正` `文件`（+134 / −26）<br>
  - API server 的 FastAPI 端讀了 Flask 的 `current_app`，但沒有 Flask app context，導致 `webserver_config.py` 裡的 `AUTH_ROLE_PUBLIC` 被忽略、匿名請求回 401 且沒有任何 log。改成在沒有 app context 時讀 `self.flask_app`，並更新文件推薦 `[fab] auth_role_public`。

- [Keep FAB public user lookup off the API server event loop - #77599](https://github.com/apache/airflow/pull/77599)：FAB｜`效能`（+47 / −21）<br>
  - 每個沒帶 JWT 的請求都會在 async middleware 裡用同步 session 查 public role，連線池滿時 event loop 會卡住，而且不需要登入就能觸發。改成用 async session，並加上測試確保不再使用同步 engine。

### PR：Task SDK / language SDK

- [Send the Python task's execution_timeout to the supervisor - #75387](https://github.com/apache/airflow/pull/75387)：Task SDK｜`Bug 修正`（+382 / −251，35 個檔案）<br>
  - 問題／影響：#75795 之後 Python task 拿不到 `TIRunContext.execution_timeout`，supervisor 的保底 timeout 不會啟動，task 卡在 native code 時沒有東西能停掉它。但改回讀 run context 也不對：supervisor 和 runner 的值可能不同，supervisor 先送 SIGTERM 會讓 `on_kill`、retries、callbacks 都被跳過。
  - 解法：timeout 從 task 實際定義的地方拿，Python task 由 runner 把 `task.execution_timeout` 送給 supervisor，兩邊用同一個值。
  - Review：uranusjr、shivaam、jason810496 審查，由 jason810496 合併。

- [Go SDK: send execution_timeout and use the worker's default - #76359](https://github.com/apache/airflow/pull/76359)：Go SDK / coordinator｜`Bug 修正`（+487 / −90）<br>
  - 沒設 `execution_timeout` 的 language SDK task 改用 worker 的 `[core] default_task_execution_timeout`（與 Python task 相同），各 runtime 不必自己讀 config；Go runtime 也和 Python 一樣在 task 執行前才送 timeout，讓計時起點一致。

- [Decode Go SDK date-times from the supervisor in UTC - #75737](https://github.com/apache/airflow/pull/75737)：Go SDK｜`Bug 修正`（+820 / −125）<br>
  - Go task 拿到的 `LogicalDate` 等時間是 worker 的時區，在 `Asia/Taipei` 的 worker 上 `2026-10-27T20:00:00Z` 會格式化成 `2026-10-28`，和 Python 的 `ds` 差一天。追到是 msgpack library 用 `time.Unix` 解碼，回傳 `time.Local`。比對 Python、Java、TypeScript 的解碼方式後，修正 Go SDK 從 supervisor 解碼的所有時間，之後新增的欄位也會是 UTC。
  - Review：uranusjr、jason810496、FrankYang0529、aaron-y-chen 審查。

### PR：Scheduler / Execution API

- [Fix fail_fast crash on removed tasks and stop overwriting finished TIs - #76191](https://github.com/apache/airflow/pull/76191)：Scheduler / Execution API｜`Bug 修正`（關閉 [#76190](https://github.com/apache/airflow/issues/76190)，回補到 3.4）<br>
  - 問題／影響：`fail_fast=True` 的 Dag 在執行中移除或改名一個 task，下一個 task 失敗時 scheduler 就會 crash；重啟後還在 `running` 的 task instance 被當成 orphan 重跑，形成無限循環，連 `retries=0` 都擋不住（本地重現時約 30 分鐘跑到第 13 次）。Execution API 回報 FAILED 的 `PATCH .../state` 也會回 500，task instance 永遠不會被標成 FAILED。
  - 原因：使用沒有版本的 bundle 時，run 會對到最新的 Dag 版本，新版本裡已經沒有那個 task，但 run 還留著它的 task instance，`_stop_remaining_tasks` 找不到 task 而拋出 `KeyError`。
  - 解法：`_stop_remaining_tasks` 只抓還沒結束的 task instance，並跳過 Dag 裡已經不存在的 task，跟把 Dag run 標成失敗時的既有行為一致。Execution API 和 scheduler 都走這個函式，一次修掉兩條路徑。
  - 後續：另外開 issue 追蹤更深層的問題：[#76529](https://github.com/apache/airflow/issues/76529)、[#76530](https://github.com/apache/airflow/issues/76530)。
  - Review：由 uranusjr 合併。

### PR：Dev tools

- [Clarify conf_vars usage in async tests in AGENTS.md - #77628](https://github.com/apache/airflow/pull/77628)：Dev tools｜`文件`（回補到 3.4）<br>
  - AGENTS.md 叫人把 `conf_vars` 當 decorator 用，但用在 `async def` 測試上會讓測試根本不會執行。更新規則，並用 skill eval 確認其他情境沒有受影響。

### Security

- 11/27 以 private report 回報 1 個安全性問題給 Airflow security team（附重現步驟、影響範圍與建議修法），12/2 確認並分配 CVE。依 ASF 安全政策，細節等修正釋出、advisory 發布後再補上。

### Code Review

- [Stop API responses from resolving their items on the event loop - #76537](https://github.com/apache/airflow/pull/76537)（henry3260，已合併）<br>
  - 在本地用 pydantic 實測，發現 `Iterator` 在 `arbitrary_types_allowed` 下會被放行、到序列化時才被迭代，程式碼註解寫的理由不對，提供修正後的註解。
- [Stop requires_access_event_log blocking the API server event loop - #76583](https://github.com/apache/airflow/pull/76583)（xchwan，已合併）<br>
  - 指出 `dag_id=None` 時（例如 `GET /eventLogs?dag_id=...`）仍要從 query string 取得 Dag，並建議把它和 `requires_access_backfill` 共用的授權邏輯抽成一個 async helper。
- [Keep the scheduler running when task failure handling raises - #76544](https://github.com/apache/airflow/pull/76544)（its-amann，Open；修的是我開的 [#76529](https://github.com/apache/airflow/issues/76529)）<br>
  - 指出 savepoint 只包住 `handle_failure()`，前面載入 task、送 callback / email 的步驟出錯時 scheduler 一樣會 crash；而且 callback 在 savepoint 之前就送出，還有 retries 的 task 會觸發 `on_retry_callback`，卻被 fallback 標成 `FAILED`、不會重試。另外提醒這個改動會改變 HA scheduler 下的 commit 與 row lock 行為，應寫進 PR 說明。

### Issue

- [#76190 fail_fast Dag with a task removed mid-run puts the scheduler into a crash loop](https://github.com/apache/airflow/issues/76190)（已由 #76191 修正）
- [#76529 Scheduler exits when handle_failure raises for a single task instance](https://github.com/apache/airflow/issues/76529)
- [#76530 Execution API re-runs fail_fast handling after it fails during a task state update](https://github.com/apache/airflow/issues/76530)
- [#77731 Go SDK: separate the examples from the e2e fixtures and rewrite them as a readable scenario](https://github.com/apache/airflow/issues/77731)：把現有的 Go SDK examples 原封不動移成 e2e fixtures，再依 Examples Refurbish 的規劃，重寫成一個完整情境、好讀的 examples。

### RC Testing

- [Apache Airflow 3.4.0 測試 - #75865](https://github.com/apache/airflow/issues/75865)：在 3.4.0rc2 上重現 #76190 的 scheduler crash loop，並確認 3.3.2 也有同樣的程式碼，不是 regression，不需要擋下 3.4.0。

---

## Month: October 2026（10/16 ～ 10/31）

Summary:
- PR: 4 Merged（另有 [#75387](https://github.com/apache/airflow/pull/75387)、[#75737](https://github.com/apache/airflow/pull/75737) 是 10 月開、11 月合併，列在 11 月）
- Issue: 開 4 個

### PR

- [Enforce execution_timeout for tasks run by a language SDK - #74869](https://github.com/apache/airflow/pull/74869)：Task SDK / Execution API｜`Bug 修正`（+523 / −231，29 個檔案，關閉 [#74716](https://github.com/apache/airflow/issues/74716)）<br>
  - 問題／影響：只有 Python task runner 會把 `execution_timeout` 告訴 supervisor，所以 Go、TypeScript、Java task 設了 timeout 也不會被停掉，mapped（`.expand()`）的 task 也一樣。
  - 解法：Execution API 從 serialized Dag 解析 timeout 並透過 `TIRunContext` 送給所有 task，由 supervisor 統一執行；`[core] default_task_execution_timeout` 也透過 serialized Dag 的 `client_defaults` 套用到 language SDK task。趁 3.4.0 正式版之前調整 supervisor 訊息，避免之後要做 schema migration。
  - Review：jason810496、henry3260、Andrushika 審查，由 jason810496 合併。

- [Warn about oversized task state values from language SDK tasks - #74945](https://github.com/apache/airflow/pull/74945)：coordinator｜`Bug 修正`（+62 / −9，關閉 [#74944](https://github.com/apache/airflow/issues/74944)，回補到 3.4）<br>
  - Python task 寫入超過 `[state_store] max_value_storage_bytes` 的值會在 task log 警告，language SDK task 卻不會。依 review 意見把檢查放在 supervisor，一次涵蓋 Go、TypeScript、Java，並移除三個 SDK 裡留著的 TODO。

- [Fix Go SDK build on 32-bit targets - #75551](https://github.com/apache/airflow/pull/75551)：Go SDK｜`Bug 修正`（+78 / −13，回補到 3.4）<br>
  - Go SDK 在 `int` 是 32 bit 的平台（`386`、`arm`、`mipsle`）編譯不過，`airflow-go-pack --goarch=arm` 無法替 32-bit worker 打包。修好編譯後又發現 `parseRetentionDays` 在 32-bit 上會溢位，一併修正，並在 386、arm、mipsle 上跑過 `go test` / `go vet`。

- [Report language SDK runtime launch failures in the task log - #75561](https://github.com/apache/airflow/pull/75561)：coordinator｜`Bug 修正`（+520 / −140，關閉 [#75557](https://github.com/apache/airflow/issues/75557)，回補到 3.4）<br>
  - 問題／影響：language SDK runtime 啟動失敗時（找不到 `@task.stub` artifact、沒裝 `java`、schema 版本不支援、runtime 連線前就結束等），這次嘗試完全沒有 task log，runtime 已經印出的錯誤訊息也被丟掉，使用者只能看到 scheduler 的「state mismatch」。
  - 解法：把 task instance 開始之前的所有失敗統一轉成 `TaskLaunchError`，讓 supervisor 把原因和 runtime 輸出寫進 task log。
  - Review：uranusjr、amoghrajesh、jason810496 審查。

### Issue

- [#74944 Language SDK task state writes skip the max_value_storage_bytes warning](https://github.com/apache/airflow/issues/74944)（已由 #74945 修正）
- [#75394 Make the supervisor the only clock for execution_timeout](https://github.com/apache/airflow/issues/75394)：整理 Python 與 language SDK task 在 timeout 時的行為差異表，提議由 supervisor 統一計時。
- [#75547 Serialized tasks repeat timedelta fields that match client_defaults](https://github.com/apache/airflow/issues/75547)：`timedelta` 欄位永遠不會被判定為等於預設值，每個 serialized task 都會重複帶著這些欄位。
- [#75557 Language SDK task gets no task log when its runtime cannot launch](https://github.com/apache/airflow/issues/75557)（已由 #75561 修正）
