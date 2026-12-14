# wuallen57730 Monthly Contribution Report

- GitHub: https://github.com/wuallen57730
- Slack: https://opensource4you.slack.com/team/U0B8264S5TM
- Period: 2026-11-16 to 2026-12-15 (last updated 2026-12-11)

## Summary

PR: 3 (0 merged, 3 in review; 0 new this period), Code Review: 0, Issue Discussion: 0 new

Changes since the October report:

- #5410 got a second approval from win5923 on 2026-12-11, after I pinged maintainers and rebased it. Waiting to be merged.
- #5395 is likely to be dropped after discussion with machichima, because it would be a regression of the HA design in #1808. #5238 is still waiting for review.

## PR

### In Review

- [[RayService] Set worker serve label from Serve proxy status #5395](https://github.com/kuberay-project/kuberay/pull/5395) (carried over from October)
  - The PR sets a worker's `ray.io/serve` label to `true` only when a `HEALTHY` Serve proxy runs on it, without changing the readiness probe. Part of [#4994](https://github.com/kuberay-project/kuberay/issues/4994).
  - October: requested review from machichima and pinged again on 2026-11-08. On Slack (2026-11-09 to 11-11, not included in the October report), machichima pointed out that [#1808](https://github.com/kuberay-project/kuberay/pull/1808) relies on the readiness probe instead of the label on purpose, so this change would be a regression for HA. We first planned to discuss it with kevin85421 at the KubeRay sync, then agreed to wait for the issue reporter to show any error case beyond the NotReady state and noisy events.
  - This period: the reporter replied on 2026-12-02 with a use case (worker groups that run only tasks or jobs) but no new error case, and machichima suggested running such workers as a separate RayCluster. The original behavior will most likely stay, so this PR is likely to be closed.
- [[CI][History Server] Move historyserver lint false positives out of the burn-down TODO #5410](https://github.com/kuberay-project/kuberay/pull/5410) (carried over from October)
  - The PR moves five `historyserver/` lint false positives out of the burn-down TODO, fixing some in code and marking the rest with inline `//nolint` and a reason. Closes [#5279](https://github.com/kuberay-project/kuberay/issues/5279).
  - October: approved by CheyuWu on 2026-10-24, with some CI checks not finished.
  - This period: pinged win5923 (whom CheyuWu had asked to check it) and rueian on 2026-12-11. win5923 asked for a rebase onto master, which I did the same day, and then approved the PR. All 34 CI checks pass, and it is waiting for a maintainer to merge it.
- [[History Server][CI] add unit tests for the list API filters #5238](https://github.com/kuberay-project/kuberay/pull/5238) (carried over from September)
  - The PR adds table-driven unit tests for `historyserver/pkg/utils/filter.go`, raising its coverage from 0% to 98.8%. Part of [#5222](https://github.com/kuberay-project/kuberay/issues/5222).
  - This period: no update. It has had no review since it was opened on 2026-09-03.

## Code Review

None in this period.

## Issue Discussion

No new comments from me in this period. Updates on the issues from earlier reports:

- [#4994](https://github.com/kuberay-project/kuberay/issues/4994) RayService worker readiness with `proxy_location=HeadOnly`
  - October: after the Slack discussion with me, machichima commented that the NotReady state and noisy events are expected trade-offs of the HA design in [#1808](https://github.com/kuberay-project/kuberay/pull/1808), and asked the reporter whether there are other error cases.
  - This period: lust4life (2026-12-02) agreed with the reason for #1808 but described worker groups that only run tasks or jobs, and machichima (2026-12-04) suggested deploying them as a separate RayCluster. No new error case was reported, which is why #5395 is likely to be dropped.
- [#5256](https://github.com/kuberay-project/kuberay/issues/5256) Make webhook and reconciliation validation consistent
  - September: posted the implementation plan. The issue is assigned to me.
  - This period: no update. The plan is still waiting for a maintainer reply.
