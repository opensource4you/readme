**Reporting Period: 2026-11-16 to 2026-12-15** 

## Total
- 7 Issue/PR Contributions
    (7 issues opened, 3 PRs submitted, 4 issues awaiting for maintainers)
    - 2 PRs/issues merged
    - 2 PRs/issues under review
        - Issue #67958 was on hold last month. Its PR #68522 is opened this month, listed as the 7th PR contribution below.
    - PR #68171 was under review last month and is now merged, not listed in this month's contribution
    ---

    - **1. <u>[Data] Avoid reading filtered-out WebDataset tar members into memory #68352</u>**  
    Identified unnecessary payload reads in WebDataset's `_tar_file_iterator()`, where TAR members are fully read before `fileselect` excludes them.  

        Reproduced the behavior by tracing extraction calls and benchmarked a 64 MiB excluded member across three runs: peak Python-tracked memory was approximately 128.8 MiB versus 0.06 MiB with early filtering. Verified a local fail-to-pass regression test preserving `filerename` semantics.  

        Issue: https://github.com/ray-project/ray/issues/68352  
        PR: https://github.com/ray-project/ray/pull/68403  
        Status: Merged  

    ---

    - **2. <u>[Data] Dataset.schema() may report a narrower type after execution due to schema caching #68435</u>**  
        While reviewing PR #68402, I identified a schema-cache consistency issue where execution could replace the unified `int64` schema with `int32`, causing downstream Arrow conversion overflow.  

        Reproduced the issue, verified the effects of block order and schema enforcement, and opened PR #68852 to reconcile logical and runtime schemas during streaming consumption and materialization, with 6 passing regression tests and no additional datasource schema inference in the tested scenarios.  

        Issue: https://github.com/ray-project/ray/issues/68435  
        PR: https://github.com/ray-project/ray/pull/68852  
        Status: PR Open  

    ---

    - **3. <u>[Data] Schema changes within a single map task are silently ignored even with enforce_schemas=True #68855</u>**  
    During the follow-up investigation of #68435, I identified that _map_task() omits subsequent output schemas even when they differ from the first.  
    
        Reproduced the issue with both generator and regular UDFs, confirmed the root cause through four controlled test configurations, and opened Issue #68855 proposing schema transmission whenever the output schema changes.  

        Issue: https://github.com/ray-project/ray/issues/68855  
        Status: Issue open

    ---
    - **4. <u>[Data] materialize() loses unified runtime schema even with enforce_schemas=True #68856</u>**  
    During the follow-up investigation of #68435, I identified that materialization discards reconciled runtime schemas by retaining the first non-empty schema during RefBundle merging.  
    
        Reproduced inconsistent schema reporting between streaming consumption and materialization, confirmed the root cause through ablation testing, and opened Issue #68856 proposing reuse of the executor's final schema to avoid redundant unification.  

        Issue: https://github.com/ray-project/ray/issues/68856  
        Status: Issue open

    ---
    - **5. <u>[Data] Streaming split coordinators return stale schemas after consumption and across epochs #68978</u>**  
        Identified a coordinator-side schema cache lifecycle issue affecting both pull-based and push-based streaming splits, where previously cached schemas remain stale after complete execution.  

        Verified the root cause through A/B/A experiments, multi-consumer validation, and cross-epoch testing, demonstrating that stale metadata can cause Arrow conversion failures even with enforce_schemas=True, and proposed refreshing the cache while preserving deadlock-prevention safeguards.  

        Issue: https://github.com/ray-project/ray/issues/68978  
        Status: Issue open

    ---
    - **6. <u>[Data] Optimizer can terminate prematurely when optimization rules mutate the DAG in place #68999</u>**  
        Identified premature optimizer convergence caused by mutable DAG reference aliasing, independently reproduced through map fusion and aggregate shuffle elimination.  
        
        Proposed a snapshot-based convergence check, verified runtime correctness and a new regression test, and evaluated 397 existing test cases across four configurations. Confirmed that the proposed fix exposed an existing aggregate shuffle defect and communicated the interaction with PR #68969.  

        Issue: https://github.com/ray-project/ray/issues/68999  
        Status: Issue open

    ---

    - **<u>7. [Data] Disk Shuffle V2 leaks detached ShuffleFileServer actors and temporary directories on mid-map cancellation #67958</u>**  
    Identified a resource lifecycle issue through controlled cancellation experiments, reproducing three leaked actors and three temporary directories across three interruptions.

        After #67143 resolved the actor leak, I confirmed that directory accumulation persisted and opened PR #68522 to implement cleanup using planned shuffle IDs. Added two regression tests, verified the directory leak through red/green testing, and validated compatibility with the new operator fusion architecture.

        Issue: https://github.com/ray-project/ray/issues/67958  
        PR: https://github.com/ray-project/ray/pull/68522  
        Status: PR Under review

