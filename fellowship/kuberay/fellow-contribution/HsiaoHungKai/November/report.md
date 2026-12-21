# KubeRay Report

## Summary

From 2026/11/16 to 2026/12/15, I have:

- **opened 4 PRs**: 1 merged and 3 still open
- **merged 2 more PRs** that I opened before 2026/11/16 (kuberay#5518, ray#68064)
- **got 4 PRs approved** (kuberay#5464, kuberay#5491, ray#68064, ray#68230)
- **opened 2 issues**
- **reviewed 3 PRs**

## Merged PRs

| PR | Description |
| -- | ----------- |
| [ray#68230](https://github.com/ray-project/ray/pull/68230) [Doc][KubeRay] Add the operator namespace to helm upgrade commands | Several `helm upgrade` commands in the KubeRay docs did not pass `-n`, so they failed when the operator was installed in its own namespace. The PR adds the operator namespace to these commands. |
| [ray#68064](https://github.com/ray-project/ray/pull/68064) [Doc][KubeRay] Fix RayService upgrade step that leaves the new RayCluster unready | The RayService user guide changed `rayVersion` to trigger a zero downtime upgrade, but the new Pods then failed their health probes and the upgrade never finished. The PR changes the step to update the head memory limit instead. |
| [kuberay#5518](https://github.com/kuberay-project/kuberay/pull/5518) [Test] Lower Locust warmup RPS threshold to deflake incremental upgrade e2e | The Locust warmup waited for RPS ≥ 400, but slower CI runners top out around 360–400, so the incremental upgrade tests were flaky. The PR lowers the threshold to 300. |

## Open PRs

| PR | Description |
| -- | ----------- |
| [kuberay#5575](https://github.com/kuberay-project/kuberay/pull/5575) [RayJob] Fail a Running RayJob instead of re-creating its deleted RayCluster | When the RayCluster of a `Running` RayJob is deleted, the controller creates a new RayCluster, but the old job is gone with it. I opened [kuberay#5555](https://github.com/kuberay-project/kuberay/issues/5555) first. The PR fails the RayJob with reason `RayClusterNotFound`, or retries on a new RayCluster when `backoffLimit` allows it. |
| [kuberay#5604](https://github.com/kuberay-project/kuberay/pull/5604) [CI] Update Dependabot gomod directories to match current Go modules | `dependabot.yml` listed Go module directories that no longer exist and missed current ones, so some modules never got dependency updates. I opened [kuberay#5603](https://github.com/kuberay-project/kuberay/issues/5603) first. The PR updates the directory list. |
| [kuberay#5635](https://github.com/kuberay-project/kuberay/pull/5635) [RayCluster][Kueue] Delete Services during suspension | Suspending a RayCluster (`spec.suspend` or `spec.idleSuspend`) deleted its Pods but left the head, serve and headless Services behind, unlike the other KubeRay suspend paths ([kuberay#4876](https://github.com/kuberay-project/kuberay/issues/4876)). The earlier PR [kuberay#4935](https://github.com/kuberay-project/kuberay/pull/4935) had been inactive, so I asked its author if I could take it over with credit. The PR deletes those Services during suspension and recreates them on resume. |

## Addressing Review Feedback

| PR | Description |
| -- | ----------- |
| [kuberay#5491](https://github.com/kuberay-project/kuberay/pull/5491) [ray-operator] Fail RayJob when the selected RayCluster is suspended | **Justin** asked for a recovery hint, so the message now ends with "Resume the RayCluster and resubmit the RayJob." **Cheyu** tested the PR with Kueue and found that the RayJob almost always failed, because Kueue creates its RayClusters suspended and unsuspends them on admission. I changed the RayJob to wait while the selected RayCluster is queued by Kueue, but still fail at once if it is idle-suspended. Cheyu also found that during Kueue preemption the RayCluster still shows `Ready` for a few seconds, so I made the RayJob wait in that case too. **Andrew** tested it live with Kueue v0.21.0 and found that the message still told users to set the `kueue.x-k8s.io/queue-name` label on a cluster that already had it. Now only a non-empty label counts as queued, and the hint is added only when the cluster is not queued. Approved by Justin and Cheyu. |
| [kuberay#5575](https://github.com/kuberay-project/kuberay/pull/5575) [RayJob] Fail a Running RayJob instead of re-creating its deleted RayCluster | **machichima** suggested a `getRayClusterInstance` helper, so the `Running` step now gets the RayCluster once without creating it. I also made `clusterSelector` mode fail when the RayCluster is missing. At machichima's request I manually tested `backoffLimit` 0 and 1, every submission mode and `clusterSelector` mode, posted the results, and then added 3 e2e tests for these cases. machichima and **Andrew** both found a duplicate `RayClusterNotFound` event, which I fixed, and the unit test now asserts exactly one event. |
| [kuberay#5464](https://github.com/kuberay-project/kuberay/pull/5464) [ray-operator] Ignore NotFound when deleting unhealthy Pods | **win5923** suggested a `switch` in the `deletePod` error handling for readability, a simpler test assertion, and removing a comment that was not needed. I applied all three, and win5923 approved the PR. |
| [ray#68230](https://github.com/ray-project/ray/pull/68230) [Doc][KubeRay] Add the operator namespace to helm upgrade commands | **Douglas** from the Ray docs team pointed out that, now that the observability command runs, `--version 1.2.2` would roll users back, so I pinned `1.7.0` and updated the screenshots. I also applied his upgrade guide suggestions for readers whose operator is in `default`, and fixed the stale `RayClusterStatusConditions` feature gate wording in the same PR. |
| [kuberay#5635](https://github.com/kuberay-project/kuberay/pull/5635) [RayCluster][Kueue] Delete Services during suspension | I explained the `headServiceOptional` line carried over from kuberay#4935, and kept the single `IsControlledBy` loop instead of the bot's suggestion to avoid copying Services, because there are at most three of them. |

## Issues

| Issue | Description |
| ----- | ----------- |
| [kuberay#5555](https://github.com/kuberay-project/kuberay/issues/5555) [Feature] Fail the RayJob instead of re-creating a deleted RayCluster in Running state | I found this while reviewing [kuberay#5547](https://github.com/kuberay-project/kuberay/pull/5547). Re-creating the RayCluster does not bring back the running job, so the RayJob should fail or retry instead. Fixed by kuberay#5575. |
| [kuberay#5603](https://github.com/kuberay-project/kuberay/issues/5603) [Bug] dependabot.yml lists stale Go module directories | Dependabot points at Go module directories that no longer match the repository. Fixed by kuberay#5604. |

## Reviews

| PR | Description |
| -- | ----------- |
| [kuberay#5547](https://github.com/kuberay-project/kuberay/pull/5547) [RayJob] Add pending-node idle termination gate until the RayCluster is first ready (closed) | I pointed out that the `ray.io/pending-node-idle-termination-gate` annotation is never removed if the RayCluster is re-created while the RayJob is `Running`. This led me to open kuberay#5555. |
| [kuberay#5552](https://github.com/kuberay-project/kuberay/pull/5552) [Fix][RayJob] Clean up the head Service after cluster deletion | Two functions call `GenerateHeadServiceName` separately, so the Service name could drift if one changes. I suggested sharing the call, and asked why the tests were in a new file. |
| [kuberay#5619](https://github.com/kuberay-project/kuberay/pull/5619) [Test][RayCluster] Check the right object in status conditions envtest | Approved. I noted that the failing nightly check was unrelated and that merging kuberay#5518 might fix it. |
