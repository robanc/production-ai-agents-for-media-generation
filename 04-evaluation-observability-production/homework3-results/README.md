# Module 04 - Evaluation, Observability and Production

## Project: Christmas Greeting Card Factory

Completed: December 22, 2026

This implementation evaluates the actual Module 3
Homework run, homework3-christmas-v1, using existing
generated assets, human labels, AI judge reviews,
MLflow traces and production readiness checks.

## Lessons completed

| Lesson | Topic | Status |
|---|---|---|
| 4.1 | Evaluating Media Quality | Completed |
| 4.2 | Fine-Tune Style | Optional - deferred |
| 4.3 | Tracing Runs with MLflow | Completed |
| 4.4 | Production Readiness and Go/No-Go | Completed |

## Implementation notebooks

- [Media Quality Evaluation](../code/nb-media-quality-evaluation.ipynb)
- [MLflow Tracing](../code/nb-tracing-mlflow-homework3.ipynb)
- [Production Readiness](../code/nb-production-readiness-homework3.ipynb)

## Evaluation results

| Metric | Result |
|---|---:|
| Requested records | 200 |
| Generated illustrations | 50 |
| Reviewed illustrations | 5 |
| AI accepted | 1 |
| Human acceptance | 100% |
| AI acceptance of reviewed images | 20% |
| Human-AI agreement | 20% |
| False rejection rate | 80% |
| Review coverage | 10% |
| Style match on golden set | 100% |
| MLflow traces | 51 |
| Overall success rate | 2% |
| p95 time per timed asset | 0.992 seconds |
| Historical run cost | $0.739557 |
| Fixed infrastructure cost share | 98.45% |
| Cost per accepted asset | $0.739557 |
| Regenerated records after interruption | 0 |

## Production SLO

| Target | Threshold | Actual | Result |
|---|---|---|---|
| Success rate | >= 90% | 2% | FAIL |
| p95 latency | <= 60 seconds | 0.992 seconds | PASS |
| Cost per accepted asset | <= $0.012 | $0.739557 | FAIL |

## Production decision

NO-GO.

The quality gate correctly stopped the original run.
Two of three SLO targets failed. Judge calibration,
review coverage, GPU overhead, credential scopes,
model licence verification and AI-content marking
require further work before production release.

## Evidence

- [Human evaluation labels](labels.csv)
- [Evaluation metrics](evals.json)
- [Trace metrics](trace_metrics.json)
- [Secrets scan](secrets_scan.json)
- [SLO report](slo.md)
- [Production readiness](readiness.md)
- [Capstone brief](capstone_brief.md)

## Cost management

Module 04 reused existing Module 3 artifacts.
MLflow was hosted locally using WSL Ubuntu.

- New GPU jobs: 0
- New judge API calls: 0
- New cloud DevLabs: 0

The reported $0.739557 is the historical Module 3
run cost, not a new Module 04 expense.

## Lessons learned

- Human evaluation is essential for judge calibration.
- Unreviewed assets must not count as accepted.
- Fixed GPU overhead dominates small batch workloads.
- Interruption recovery prevents unnecessary regeneration.
- Production release decisions must be evidence-based.
- A failed SLO is a useful engineering finding.

## Next steps

Apply these findings to the capstone project.
Expand the golden set, improve judge agreement,
reduce infrastructure overhead and implement
the remaining production readiness controls.