- 9 Review
    - **<u>1.[Data] Make file IO retry budgets and error patterns configurable #68290</u>**  
    This PR makes Ray Data file IO retries configurable.  
    
        Identified that DataSource V2 TextReader.read() still uses the default 10 attempts. Two regression cases (io_retry_max_attempts=1 and 3) both failed with 10 actual attempts, then passed after forwarding the configured retry budget. Submitted a non-blocking review suggesting this path be covered or its exclusion clarified.  

        PR: https://github.com/ray-project/ray/pull/68290  
        Review: https://github.com/ray-project/ray/pull/68290#pullrequestreview-5960354445

    ---
    
    - **2. <u>[Data] Allow Dataset.union to fill missing columns #68402</u>**  
    This PR adds optional schema alignment to Dataset.union(), allowing inputs with missing columns to be combined.

        Identified and reproduced a correctness issue where both input Datasets infer id: int64, but AlignToSchema rejects an underlying int32 block during execution. Also verified null filling, downstream filtering, and block ordering.

        Submitted a non-blocking review with a minimal public API reproduction, highlighting the mismatch between Dataset-level schema inference and block-level validation.

        PR: https://github.com/ray-project/ray/pull/68402  
        Review: https://github.com/ray-project/ray/pull/68402#discussion_r4651991831

    ---

    - **3. <u>[Data] Exempt terminal operators from resource-budget output backpressure #68549</u>**  
        This PR exempts terminal operators without external consumers from resource-budget output backpressure.  
        
        Identified a delayed consumer registration issue affecting streaming iteration. Runtime tracing and A/B testing with a 32 MiB logical object-store limit showed that early registration eliminated 76 budget bypasses, including one zero-budget bypass, without changing peak queued memory.  

        PR: https://github.com/ray-project/ray/pull/68549  
        Review: https://github.com/ray-project/ray/pull/68549#pullrequestreview-6061267519  

    ---

    - **4. <u>[Data] Fix premature termination in Dataset.mix with STOP_ON_SHORTEST #68630</u>**  
        This PR addresses premature termination in weighted dataset mixing.  
        
        Identified a remaining timing-dependent output issue involving empty inputs. Controlled completion-order tests at both physical operator and public API levels reproduced inconsistent output counts (0 vs. 10 rows).  
        
        Compared the base and PR implementations and submitted a non-blocking review suggesting initial non-empty input validation and regression test coverage.  

        PR: https://github.com/ray-project/ray/pull/68630  
        Review: https://github.com/ray-project/ray/pull/68630#pullrequestreview-6164837238

     - **5. <u>[Data] Rewrite derived predicates into plain comparisons before pushdown #68916</u>**  
        This PR rewrites derived predicates to improve pruning efficiency.  
        
        I identified a potential correctness issue when planned and runtime schemas differ. An expression-level reproduction using an int64 planning schema and a double block returned row IDs [0, 1] before rewriting but only [1] afterward.  
        
        Posted a review comment suggesting restricting the rewrite to readers that guarantee runtime schema consistency.  

        PR: https://github.com/ray-project/ray/pull/68916  
        Review: https://github.com/ray-project/ray/pull/68916#issuecomment-7504242383

    - **6. <u>[Data] Push partial aggregation below inner joins (eager aggregation) #68944</u>**  
        This PR reduces join shuffle volume through eager partial aggregation.  
        
        I identified that UDF idempotency does not guarantee safe projection pushdown across joins. An end-to-end A/B test with a deterministic, batch-dependent UDF confirmed a silent correctness regression, returning -40.0 instead of 0.0.  
        
        Posted a review comment recommending the exclusion of UDFs without explicit batch-independence guarantees.  

        PR: https://github.com/ray-project/ray/pull/68944  
        Review: https://github.com/ray-project/ray/pull/68944#discussion_r4860705540  

    ---

    - **7. <u> [Data] Keep maps fused into the disk shuffle writer when eliminating an aggregate shuffle #68969</u>**  
        This PR prevents aggregate shuffle elimination from dropping fused map operations.  
        
        I traced the interaction between shuffle elimination, restoration, and operator fusion, verified that the new guard preserves fused operators across optimization passes, passed the targeted disk shuffle regression test on Linux, and also confirmed correct results in a consecutive aggregation pipeline and submitted a positive review.  

        PR: https://github.com/ray-project/ray/pull/68969  
        Review: https://github.com/ray-project/ray/pull/68969#pullrequestreview-6296010872

    ---
    - **8. <u>[Data] Keep the disk sort's chunk index off the driver #68953</u>**  
        This PR moves disk sort chunk indexes from the driver to node-local file servers.   
        
        I identified redundant offset and length buffer retention in `_read_run_index()` and verified it through Arrow buffer ownership and NumPy ownership flags.   
        
        A zero-copy prototype reduced RSS increase from 307.38 MiB to 186.88 MiB (39.2%) across 8 million chunks, preserving index values. Submitted a non-blocking review recommending separate NumPy views.  

        PR: https://github.com/ray-project/ray/pull/68953  

        Review: https://github.com/ray-project/ray/pull/68953#discussion_r4889637502

    - **9. <u>[Data] A column UDF that returns a NumPy array is broadcast to every row #69022</u>**  
        This issue reports incorrect NumPy UDF broadcasting on Arrow blocks.  
        
        I independently reproduced the reported behavior on Windows using Ray nightly, identified an inconsistency between inferred and materialized schemas, and traced accepted UDF return types to #55788.  
        
        Verified that composed arithmetic and filter expressions behaved correctly, and recommended focused regression coverage without expanding the issue scope. The author agreed to cover both output values and materialized schema.  

        Issue: https://github.com/ray-project/ray/issues/69022  
        Review: https://github.com/ray-project/ray/issues/69022#issuecomment-7669841393
