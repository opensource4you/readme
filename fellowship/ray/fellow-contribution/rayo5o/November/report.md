# Ray Monthly Contribution Report — November 2026

- **Contributor:** [@rayo5o](https://github.com/rayo5o)
- **Period:** 2026-11-15 – 2026-12-14
- **Repository:** [ray-project/ray](https://github.com/ray-project/ray)
- **Area:** Ray Data

## Highlights

- **Found 10 Ray Data problems myself and opened a PR for each over two months; 5 are merged** ([merged PRs](https://github.com/ray-project/ray/pulls?q=is%3Apr+author%3Arayo5o+is%3Amerged)). This month [#68072](https://github.com/ray-project/ray/pull/68072), [#67266](https://github.com/ray-project/ray/pull/67266), [#67192](https://github.com/ray-project/ray/pull/67192) and [#67283](https://github.com/ray-project/ray/pull/67283) merged. The root cause behind [#68089](https://github.com/ray-project/ray/issues/68089) is also fixed in pandas ([pandas-dev/pandas#72655](https://github.com/pandas-dev/pandas/pull/72655), in 3.1.3).
- **Five failures on default settings, each with a fix PR opened this month**: `groupby` after the new default disk shuffle silently splits a key into two groups when blocks disagree on int vs float ([#68983](https://github.com/ray-project/ray/pull/68983)); `iter_torch_batches()` fails with only `ray[data]` installed, on every release since 2.51.0 ([#68854](https://github.com/ray-project/ray/pull/68854)); reading a list of local files fails without aiohttp ([#69031](https://github.com/ray-project/ray/pull/69031)); `union` with `from_pandas` breaks `sort` and `iter_batches` ([#68775](https://github.com/ray-project/ray/pull/68775)); `write_json` fails on date columns with pandas 3 ([#68619](https://github.com/ray-project/ray/pull/68619)).
- **Reviewed 40 Ray Data PRs; in 20 of them the author changed the code, tests or description because of my review**, each checked against its merge base. For example: [#68613](https://github.com/ray-project/ray/pull/68613) made the whole shuffle job fail when a worker was killed mid-write (3 of 3 runs), now fixed; [#66402](https://github.com/ray-project/ray/pull/66402), a security fix, made a normal multi-file Parquet read crash the driver, fixed the same day; [#68754](https://github.com/ray-project/ray/pull/68754) now uses my test and cites my measurements (about a third faster at 4 CPUs).

## Summary

| Category | Count |
| --- | ---: |
| PRs merged | 4 |
| PRs opened (open / draft) | 5 |
| Issues opened | 5 |
| PRs reviewed | 40 |
| Issues investigated | 2 |
| PRs re-reviewed (continued from October) | 3 |
| Upstream PRs merged (pandas) | 1 |

## Opened PRs

#### [#69031](https://github.com/ray-project/ray/pull/69031) [Data] Don't fail local reads when fsspec's HTTP module can't be imported (open)
- Fixes my issue [#69030](https://github.com/ray-project/ray/issues/69030). Local filesystems no longer import fsspec's HTTP module, and a failed import is caught.
- Without aiohttp, reading a list of 4 local files failed 20 of 20 times for each of `read_parquet`, `read_csv` and `read_json`; 0 of 20 after the fix.

#### [#68983](https://github.com/ray-project/ray/pull/68983) [Data] Fix hash shuffle splitting int/float keys and failing on null-typed columns (open)
- Fixes my issue [#68982](https://github.com/ray-project/ray/issues/68982). Numeric keys are hashed as int64, so `1` and `1.0` land in the same partition, and the reduce step promotes types when concatenating blocks.
- Integer keys partition exactly as before, and reverting either change fails its own new tests.

#### [#68854](https://github.com/ray-project/ray/pull/68854) [Data] Don't require Ray Train in iter_torch_batches outside Ray Train (open)
- Fixes my issue [#68853](https://github.com/ray-project/ray/issues/68853). Ray Train is imported only for `device="auto"`.
- In a fresh venv without pydantic, `iter_torch_batches()` now works with both `device="auto"` and `"cpu"`; the new test fails on master.

#### [#68775](https://github.com/ray-project/ray/pull/68775) [Data] Convert mismatched block types in DelegatingBlockBuilder (open)
- Fixes my issue [#68654](https://github.com/ray-project/ray/issues/68654). The builder converts a mismatched block to its own type with the existing helper.
- 50 operations on unioned datasets pass on pandas 2 and 3; 23 fail on master.

#### [#68619](https://github.com/ray-project/ray/pull/68619) [Data] Fix write_json on Arrow-backed date columns with pandas 3 (open)
- Fixes my issue [#68089](https://github.com/ray-project/ray/issues/68089) from the October report: with pandas 3, `write_json` fails on any date column. Date columns are now written as epoch integers before pandas sees them.
- Across 660 write cases, pandas 3 output now matches pandas 2. Needed for pandas 3.0 through 3.1.2, since the root cause is fixed upstream in 3.1.3.

#### [#68072](https://github.com/ray-project/ray/pull/68072) [Data] Fix shuffle and join on native tensor columns with pyarrow 25+ (merged)
- Continued from the October report. Merged on 2026-11-18.
- Confirmed a reviewer's report that the Top-N path fails the same way from pyarrow 25 on, and moved it to the same fix with a test.

#### [#67266](https://github.com/ray-project/ray/pull/67266) [Data] Fix unifying a fixed-shape tensor array with a lower-ndim variable-shaped one (merged)
- Continued from the October report. Merged on 2026-11-19.
- Also covers null rows and all-null or empty arrays, which review pointed out. Fixes [#67265](https://github.com/ray-project/ray/issues/67265).

#### [#67192](https://github.com/ray-project/ray/pull/67192) [Data] Skip the redundant block copy for NumPy batches with `zero_copy_batch=False` (merged)
- Continued from the October report. Merged on 2026-11-25.
- Moved the NumPy check out of `Batcher` into a generic `skip_copy` callable after the maintainer called it a leaky abstraction ([reply](https://github.com/ray-project/ray/pull/67192#discussion_r4623775480)).

#### [#67283](https://github.com/ray-project/ray/pull/67283) [Data] Join dense chunks once when converting multi-chunk tensor columns to pandas (merged)
- Continued from the October report. Merged on 2026-11-25.
- Re-checked it on current master before the stale bot would have closed it ([comment](https://github.com/ray-project/ray/pull/67283#issuecomment-7092901640)).

## Opened issues

#### [#69030](https://github.com/ray-project/ray/issues/69030) [Data] Reading a list of local files fails with "ImportError: cannot import name 'HTTPFileSystem'" when aiohttp isn't installed (open)
- With only `ray[data]` installed, `read_parquet` on 4 local files fails every time on 2.61.0 and master. Fix in [#69031](https://github.com/ray-project/ray/pull/69031).

#### [#68982](https://github.com/ray-project/ray/issues/68982) [Data] Hash shuffle splits groups or fails when blocks disagree on a column's type (open)
- With the new default disk shuffle, `groupby(...).count()` returns two groups with half the rows each when a key is int64 in some blocks and float64 in others; 2.61.0 is correct. Fix in [#68983](https://github.com/ray-project/ray/pull/68983).

#### [#68863](https://github.com/ray-project/ray/issues/68863) [Data] Default disk shuffle fails with ImportError when pyarrow has no Flight (conda-forge pyarrow) (open)
- Follow-up of my review on [#68763](https://github.com/ray-project/ray/pull/68763): with conda-forge's pyarrow, `groupby`, `sort`, `random_shuffle` and `join` fail on the new default. Listed three directions for maintainers to choose from.

#### [#68853](https://github.com/ray-project/ray/issues/68853) [Data] iter_torch_batches() requires pydantic when only ray[data] is installed (open)
- Fails for anyone following the Ray Data install docs, from 2.51.0 through master. Fix in [#68854](https://github.com/ray-project/ray/pull/68854).

#### [#68654](https://github.com/ray-project/ray/issues/68654) [Data] AssertionError in iter_batches, sort and random_shuffle after union of from_pandas with an Arrow-backed dataset (open)
- Fails on master and 2.60.1 with a bare `AssertionError`. Fix in [#68775](https://github.com/ray-project/ray/pull/68775).

## Upstream fixes

#### [pandas-dev/pandas#72655](https://github.com/pandas-dev/pandas/pull/72655) BUG: to_json raising for pyarrow date32/date64 with epoch format (merged)
- Root cause of Ray [#68089](https://github.com/ray-project/ray/issues/68089), reported as [pandas-dev/pandas#72399](https://github.com/pandas-dev/pandas/issues/72399). It was first marked a closing candidate because `epoch` is deprecated; I showed the default call still uses it. Merged on 2026-12-08, ships in pandas 3.1.3.

## Reviewed PRs

#### [#64740](https://github.com/ray-project/ray/pull/64740) [Data] Fix normalize_block_types picking the count instead of the block type (by @vineethsaivs)
- Continued from the October report.
- Re-ran the tests on the rebased head and approved ([review](https://github.com/ray-project/ray/pull/64740#pullrequestreview-5918417942)).

#### [#68118](https://github.com/ray-project/ray/pull/68118) [Data] Adaptively skip map-side partial aggregation for high-cardinality keys (by @sampan-s-nayak, merged)
- Continued from the October report.
- Showed the new estimate reads unique IDs with 1% nulls as 0.65 instead of 0.99 (10 → 649 ms); the author adopted my fix, and the estimate went back to 0.99 ([reply](https://github.com/ray-project/ray/pull/68118#discussion_r4610434791)).

#### [#67896](https://github.com/ray-project/ray/pull/67896) [Data] Fix WebDataset `expand_json` key collisions and single-element list unwrapping (by @deep1blue)
- Continued from the October report.
- Found the docstring I had suggested only holds for the V1 reader; the author rewrote it for both readers the same day ([comment](https://github.com/ray-project/ray/pull/67896#issuecomment-7181726255)).

#### [#68319](https://github.com/ray-project/ray/pull/68319) [Data] Emit Seeded Disk Random Shuffle Partitions in Order (by @rayhhome, merged)
- Makes a seeded `random_shuffle()` on the disk shuffle v2 path emit partitions in order, to fix a flaky test.
- Confirmed the flaky test is fixed (3–5 distinct outputs in 40 runs → 1), and showed a seeded shuffle is still not repeatable without `preserve_order=True` ([comment](https://github.com/ray-project/ray/pull/68319#discussion_r4624089042)).

#### [#68202](https://github.com/ray-project/ray/pull/68202) [Data] Vectorize AbsMax, Std, AsList, Quantile, ValueCounter, TopKUnique; add raw_to_partial hook (by @sampan-s-nayak, merged; reverted in [#68383](https://github.com/ray-project/ray/pull/68383); continued in [#68471](https://github.com/ray-project/ray/pull/68471))
- Moves six aggregations from the Python engine to the vectorized Arrow engine.
- Found two slowdowns the PR's benchmark missed: decimal map output 240 B → 12 MB per block, and Quantile's reduce 10x slower ([review](https://github.com/ray-project/ray/pull/68202#pullrequestreview-5972012579)). Both were fixed in the re-land.

#### [#68194](https://github.com/ray-project/ray/pull/68194) [Data] Add explode() expression and Dataset.explode() (by @goutamvenkat-anyscale)
- Adds a native `explode()` that turns each element of a list column into its own row.
- Checked the kernel against a row-by-row reference on pyarrow 23, 25 and 26, including the null-list case behind [#68082](https://github.com/ray-project/ray/issues/68082); all match, about 6x faster than `flat_map` ([review](https://github.com/ray-project/ray/pull/68194#pullrequestreview-5977088732)).

#### [#68334](https://github.com/ray-project/ray/pull/68334) [Data] Fix TensorArray astype dtype handling (by @jackylee-ch)
- Fixes `TensorArray.astype()` returning strings for numeric dtypes.
- Showed casts through pandas now raise instead of returning strings, and two new tests fail on pandas 3 ([review](https://github.com/ray-project/ray/pull/68334#pullrequestreview-6002635760)). The author documented the errors and fixed the tests; approved.

#### [#68397](https://github.com/ray-project/ray/pull/68397) [Data] Read files of unknown size on DataSource V2 (by @abhishekverma-ray, merged)
- Lets DataSource V2 read files whose size the filesystem doesn't report (HTTP without `Content-Length`), and drops the rule that sent HTTP `read_text` calls to the V1 reader.
- Found that 5–32 MiB text files over HTTP servers without range support stopped reading on V2 ([comment](https://github.com/ray-project/ray/pull/68397#discussion_r4650860751)). Fixed before merge, with a test.

#### [#68377](https://github.com/ray-project/ray/pull/68377) [Data] Vectorize MissingValuePercentage and ZeroPercentage column combine and fix empty/Pandas block handling (by @deep1blue)
- Vectorizes how `MissingValuePercentage` and `ZeroPercentage` combine partial results, and fixes empty and pandas block handling.
- Found a case the PR missed: blank strings from `pd.read_csv` give 0% missing instead of 50% ([comment](https://github.com/ray-project/ray/pull/68377#discussion_r4651533257)). The author fixed it for global aggregates.

#### [#68455](https://github.com/ray-project/ray/pull/68455) [Data] Add missing `output_field` in aggregations (by @owenowenisme, merged)
- Lets six more aggregations declare their output type, so `Dataset.schema()` after a `groupby` is known without running the pipeline.
- Compared declared and materialized schemas over 20 input types; found `ZeroPercentage` declares `float64` for types it can't compute, so the error moves from `schema()` to execution ([comment](https://github.com/ray-project/ray/pull/68455#discussion_r4662202592)).

#### [#68426](https://github.com/ray-project/ray/pull/68426) [Data] Preserve dataset column order in write_sql (by @Efutrrionpy, merged)
- Makes every `write_sql` task bind SQL parameters by column name in the order of `Dataset.columns()`, so blocks with different column orders no longer swap values silently.
- Found that with a slow first block both rows were still swapped and the pipeline ran one extra time ([comment](https://github.com/ray-project/ray/pull/68426#discussion_r4663163677)). After the author's rework it raises a clear error instead; approved.

#### [#68471](https://github.com/ray-project/ray/pull/68471) [Data] Vectorize AbsMax, Std, AsList, Quantile, ValueCounter, TopKUnique; add raw_to_partial hook (re-land of [#68202](https://github.com/ray-project/ray/pull/68202)) (by @sampan-s-nayak, merged)
- Re-lands [#68202](https://github.com/ray-project/ray/pull/68202) after its revert.
- Confirmed both slowdowns are fixed (Quantile reduce 3.8 → 0.36 s), and found the rebase dropped a projection-pushdown fix; the author restored it with a test before merging ([comment](https://github.com/ray-project/ray/pull/68471#discussion_r4675855790)).

#### [#68267](https://github.com/ray-project/ray/pull/68267) [Data] Fix integer // and % with negative operands in expressions (by @SayokoAkiike, merged)
- Fixes integer `//` and `%` on Arrow blocks rounding toward zero.
- Validated the kernel as the maintainer asked, and found three cases where pushed-down filters disagree with in-memory ones ([review](https://github.com/ray-project/ray/pull/68267#pullrequestreview-6036584777)). Posted them on [#68531](https://github.com/ray-project/ray/pull/68531), which fixed all three.

#### [#68483](https://github.com/ray-project/ray/pull/68483) [Data] Fix Dataset.summary() NotImplementedError on native fixed_shape_tensor with permutation (by @industriverse)
- Fixes `summary()` failing on pyarrow 25+ for native tensor columns, using the `pa.nulls` approach from my [#68072](https://github.com/ray-project/ray/pull/68072).
- Found the new test still passed with the fix removed; the author added my suggested assertion, and it now fails without the fix ([second review](https://github.com/ray-project/ray/pull/68483#pullrequestreview-6125085095)).

#### [#68477](https://github.com/ray-project/ray/pull/68477) [Data] Fix repeated counting of skipped metadata failures (by @zzchun)
- Fixes a tolerated failure between a block and its metadata being counted again on every poll, so `max_errored_blocks=1` aborted after one failure and an unlimited budget hung.
- Reproduced both symptoms on the merge base across four error budgets, and found an exception the PR adds is reached by no test ([review](https://github.com/ray-project/ray/pull/68477#pullrequestreview-6041205802)).

#### [#66402](https://github.com/ray-project/ray/pull/66402) [Data] Block unpickling of untrusted bytes during datasource reads (by @sampan-s-nayak, merged)
- Adds a guard that refuses to unpickle untrusted bytes while datasources read, closing a remote-code-execution path through pickled Arrow columns.
- Found that the security fix made a normal multi-file Parquet read crash the driver with a segfault, plus three behavior changes ([review](https://github.com/ray-project/ray/pull/66402#pullrequestreview-6051615407)). The author fixed all four the same day.

#### [#68400](https://github.com/ray-project/ray/pull/68400) [Data] [Data FT] Re-run lineage reconstruction tasks under their original task index (by @sampan-s-nayak, merged)
- Makes a lineage reconstruction task reuse the original task index, so a re-run write replaces its file instead of adding a duplicate and seeded operations reproduce their output.
- 13 re-run cases change output on the merge base and match on the head; found that reverting the actor-pool fix leaves all 40 tests passing ([review](https://github.com/ray-project/ray/pull/68400#pullrequestreview-6053134897)).

#### [#68516](https://github.com/ray-project/ray/pull/68516) [Data] Fix silent row corruption when CSV chunks split quoted values (by @zzchun, merged)
- Makes a split CSV read raise instead of returning wrong rows when a chunk ends inside a quoted value.
- Fuzzed 59,752 cases: the merge base returned wrong rows in 3,661, the head in none. My benchmark for the maintainer's cost question led to a faster scan (overhead 5-6% → 1.6-3.3%) ([review](https://github.com/ray-project/ray/pull/68516#pullrequestreview-6089870005)).

#### [#68522](https://github.com/ray-project/ray/pull/68522) [Data] Fix disk shuffle directory leaks on mid-map cancellation (by @Yin-1022)
- Makes disk shuffle teardown remove the map directories of tasks cancelled before they return a handle.
- Found the revised cleanup leaked the directory when a cancelled mapper was stuck past the 5 s wait and the driver exited right away (3 of 3 runs); the author adopted my cleanup order ([reply](https://github.com/ray-project/ray/pull/68522#discussion_r4769945437)). Approved.

#### [#68452](https://github.com/ray-project/ray/pull/68452) [Data] Fix integer `/` truncation and narrow-column wraparound in expressions (by @AarryaSaraf, merged)
- Makes integer `/` divide as floats on Arrow blocks and widens small pandas columns next to a Python number, so both block formats give Python's answer.
- Traced the premerge failure to the test strategy, not the code; the author applied my one-line fix before merging ([review](https://github.com/ray-project/ray/pull/68452#pullrequestreview-6068646352)).

#### [#68553](https://github.com/ray-project/ray/pull/68553) [Data] Stream text reads and stop at pushed-down limits (by @zzchun)
- Makes the DataSource V2 text reader decode files in chunks and stop once a pushed-down limit is met.
- 2,400 random reads match Python's `splitlines()`. On a 256 MiB file the worker's memory growth fell from 819 to 113 MiB for `limit(1)` ([review](https://github.com/ray-project/ray/pull/68553#pullrequestreview-6074126843)).

#### [#68554](https://github.com/ray-project/ray/pull/68554) [Data] Fix CSV split reads with leading empty lines (by @zzchun)
- Makes the DataSource V2 CSV reader skip empty lines before the header when it splits large files, and read a file whole when those lines fill the first chunk.
- Split reads of 150 random files match a whole-file read on the head; 51 fail on the merge base ([review](https://github.com/ray-project/ray/pull/68554#pullrequestreview-6077705481)).

#### [#68613](https://github.com/ray-project/ray/pull/68613) [Data] Disk shuffle map tasks append to one file per partition per node (by @owenowenisme, merged)
- Makes all disk shuffle map tasks on a node append to one shared file per partition, with an attempt token in each record so reducers skip records from failed attempts.
- Found that a worker killed mid-write made the whole job fail (3 of 3 runs). The author added a record marker; all kill runs now return every row ([review](https://github.com/ray-project/ray/pull/68613#pullrequestreview-6095980809)).

#### [#68608](https://github.com/ray-project/ray/pull/68608) [Data] Fix non-GPU operators reserving GPUs (by @dragongu, merged)
- Stops operators that request no GPUs, such as shuffles, from reserving GPUs, so a GPU actor pool in front of a shuffle can use every GPU.
- Reproduced the stall with the public API: a GPU actor pool before `repartition` reached 2 of 4 actors on the merge base and 4 on the head ([review](https://github.com/ray-project/ray/pull/68608#pullrequestreview-6107124103)).

#### [#68557](https://github.com/ray-project/ray/pull/68557) [Data] Isolate files with unknown size estimates in V2 read tasks (by @zzchun)
- Gives each file without a size its own V2 read task, so reads can start while listing is still running.
- Measured 10,000 tiny files going from 200 to 10,000 read tasks (about 6 → 60 s). The author first capped it, then switched to a fixed size estimate after a maintainer asked, citing my finding that URL lists already used one task per file ([review](https://github.com/ray-project/ray/pull/68557#pullrequestreview-6108222349)).

#### [#68603](https://github.com/ray-project/ray/pull/68603) [Data] Preserve join suffixes for nested payload columns (by @zzchun)
- Makes `Dataset.join` add `left_suffix` / `right_suffix` to list and struct columns too, so two same-name feature-vector columns no longer come back with duplicate names.
- 31 joins under all three shuffle strategies are correct on the head; the merge base raises on most and silently drops list values in one ([review](https://github.com/ray-project/ray/pull/68603#pullrequestreview-6125008246)).

#### [#68484](https://github.com/ray-project/ray/pull/68484) [Data] Bound CSV and JSON whole file readers (by @NightWing1998, merged)
- Makes DataSource V2 stream compressed and unknown-size CSV and JSON Lines files in bounded pieces instead of reading them whole.
- Measured the current head: the largest worker's peak for a 2.07 GB gzip JSON Lines file fell from 7.77 to 1.00 GiB ([review](https://github.com/ray-project/ray/pull/68484#pullrequestreview-6145688959)).

#### [#68650](https://github.com/ray-project/ray/pull/68650) [Data] Preserve datasource V2 ordering at execution time (by @viiccwen, merged)
- Makes V2 file reads keep listing order when `preserve_order` is turned on after the read or required by `zip()`.
- Found that one change had no test and two tests passed without the fix; the author added a test that fails without it ([approval](https://github.com/ray-project/ray/pull/68650#pullrequestreview-6162574003)).

#### [#68531](https://github.com/ray-project/ray/pull/68531) [Data] Push arithmetic filters into V2 file reads (by @AarryaSaraf, merged)
- Lets V2 Parquet and ORC reads take arithmetic filters by typing them with the read's schema.
- Verified the maintainer's correctness notes: a literal-only division filter dropped rows in 5 of 12 cases before the fix, none after ([review](https://github.com/ray-project/ray/pull/68531#pullrequestreview-6162961014)).

#### [#68763](https://github.com/ray-project/ray/pull/68763) [Data] Set default shuffle to use disk shuffle (by @owenowenisme, merged)
- Makes the disk-based shuffle the default for key-based shuffles, `sort` and `random_shuffle()`.
- Found the new default fails without Arrow Flight (conda-forge's pyarrow) and leaves files on Ctrl+C (9 of 9 runs) ([review](https://github.com/ray-project/ray/pull/68763#pullrequestreview-6167010880)). The first became [#68863](https://github.com/ray-project/ray/issues/68863).

#### [#68762](https://github.com/ray-project/ray/pull/68762) [Data] Report shuffled rows and bytes for the disk shuffle map stage (by @sampan-s-nayak, merged)
- Makes the disk shuffle map stage report the rows and bytes it wrote instead of one row per task.
- Found that reverting the row counter passed all new tests; the author added my one-field assertion ([review](https://github.com/ray-project/ray/pull/68762#pullrequestreview-6185190260)).

#### [#68754](https://github.com/ray-project/ray/pull/68754) [Data] Emit fetched block metadata in the same scheduling step (by @raramos9)
- Removes a one-step delay in the default threaded metadata fetcher that slows pipelines of short tasks.
- Measured 31-35% faster at 4 CPUs, and gave a test that fails on revert. The author adopted the test and the placement I suggested, and cites my numbers ([review](https://github.com/ray-project/ray/pull/68754#pullrequestreview-6186136804)).

#### [#68807](https://github.com/ray-project/ray/pull/68807) [Data] Evaluate the residual join `condition` on each key match inside the join (by @400Ping)
- Lets `Dataset.join(condition=...)` take non-equality conditions, with SQL `ON` semantics for every join type.
- 2,560 joins match SQLite. Found semi and anti joins copy list columns per match (1.65 vs 0.26 s) and showed a fix ([review](https://github.com/ray-project/ray/pull/68807#pullrequestreview-6208741455)).

#### [#68820](https://github.com/ray-project/ray/pull/68820) [Data] Remove V1 fallbacks from read_csv and read_json (by @NightWing1998, merged)
- Makes `read_csv` and `read_json` stay on DataSource V2 when `arrow_open_stream_args` sets `compression`, instead of silently falling back to the V1 reader.
- Found three changes no test caught and a valid option the PR rejected; the author accepted the option and added tests for the uncaught changes ([second review](https://github.com/ray-project/ray/pull/68820#pullrequestreview-6225581370)).

#### [#68829](https://github.com/ray-project/ray/pull/68829) [Data] Stop push-based shuffle from growing the driver remote-fn cache (by @bit0620)
- Stops push-based shuffle from creating new remote functions on every run.
- Found the old closures also kept the upstream UDF's data alive: six runs left 600 MiB in the object store, none with the PR ([review](https://github.com/ray-project/ray/pull/68829#pullrequestreview-6217715767)).

#### [#68876](https://github.com/ray-project/ray/pull/68876) [Data] Deprecate object store transport in shuffle v2 (by @owenowenisme, merged)
- Deprecates shuffling through the object store under shuffle v2, to be removed in Ray 2.64.
- Showed the deprecated setting is the only one that works without Arrow Flight, and the message repeated in every worker; the author cut it from 7 to 4 times ([second review](https://github.com/ray-project/ray/pull/68876#pullrequestreview-6236325786)).

#### [#68898](https://github.com/ray-project/ray/pull/68898) [Data] Validate disk sort key against sorted rows, not fused op input (by @goutamvenkat-anyscale, merged)
- Fixes a regression from [#68763](https://github.com/ray-project/ray/pull/68763) where `sort` failed whenever a read or a column-changing map was fused into the disk sort writer.
- Nine fused pipelines: eight fail on the merge base, all nine sort correctly on the PR ([review](https://github.com/ray-project/ray/pull/68898#pullrequestreview-6225247105)).

#### [#68866](https://github.com/ray-project/ray/pull/68866) [Data] Preserve listing order in OnlineBinPacker (by @viiccwen)
- Makes V2 `read_parquet` return files and row groups in the order they were listed when `preserve_order` is on.
- 58 file lists: the merge base got 42 out of order, the PR none. Found one reorder step no reader reaches ([review](https://github.com/ray-project/ray/pull/68866#pullrequestreview-6234202841)).

#### [#68903](https://github.com/ray-project/ray/pull/68903) [Data] Report producer failures from block metadata references at task completion (by @zzchun)
- Makes a map task that fails after yielding a block, but before its metadata, finish as failed instead of succeeded.
- Confirmed the fix across both fetchers and four error budgets, found it also fixes [#68476](https://github.com/ray-project/ray/issues/68476), and found one untested clause ([review](https://github.com/ray-project/ray/pull/68903#pullrequestreview-6241753459)).

#### [#68900](https://github.com/ray-project/ray/pull/68900) [Data] Avoid rebuilding progress summaries on every dispatch (by @dragongu)
- Stops rebuilding every operator's progress summary on each scheduling step when stdout is not a terminal, since the summaries are only logged every 10 s.
- Reproduced the saving: progress updates went from about 180 to 5 µs per scheduling step, with no visible change in output ([review](https://github.com/ray-project/ray/pull/68900#pullrequestreview-6254355283)).

#### [#68666](https://github.com/ray-project/ray/pull/68666) [Data] Dequeue zero-row bundles from input metrics after rebundling (by @Pengkun-ZHU)
- Makes a map operator stop leaving zero-row input bundles in its input metrics after they are merged into a task's input.
- Reproduced it through the public API (1,990 empty bundles left after a run) and traced it to [#60487](https://github.com/ray-project/ray/pull/60487) ([review](https://github.com/ray-project/ray/pull/68666#pullrequestreview-6264607338)).

#### [#68870](https://github.com/ray-project/ray/pull/68870) [Data] Fix MCAP V2 read crash when an unindexed file shares a read task (by @viiccwen)
- Fixes V2 `read_mcap` failing at listing time when a file without a summary or chunk index lands in the same read task as an indexed file.
- Five file mixes fail on the merge base and match the V1 reader on the PR ([review](https://github.com/ray-project/ray/pull/68870#pullrequestreview-6272795483)).

#### [#68852](https://github.com/ray-project/ray/pull/68852) [Data] Preserve unified dataset schema after execution (by @Yin-1022)
- Makes `schema()` keep the unified type after a dataset is consumed, instead of the first block's narrower type.
- Found two cases the fix missed and untested changes; the author adopted all three points ([second review](https://github.com/ray-project/ray/pull/68852#pullrequestreview-6292423824)).

## Issue investigations

#### [#68382](https://github.com/ray-project/ray/issues/68382) [Data] CSV and JSON on DataSource V2: remove the remaining V1 fallbacks (by @abhishekverma-ray)
- Showed 85% of empty strings in a 211 MiB CSV come back as nulls on V2, and that the proposed fix makes the file fail ([comment](https://github.com/ray-project/ray/issues/68382#issuecomment-7181201331)).

#### [#68530](https://github.com/ray-project/ray/issues/68530) [Data] Umbrella: WebDataset DataSourceV2 follow-ups (by @Hyunoh-Yeo)
- Showed item 3 also affects `read_images` and traced it to the tensor extension ([comment](https://github.com/ray-project/ray/issues/68530#issuecomment-7198221847)).
