# SLO check: homework3-christmas-v1

<!-- slo-check:start -->

Source: `trace_metrics.json (MLflow traces)`

| Target | Threshold | Actual | Result | Why this target |
|---|---|---|---|---|
| Success rate | >= 0.9 | 0.02 | **FAIL** | Only judge-accepted assets count, so this also guards quality. Below 9 in 10, a 1,000-record run leaves 100+ records to fix by hand. |
| p95 time per asset (s) | <= 60 | 0.992 | PASS | At 60 s per asset, 10 parallel workers finish a 1,000-record run in under 2 hours. |
| Cost per accepted asset ($) | <= 0.012 | 0.739557 | **FAIL** | The budget allows $12 per 1,000 accepted cards, start-up cost included. |

**SLO: FAIL (2 of 3 targets missed)**

Evidence for `readiness.md`:

- Judge coverage: 5 of 50 pictures reviewed (review the rest: judge_live.py --all)
- Recovery: green: resumed after 5 pictures; regenerated_count = 0
- Permissions (secrets part only; budgets and key scopes are yours to state): green: secrets scan clean (66 files)

<!-- slo-check:end -->

## Go / no-go decision

The rule: **go** if the SLO passes and `readiness.md` has no red row. **Go with conditions** if
the SLO passes and every red row has an owner and a date. Otherwise **no-go**.

**NO-GO.** The run failed the success-rate and cost-per-accepted-asset SLO targets, despite passing the p95 latency target. Judge calibration, review coverage, fixed GPU overhead and outstanding readiness controls must be addressed before release.
