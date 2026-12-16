# Ray Monthly Contribution Report — November 2026

**Contributor:** [@GNITOAHC](https://github.com/GNITOAHC) · **Repository:** [ray-project/ray](https://github.com/ray-project/ray) · **Area:** Ray Serve

## Summary

In November two bug fixes merged in Ray Serve, one new PR was opened, and work continued on one PR and one issue from October. The table lists every PR and issue with new activity in November. Status is as of 2026-12-17.

| PR / Issue | Title | November activity | Status | Diff |
|----|-------|-------------------|--------|------|
| [#67210](https://github.com/ray-project/ray/pull/67210) | [serve] Drain buffered gRPC stream messages before raising stream error | 2 approvals, maintainer review addressed | Open (awaiting maintainer re-review) | +178 / -8 |
| [#67494](https://github.com/ray-project/ray/issues/67494) (issue) | [Serve] Gang scheduling + autoscaling: bounds that aren't multiples of gang_size cause DEPLOY_FAILED or endless scale flapping | Second community fix PR opened | Open | — |
| [#67923](https://github.com/ray-project/ray/pull/67923) | [serve] Observe the result of rank reassignment reconfigures | Opened 2026-11-07, merged 2026-11-17 | Merged | +244 / -11 |
| [#68085](https://github.com/ray-project/ray/pull/68085) | [serve] Drop completed requests from the multiplexed model ID index | Opened 2026-11-12, merged 2026-11-18 | Merged | +97 / -14 |
| [#68371](https://github.com/ray-project/ray/pull/68371) | [serve] Keep rolling window buckets on a fixed time grid | Opened 2026-11-19 | Open (awaiting review) | +24 / -1 |

## Details

### #67923 — Unchecked rank reassignment reconfigures
- **Problem:** When the controller renumbers replica ranks (for example, a 4 → 2 downscale turns ranks 2,3 into 0,1), `DeploymentState._reconfigure_replicas_with_new_ranks` sends a `reconfigure` RPC to a running replica and never checks the result. A failure left `serve.get_replica_context().rank` on the old value with no Serve log, a hang gave no signal at all, and the latency histogram was never recorded on success.
- **Fix:** Add a non-blocking `check_reconfigure_done()` and track renumbered replicas in `_pending_rank_reconfigures`. Each controller tick records the latency on success, logs a Serve error with the replica ID, new rank and traceback on failure, and warns once if the reconfigure is still running after `SLOW_STARTUP_WARNING_S`. A later config update that supersedes the reconfigure takes over watching its result.
- **Review:** A maintainer asked whether a failure should restart the replica or mark the deployment unhealthy; the PR keeps to logging, so behavior doesn't change. Following another reviewer's feedback, tests were added for the latency, slow-warning and stopped-replica paths. Merged on 2026-11-17.

### #68085 — Memory leak in the multiplexed model ID index
- **Problem:** Request routers never removed finished multiplexed requests from `_pending_requests_by_model_id`, so each one kept its `args`/`kwargs` alive. `FIFOMixin` routers (including the default `PowerOfTwoChoicesRequestRouter`) kept the last request of every model ID. Other routers (`ConsistentHashRouter`, `KVAwareRouter`, `PrefixCacheAffinityRouter`) kept every multiplexed request, so memory grew with traffic, for example on every LoRA request in Serve LLM. Cancelled requests were never cleaned up in any router.
- **Fix:** `_remove_pending_request_from_indices` now also pops finished entries from the front of the request's model ID deque, and drops the key once the deque is empty. The cost stays amortized O(1) and routing behavior doesn't change. Following review, the cleanup is shared with the lookup path through `RequestRouter._first_pending_request_for_model_id`. Merged on 2026-11-18.

### #68371 — Rolling window buckets stretch under sparse traffic (in review)
- **Problem:** `_RollingWindowBase._rotate_buckets_if_needed` set `last_rotation_time = now` after rotating, which threw away the partial-bucket time left over on every rotation. Under sparse traffic, each bucket could stretch to twice its configured length. As a result, `serve_replica_utilization_percent` over-reported by up to about 2x, and spikes in `serve_deployment_max_processing_latency_ms` stayed visible for up to about twice the window.
- **Fix:** Advance `last_rotation_time` by whole bucket lengths so bucket boundaries stay on a fixed grid. A new regression test fails on master (`10.0 != 7.0`) and passes with the fix. Opened 2026-11-19; a review was requested on 2026-12-01, and a maintainer asked other Serve owners to review it on 2026-12-03.

### #67210 — Buffered gRPC stream chunks lost on failure (in review)
- **Problem:** `MessageQueue.get_one_message` raised a stored error before it returned messages that were already queued, so a failure partway through a gRPC stream dropped every chunk received but not yet read.
- **November progress:**
  - Two community reviewers approved. One of them killed a replica mid-stream: master returned 0 chunks, and this PR returned all of them before the error.
  - Following one approver's suggestion, the failed-stream tests now share one setup helper.
  - A maintainer requested changes on 2026-11-09. All of them were addressed on 2026-11-10:
    - `cancel()` now records the cancellation locally, so a read right after it can't return a buffered chunk.
    - The transport error test now raises the error a dying replica actually produces (`AioRpcError(UNAVAILABLE)`).
    - A test that didn't cover a real failure was removed.
  - The bot marked the PR stale on 2026-11-24, and the label was removed on 2026-11-26. A re-review was requested on 2026-12-01.

### #67494 — Gang-size alignment with autoscaling (issue)
- **November progress:** A community contributor opened [#68056](https://github.com/ray-project/ray/pull/68056) for the runtime half of the proposed fix, rounding capacity-adjusted replica counts to whole gangs.
- **Status of the fixes (as of 2026-12-17):** Neither fix has landed. #68056 is closed without being merged. [#67507](https://github.com/ray-project/ray/pull/67507), which was reviewed in October, changed approach in November to treat `num_replicas` and the autoscaling bounds as gang counts. A bot closed it as stale on 2026-12-11.
