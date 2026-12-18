# Ray Monthly Contribution Report — November 2026

- **Contributor:** Jie-Kai Chang ([@400Ping](https://github.com/400Ping))
- **Period:** 2026-11-15 – 2026-12-14
- **Repository:** [ray-project/ray](https://github.com/ray-project/ray)

## Summary

| Category | Count |
| --- | ---: |
| PRs merged | 3 |
| PRs opened, still open (open / draft) | 3 (2 / 1) |
| Issues filed | 2 |

Two threads this period, both in Ray Data. On the TPC-H query optimizer roadmap ([#66829](https://github.com/ray-project/ray/issues/66829)), projection pushdown through joins landed and the residual (non-equi) join condition is in review, which covers the fourth item of the series. On the DataSource V2 migration ([#68307](https://github.com/ray-project/ray/issues/68307)), `read_text` landed on V2 and then lost its last V1 fallback, and a shared byte-stream reader for the whole-file formats (binary, images, audio, video, ...) is in review with the binary port stacked on it.

## Pull Requests

### Merged

#### [#68158](https://github.com/ray-project/ray/pull/68158) [Data] Derive required columns through Join in ProjectionPushdown
- **Status:** Opened 2026-11-14 as draft, merged 2026-11-20 (+1106 / −62, 10 files); closes [#66833](https://github.com/ray-project/ray/issues/66833)
- `ProjectionPushdown` stopped at the first non-`Project` operator, so every TPC-H script opened with a hand-written `select_columns` on each table; without it, scans and shuffles ran at full width.
- Adds the trait `LogicalOperatorSupportsProjectionPassThrough.required_input_columns()`: given the output columns its consumers need, an operator returns the columns each input must provide, or declines. `ProjectionPushdown` walks the plan top-down once and inserts a pruning `Project` below shuffles and on top of reads that can absorb it.
- `Join` splits the set by side and adds what it reads itself (the `on` keys, the condition keys and the `condition` columns from [#67590](https://github.com/ray-project/ray/pull/67590)), keeps both members of a suffixed collision, and prunes the non-emitted side of a semi/anti join to its keys. The rule stays idempotent.
- TPC-H q7 on SF1 with all nine `select_columns` removed: 11.98 s → 7.37 s, shuffled bytes 709 MB → 107 MB, which matches the hand-pruned script (7.39 s, 107 MB).
- Addressed review from @owenowenisme: a left key column wrongly counted as a suffix collision when `right_on` differs from `on`; an empty required set that pruned a column a downstream projection still read (with his repro); and pruning between two all-to-all operators, now limited to the pairs `CombineShuffles` really merges. For plans whose output schema is unknown, kept pruning below UDF maps and untyped aggregates by checking that each narrowed input still provides what was asked, instead of giving up on the whole operator. Approved and merged by @owenowenisme.

#### [#68063](https://github.com/ray-project/ray/pull/68063) [Data] Read text files on DataSource v2
- **Status:** Opened 2026-11-11, merged 2026-11-17 (+1350 / −7, 9 files)
- `read_text` runs `ListFiles -> ReadFiles` on `TextDatasourceV2` when `use_datasource_v2` is on, with column pruning, limit and partition pruning (described in the October report).
- Work in this period: a final test pass requested by @abhishekverma-ray to follow the team's new test conventions ([#67919](https://github.com/ray-project/ray/pull/67919), [#67928](https://github.com/ray-project/ray/pull/67928)). Removed cases that repeated each other or tested PyArrow and shared code, replaced assertions on private attributes with outcome checks, and added the missing test for the Snappy branch. Approved by @abhishekverma-ray on 2026-11-16.
- Text is now checked off in the DataSource V2 migration tracker ([#68307](https://github.com/ray-project/ray/issues/68307)).

#### [#68764](https://github.com/ray-project/ray/pull/68764) [Data] Honor `arrow_open_stream_args` in `read_text` on DataSource V2
- **Status:** Opened 2026-12-02, merged 2026-12-06 (+128 / −69, 7 files); closes [#68380](https://github.com/ray-project/ray/issues/68380)
- `read_text` fell back to the V1 reader whenever `arrow_open_stream_args` was set, because the V2 reader picked the codec from the file extension only. As long as that fallback existed, the V1 text reader could not be removed.
- Passes the args through `TextDatasourceV2` → `TextScanner` → `TextReader`: `compression` from the args wins and falls back to the extension, `buffer_size` defaults to `DataContext.streaming_read_buffer_size`, Snappy still goes through `python-snappy`, and other args reach `open_input_stream` unchanged. Removes `_text_read_uses_v2` from `read_api.py`.
- Review: @abhishekverma-ray compared V1 and V2 on 12 `arrow_open_stream_args` cases (same rows or same error in each) and confirmed that every new test fails when its part of the change is reverted. Following his suggestion, the open-and-decompress logic moved into a shared helper, `datasource_v2/common/open_stream.py`, that other V2 readers can reuse, and the new compression test was folded into the existing one as a parametrized case.

### Open

#### [#68563](https://github.com/ray-project/ray/pull/68563) [Data] Add a shared byte-stream reader for DataSource V2
- **Status:** Opened 2026-11-25, changes requested (+1088 / −4, 6 files); related to [#68307](https://github.com/ray-project/ray/issues/68307)
- `pyarrow.dataset` can't scan formats that decode a whole file from one byte stream, so each V2 port would re-implement the same contract. Adds `FileStreamReader`, `FileStreamScanner` and `FileStreamDatasourceV2` in `datasource_v2/common/`; a format implements `_read_stream(stream, path)` plus `_infer_file_schema` and `create_scanner`.
- The base handles opening with the user's `arrow_open_stream_args`, retrying transient errors by reopening the file, the per-task limit, partition and `path` columns, null-filling planned columns, column / limit / partition pushdown and the pickled-object gate. Adds `NonSamplingFileIndexer(keep_empty_files=True)`, default unchanged.
- Narrowed the PR after @AarryaSaraf's first pass: dropped the text port (text is line-based and should be able to split files later) and moved deferred schema and `num_threads_per_task` out to the Images port. Two more rounds addressed: a single copy of the Snappy helper, a real pickled column in the gate test, optional row-count metadata so `count()` can skip reading files, and a rebase onto master that reuses `open_file_stream` from [#68764](https://github.com/ray-project/ray/pull/68764).
- Other ports are already building on it: agreed the landing order for deferred schema with the Video V2 author (@ArtificialIdoit), and @soffer-anyscale is building the `read_videos` port on this branch (tracking issue [#69034](https://github.com/ray-project/ray/issues/69034)).
- Pending: @goutamvenkat-anyscale's review of 2026-12-12 (`io_retry_max_attempts` not passed to the stream retry, a partition column that can be missing from the inferred schema, and four nits) and a failing pickle-gate test reported by @soffer-anyscale on 2026-12-13.

#### [#68807](https://github.com/ray-project/ray/pull/68807) [Data] Evaluate the residual join `condition` on each key match inside the join
- **Status:** Opened 2026-12-04, awaiting maintainer review (+880 / −221, 8 files); closes [#66835](https://github.com/ray-project/ray/issues/66835)
- `Dataset.join(condition=...)` raised `NotImplementedError` for anything that isn't an equality, such as `col("l_quantity") < 0.2 * col("avg_quantity")`. The only option was `join(...).filter(...)`, which materializes every key-matched pair first and has the wrong semantics for outer, semi and anti joins.
- The residual now reaches `_join_tables_iter` on both shuffle v1 and v2. `_ResidualJoin` evaluates it on each streamed batch and drops failing pairs before they become a block; for outer / semi / anti joins it tracks the preserved rows that had a passing pair in a bitmap and emits the rest afterwards, which gives SQL `ON` semantics for all eight join types.
- Also: a condition that can't be resolved at planning time (row UDF upstream) is resolved at runtime, an equality on a column that is already a key stays in the residual instead of raising, and `_join_tables_iter` is split into smaller helpers with no behavior change for joins without a condition.
- Calling the join on one partition (300k x 10k rows, 16 columns): join output drops from 50.7 MB to 4.5 MB at the same speed (23.9 ms vs 22.7 ms). TPC-H q17 and q20 on SF10 show no wall-time change, since the time goes to the read, the group-by and the shuffle.
- Review: @rayo5o checked 2560 random joins against SQLite's `JOIN ... ON` across shuffle v2 in memory, v2 on disk and v1, all matching, and flagged one cost issue to fix: for semi / anti joins with a list column on the kept side, unjoinable columns are re-attached to every pair and then dropped (1651 ms vs 263 ms in his run).

#### [#68564](https://github.com/ray-project/ray/pull/68564) [Data] Read binary files on DataSource V2 (draft)
- **Status:** Opened 2026-11-25 as draft, stacked on [#68563](https://github.com/ray-project/ray/pull/68563) (+1658 / −500, 19 files including the base PR); related to [#68307](https://github.com/ray-project/ray/issues/68307)
- Moves `read_binary_files` onto the shared byte-stream reader with no V1 fallback. `BinaryReader._read_stream` reads the file into one `bytes` row and hands Arrow the buffer directly instead of copying through a Python `bytes`.
- Gets column, limit and partition pushdown, and `count()` is answered from the listing without opening a file (`FixedRowsPerFileMetadata`, one row per file).
- Waiting on the base PR; will be rebased and marked ready once [#68563](https://github.com/ray-project/ray/pull/68563) lands.

## Issues

#### [#68404](https://github.com/ray-project/ray/issues/68404) [Data] Cache the inferred output schema on the Join logical operator
- **Status:** Filed 2026-11-20, open, in progress
- `Join.infer_schema()` runs an empty PyArrow/Polars join on every call and recurses into its inputs, so on a chain of joins the cost of `ds.schema()`, `repr(ds)` and the optimizer rules grows roughly quadratically with plan depth. Proposes caching the result on the frozen dataclass with `functools.cached_property`, including a `None` result.
- Follow-up requested by @owenowenisme in the review of [#68158](https://github.com/ray-project/ray/pull/68158).


## Reviewed PRs

No new reviews in ray-project/ray in this period.

## Other Contributions

