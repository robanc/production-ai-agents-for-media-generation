# Capstone Brief: Christmas Greeting Card Factory

## What the factory does

The factory generates personalized Christmas greeting
cards for children from structured input records.
Each record contains personalization details used
to produce greeting text and a Christmas illustration
featuring a Cavalier King Charles Spaniel.

Image model: Efficient-Large-Model/Sana_1600M_1024px_diffusers
Vision judge: google/gemma-3-27b-it
Purpose: Research and education, not commercial use.

## SLO and last result

| Target | Threshold | Last result | Pass? |
|---|---|---|---|
| Success rate | >= 90% | 2% | FAIL |
| p95 time per asset | <= 60 seconds | 0.992 seconds | PASS |
| Cost per accepted asset | <= $0.012 | $0.739557 | FAIL |

Run: homework3-christmas-v1
Assessment date: 2026-12-22
Hardware: NVIDIA H100 preemptible GPU
Dataset: Actual Module 3 run, not a fixture
Requested records: 200
Generated records: 50
Reviewed records: 5
Accepted records: 1
Total historical cost: $0.739557
Budget: $5.00
Wall time: 27.24 minutes
Source: trace_metrics.json and summary.json

## Readiness checklist status

| Row | Status | Evidence | Owner and date |
|---|---|---|---|
| Interruption recovery | GREEN | Zero regenerated records; fingerprints unchanged | N/A |
| Safety | RED | Quality stop worked; limited review coverage and judge agreement | Project owner, 2026-12-31 |
| Permissions | RED | Budget passed; secrets scan clean; credential scopes unverified | Project owner, 2026-12-31 |
| Model licences | RED | Educational use documented; current terms require verification | Project owner, 2026-12-31 |
| AI-content marking | RED | Disclosure and metadata marking not implemented | Project owner, 2026-12-31 |

## Evaluation and observability

- Human acceptance: 100% of five golden-set images.
- AI judge acceptance: 20% of reviewed images.
- Human-AI agreement: 20%.
- False rejection rate: 80% against human labels.
- False acceptance rate: Not measurable.
- Style consistency: 100% of golden set.
- Review coverage: 10%.
- MLflow traces: 51, including one overhead trace.
- Fixed infrastructure cost share: 98.45%.
- Most expensive record: k26, costing $0.001521.
- Five records lack worker timing data.

Evidence: evals.json, labels.csv, judge_comparison.csv,
trace_metrics.json and secrets_scan.json.

## Decision

NO-GO. Two of three SLO targets failed and four
readiness controls remain unresolved. The factory
is suitable for controlled educational experimentation,
but not production release.

## Known risks and mitigation

- Judge disagreement: expand the golden set and
  calibrate the evaluation rubric.
- Limited review coverage: evaluate more assets.
- High fixed GPU overhead: increase batch utilization
  and minimize repeated model loading.
- Missing timing data: persist metrics incrementally.
- Credential scopes: verify least-privilege access.
- Model restrictions: verify current licence terms.
- AI-content marking: implement explicit disclosure.

Remediation dates are proposed, not committed deadlines.
