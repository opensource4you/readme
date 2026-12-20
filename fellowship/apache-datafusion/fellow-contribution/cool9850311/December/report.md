# [cool9850311] DataFusion Contribution Report — December 2026

**Period:** 2026-10-18 – 2026-12-20
**GitHub:** [@cool9850311](https://github.com/cool9850311)
**Area:** Query correctness (optimizer rules, joins, window functions, aggregates, type coercion)

## Summary

- **7** PRs merged, all correctness fixes.
- **2** PRs open.
- **1** PR closed without merging.
- **5** issues filed.
- **4** PRs by other contributors reviewed.

## Pull Requests

### Merged

| Date | PR | Description |
|---|---|---|
| 2026-11-29 | [#27532 — fix: wrong window values under a LIMIT when the input has more than one partition](https://github.com/apache/datafusion/pull/27532) | A window function with `PARTITION BY` returned wrong values under a `LIMIT` when its input had more than one partition, because `LimitPushPastWindows` put a fetch on a partition-preserving sort that keeps the globally first rows rather than the first rows of each partition. The rule now sets the fetch on a multi-partition sort only when rows that tie on the merge's ordering are known to stay in one partition. Closes #27457. |
| 2026-11-28 | [#27474 — fix: keep room for an integer's digits when it is wider than the decimal's variant](https://github.com/apache/datafusion/pull/27474) | An integer compared with or added to a `Decimal32` or `Decimal64` value returned wrong rows instead of an error (for example `Decimal32(9, 2)` `5.50` compared equal to `5`). The common type of an integer and a decimal now always keeps room for the integer's digits by picking the narrowest decimal variant that holds the required precision. The description credits the overlapping open PR #27124 and leaves to maintainers which PR should close #27095. Closes #27424 and #27095. |
| 2026-11-08 | [#27152 — fix: let leaf expressions reach the scan past a RepartitionExec](https://github.com/apache/datafusion/pull/27152) | `file_row_index()` failed and `get_field()` read a whole struct instead of one field whenever the projection also held a computed column and a `RepartitionExec` was inserted. `ProjectionPushdown` now splits such a projection: leaf expressions move into a lower projection that the scan absorbs, and the rest stays above the repartition. Part of #27131. |
| 2026-11-02 | [#26773 — fix: push a limit past every window in a plan, not just the first](https://github.com/apache/datafusion/pull/26773) | `LimitPushPastWindows` turned the sort under a window into a TopK only for the first window in a plan. Extending it to every window exposed two wrong-results bugs (one invented a limit where the plan had none, one under-counted the rows a stack of windows needs), and both are fixed here, along with a missed optimization below a `SortPreservingMergeExec`. Closes #26659. |
| 2026-10-23 | [#26586 — fix: reject null-aware `LeftAnti` hash join in `Partitioned` mode](https://github.com/apache/datafusion/pull/26586) | `x NOT IN (SELECT y ...)` returned some rows instead of none when the subquery produced a NULL and the hash join ran in `Partitioned` mode, because the "saw a NULL" flag only covered one partition's build side. Null-aware uncorrelated `LeftAnti` now rejects `Partitioned` mode, as `LeftMark` and correlated `LeftAnti` already did. Closes #26496. |
| 2026-10-20 | [#26485 — fix: return NULL from `bit_xor` when a sliding frame has no non-NULL values](https://github.com/apache/datafusion/pull/26485) | `bit_xor` over a sliding window frame returned `0` instead of `NULL` once every non-NULL value had left the frame. The accumulator now counts its non-NULL values and returns NULL at zero, the same way `avg` does. Closes #26470. |
| 2026-10-18 | [#26480 — fix: forward `create_sliding_accumulator` to the inner UDAF when aliased](https://github.com/apache/datafusion/pull/26480) | An aggregate registered with `AggregateUDF::with_aliases` failed on any window frame not starting at `UNBOUNDED PRECEDING`, and because the alias replaces the built-in name, plain `sum` failed in that session too. A one-line fix forwards the call to the inner function's `create_sliding_accumulator`. Closes #26466. |

### Open

| Opened | PR | Description |
|---|---|---|
| 2026-11-28 | [#27810 — fix: unwrap a comparison cast on a dictionary-encoded column](https://github.com/apache/datafusion/pull/27810) | Follow-up to a review comment on #27474. A comparison against a dictionary-encoded column kept a `CAST` on the column for every row even when the literal could be converted exactly to the dictionary's value type. The literal is now converted to that value type before being wrapped. |
| 2026-11-23 | [#27669 — fix: file_row_index() and input_file_name() error under OFFSET n LIMIT m](https://github.com/apache/datafusion/pull/27669) | Under `OFFSET n LIMIT m`, a pushed-down skip puts a `GlobalLimitExec` (and with several files a `CoalescePartitionsExec`) between the scan and the projection, so `file_row_index()` and `input_file_name()` failed. The nodes a leaf projection may descend past are now listed in one allowlist that includes these two, and only leaf expressions move below the limit. Closes #27494, part of #27495. |

### Closed without merging

| Opened | PR | Description |
|---|---|---|
| 2026-11-13 | [#27395 — fix: split a leaf projection stranded above a limit by a pushed-down OFFSET](https://github.com/apache/datafusion/pull/27395) | First attempt at the `OFFSET n LIMIT m` fix. Closed on 2026-11-23, the day #27669 was opened. |

## Reviewed PRs

| PR | Author | Status |
|---|---|---|
| [#28233 — fix: preserve float ordering across equality](https://github.com/apache/datafusion/pull/28233) | [@atomicdjt](https://github.com/atomicdjt) | Open |
| [#28141 — fix(unparser): keep the parentheses that change the result in pretty mode](https://github.com/apache/datafusion/pull/28141) | [@abp002](https://github.com/abp002) | Open; fixes #28113, filed by cool9850311 |
| [#27786 — fix: round the avg of decimals instead of truncating it](https://github.com/apache/datafusion/pull/27786) | [@abp002](https://github.com/abp002) | Merged 2026-12-18 |
| [#27780 — fix: don't panic or abort when a perfect hash join's key range cannot be allocated](https://github.com/apache/datafusion/pull/27780) | [@raghavyadav01](https://github.com/raghavyadav01) | Open |

## Other Contributions

### Issues filed

| Date | Issue | Description |
|---|---|---|
| 2026-12-07 | [#28113 — Unparser `with_pretty(true)` removes required parentheses and changes query results](https://github.com/apache/datafusion/issues/28113) | `with_pretty(true)` dropped parentheses that change grouping (`a * (b / c)` became `a * b / c`), so the generated SQL returned different rows in DataFusion itself. Bug report with a reproduction program. Addressed by #28141. |
| 2026-11-17 | [#27495 — `OFFSET n LIMIT m` stops `get_field()` from being pushed into the file scan](https://github.com/apache/datafusion/issues/27495) | Under a pushed-down skip the scan reads the whole struct column instead of one field. Reproduction with `EXPLAIN`. Partly addressed by #27669. |
| 2026-11-17 | [#27494 — `file_row_index()` / `input_file_name()` fail under `OFFSET n LIMIT m`](https://github.com/apache/datafusion/issues/27494) | Execution error when a query has both a skip and a fetch. Reproduction in `datafusion-cli`. Addressed by #27669. |
| 2026-11-05 | [#27131 — `file_row_index()` / `input_file_name()` error and `get_field()` loses pruning under `OFFSET`](https://github.com/apache/datafusion/issues/27131) | Leaf expressions failing to reach the scan. The original case was fixed by #27152; closed on 2026-11-17, the day #27494 and #27495 were filed for the remaining cases. |
| 2026-11-05 | [#27127 — `file_row_index()` / `input_file_name()` wrapped in an expression error at execution time](https://github.com/apache/datafusion/issues/27127) | Root cause traced to `Projection` missing from the leaf-expression extraction allowlist, with a smaller reproduction. Closed on 2026-11-05, the day #27131 was filed. |
