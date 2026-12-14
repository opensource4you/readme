# Ray Contribution Report — November 1 to December 14, 2026

[Efutrrionpy](https://github.com/Efutrrionpy) · Ray Data

## Summary

I opened **1 pull request** that merged, filed **2 issues**, and reviewed **3 pull requests**. I also proposed a change to how the Avro reader handles column types.

## Merged Pull Request

### [#68426 — Preserve dataset column order in `write_sql`](https://github.com/ray-project/ray/pull/68426)

I opened the fix on November 21. When the Dataset's column order is known, all write tasks now use that order and look up values by name. When it's unknown, Ray checks for inconsistent column orders across tasks. The check can report an error after tasks have committed rows.

During review, I removed an extra schema read. A reviewer [confirmed](https://github.com/ray-project/ray/pull/68426#pullrequestreview-6074797200) that the user function ran 20 times for 20 blocks, down from 21. The PR [merged on December 5](https://github.com/ray-project/ray/commit/443fc1ac85530c1bf5e21a27740f76a05efca8ad).

## Issues

### [#68293 — Silent column swaps in `write_sql`](https://github.com/ray-project/ray/issues/68293)

On November 18, I reported the bug fixed in #68426. My SQLite reproduction showed that splitting the same input into two blocks changed the second row from `(21, 22)` to `(22, 21)`.

### [#69022 — A column UDF returning a NumPy array broadcasts it to every row](https://github.com/ray-project/ray/issues/69022)

On December 12, I reported that every row received the entire array `[2, 4, 6]` on Arrow blocks. I traced this to Ray treating the array as a scalar and provided a reproduction. Another contributor [confirmed the behavior on Windows](https://github.com/ray-project/ray/issues/69022#issuecomment-7669841393).

## Reviewed Pull Requests

### [#68852 — Preserve the unified Dataset schema after execution](https://github.com/ray-project/ray/pull/68852)

On December 5, I [reported a regression](https://github.com/ray-project/ray/pull/68852#discussion_r4810948728) that broke iteration when a column contained tensors in one block and Python objects in another. The author [reproduced it and added a regression test](https://github.com/ray-project/ray/pull/68852#discussion_r4835030289). They also [moved schema reconciliation into the shared execution path](https://github.com/ray-project/ray/pull/68852#discussion_r4835033856) after I flagged the same first-block assumption in `split()` and `to_arrow_refs()`.

### [#68522 — Fix disk shuffle directory leaks on mid-map cancellation](https://github.com/ray-project/ray/pull/68522)

On November 25, I [reported a race](https://github.com/ray-project/ray/pull/68522#discussion_r4695033511) where a cancelled mapper could finish creating a directory after cleanup had run. The author [reproduced it](https://github.com/ray-project/ray/pull/68522#discussion_r4707657769), made cleanup wait for the mapper to finish, and added a regression test for cancellation during `mkdir`.

### [#68403 — Skip filtered-out WebDataset tar member payloads](https://github.com/ray-project/ray/pull/68403)

On November 21, I [pointed out](https://github.com/ray-project/ray/pull/68403#pullrequestreview-6002696576) that streaming tar reads still pass over skipped members. The author [updated the comparison table](https://github.com/ray-project/ray/pull/68403#issuecomment-7060164717) to clarify that only selected payloads are loaded into memory.

## Community Discussion

### [#68307 — Migrate the Avro reader to DataSource V2](https://github.com/ray-project/ray/issues/68307#issuecomment-7621780033)

On December 11, I volunteered to work on the Avro reader and proposed using the file schema to preserve decimal precision and map types across blocks.
