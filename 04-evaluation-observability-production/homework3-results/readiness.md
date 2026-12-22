# Production Readiness: Christmas Greeting Card Factory

Run ID: homework3-christmas-v1
Assessment date: 2026-12-22
Purpose: Research and education
Data source: Actual Module 3 Homework run

## Readiness checklist

| Row | Status | Evidence | Owner and target date |
|---|---|---|---|
| Interruption recovery | GREEN | Resumed after 5 pictures; zero regenerated records; fingerprints unchanged; recovery verified. Source: summary.json | N/A |
| Safety | RED | Quality stop triggered correctly at 20% acceptance against a 40% minimum. Only 5 of 50 images reviewed; human-AI agreement is 20%. Delivery enforcement and safety coverage require verification. | Project owner, 2026-12-31 |
| Permissions | RED | Spending was $0.739557 against a $5 budget. Secrets scan passed across 66 files. Credential scopes remain unverified. | Project owner, 2026-12-31 |
| Model licences | RED | Course documentation supports research and educational use. Current model terms require independent verification. Commercial use is not approved. | Project owner, 2026-12-31 |
| AI-content marking | RED | AI-generated content disclosure and metadata marking are not implemented. | Project owner, 2026-12-31 |

## Evaluation evidence

- Generated illustrations: 50
- Reviewed illustrations: 5
- AI accepted: 1
- AI rejected: 4
- Unreviewed: 45
- Human acceptance: 100% of golden set
- AI acceptance: 20% of reviewed set
- Human-AI agreement: 20%
- False rejection rate: 80% against human labels
- False acceptance rate: Not measurable
- Review coverage: 10%

Sources: evals.json and judge_comparison.csv

## Remediation plan

1. Expand the golden set with positive and negative examples.
2. Calibrate the judge rubric for signatures, age and style.
3. Verify delivery blocks rejected and unreviewed assets.
4. Reduce GPU startup and model-loading overhead.
5. Verify least-privilege credential scopes.
6. Confirm current model licence terms.
7. Implement AI-generated content disclosure.
8. Repeat evaluation and SLO checks before release.

Target dates are proposed remediation dates.

## Final decision

NO-GO: Two of three SLO targets failed, and four
production readiness controls remain unresolved.
The factory remains suitable for controlled research
and educational experimentation, not production release.
