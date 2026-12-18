# [Vic] Ray Contribution Report — November 2026

**Period:** 2026-11-16 – 2026-12-15
**GitHub:** [@viiccwen](https://github.com/viiccwen)
**Area:** Ray Data

## Summary

- **2** PRs merged.
- **5** PRs open.
- **5** issues filed, plus **1** claimed.

## Pull Requests

### Merged

| Date | PR | Description |
|---|---|---|
| 2026-12-05 | [#68650 — [Data] Preserve datasource V2 ordering at execution time](https://github.com/ray-project/ray/pull/68650) | Datasource V2 reads could reorder files or chunks even with `preserve_order=True`, for example when ordering was turned on after the read was created or was required by `zip()`. `Dataset._execute_dag()` now enforces required ordering before physical planning, and `RoundRobinPartitioner` reads `preserve_order` from the listing task's `DataContext` on first use, so every format that uses it (CSV, Text, WebDataset, ORC) keeps listing order. Fixes #68648 and #68649. |
| 2026-12-04 | [#68761 — [Data] Enforce Ray token auth on the disk shuffle Flight file server](https://github.com/ray-project/ray/pull/68761) | The disk shuffle `ShuffleFileServer` (Arrow Flight) had no auth, so with `RAY_AUTH_MODE=token` any process that could reach its port could fetch shuffle partition data. The server now requires the cluster token when token auth is on, the reducer attaches it, and an auth rejection is raised as `AuthenticationError` without retrying. Closes claimed issue #68725. |

### Open

| Opened | PR | Description |
|---|---|---|
| 2026-12-06 | [#68870 — [Data] Fix MCAP V2 read crash when an unindexed file shares a read task](https://github.com/ray-project/ray/pull/68870) | V2 `read_mcap` failed at listing time when an MCAP file without a chunk index was read in the same task as an indexed file. Fixes #68868. |
| 2026-12-06 | [#68866 — [Data] Preserve listing order in OnlineBinPacker](https://github.com/ray-project/ray/pull/68866) | Follow-up to #68650 for V2 `read_parquet`. `OnlineBinPacker` ignored `preserve_order`: it packed first-fit and merged repeated paths into one bin, so `read_parquet([a, b, a])` came back as `a, a, b`. With ordering on, it now packs next-fit and seals a bin before a repeated path would merge out of order. Fixes #68646. |
| 2026-12-01 | [#68699 — [Draft][Data] Introduce DAG common subexpression elimination](https://github.com/ray-project/ray/pull/68699) | First step toward plan-level reuse: an opt-in (`DataContext._enable_plan_dag_cse`) path that materializes one shared join subplan once and lets each downstream branch read its result, instead of recomputing the joins per branch. Benchmarks show **1.54x–2.49x** speedups on shared join chains and **1.27x** on DBGEN (TPC-H) SF1 Q2, with no regression on unshared plans. Closes #66837. |
| 2026-11-16 | [#68190 — [Data] Fix early stopping in streaming split benchmark](https://github.com/ray-project/ray/pull/68190) | Checks the `--early-stop` flag's boolean value instead of `is not None`, so the `regular` and `regular_equal` benchmarks only stop early when asked. Fixes #68117. |
| 2026-11-16 | [#68189 — [Data] Reuse eligible operator snapshot within budget updates](https://github.com/ray-project/ray/pull/68189) | `ReservationOpResourceAllocator.update_budgets()` computed the eligible-operator list twice per call. Both phases now share one snapshot, cutting update time by about 2–3.6% across 50–1000 operator topologies. |

## Reviewed PRs

_None this period._

## Other Contributions

### Issues filed

| Date | Issue | Description |
|---|---|---|
| 2026-12-06 | [#68868 — [Data] V2 `read_mcap` fails when an unindexed file shares a read task with an indexed file](https://github.com/ray-project/ray/issues/68868) | Bug report with a reproduction script. Addressed by #68870. |
| 2026-11-29 | [#68649 — [Data] Resolve and propagate effective preserve_order before physical planning](https://github.com/ray-project/ray/issues/68649) | Proposes resolving the effective ordering setting once before planning and passing it to listing, partitioning and execution. Fixed by #68650. |
| 2026-11-29 | [#68648 — [Data] V2 read_orc ignores preserve_order and returns files out of order](https://github.com/ray-project/ray/issues/68648) | Bug report for V2 ORC ordering. Fixed by #68650. |
| 2026-11-29 | [#68646 — [Data] V2 read_parquet reorders row groups and files under `preserve_order=True`](https://github.com/ray-project/ray/issues/68646) | Bug report for V2 Parquet ordering. Addressed by #68866. |
| 2026-11-29 | [#68636 — [Data] `iter_batches()` silently drops every row for zero or negative `batch_size`](https://github.com/ray-project/ray/issues/68636) | `iter_batches(batch_size=0)` or a negative value yielded no batches instead of raising. Fixed by [@bit0620](https://github.com/bit0620) in #68752. |

### Issues claimed

| Issue | Description |
|---|---|
| [#68725 — [Data] Disk shuffle `ShuffleFileServer` (Arrow Flight) does not enforce Ray token auth](https://github.com/ray-project/ray/issues/68725) | Filed by [@owenowenisme](https://github.com/owenowenisme). Fixed by #68761. |

### Follow-ups from last period

- [#66837](https://github.com/ray-project/ray/issues/66837) (plan-level common subtree reuse, claimed in September) now has a draft PR, #68699.
- [#68117](https://github.com/ray-project/ray/issues/68117) (streaming split benchmark early stopping, filed in October) has a fix in review, #68190.
