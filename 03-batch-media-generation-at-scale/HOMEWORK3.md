# Module 3 Homework — Batch Media Generation at Scale

## Christmas Greeting Card Factory

Production AI Agents for Media Generation — 2026
DataTalksClub and Nebius

## Objective

Build a scalable Christmas greeting card generation
pipeline using parallel serverless GPU Spot Jobs,
interruption recovery, cost monitoring, automated
vision evaluation, and runtime stopping conditions.

## Technology Stack

- Python and Jupyter Notebook
- Nebius AI Cloud
- NVIDIA H100 Spot GPUs
- Sana image generation model
- Nebius Object Storage (S3-compatible)
- Nebius Token Factory
- Google Gemma 3 27B IT vision model
- Pydantic AI
- Structured JSON output

## Execution Configuration

| Parameter | Value |
|---|---:|
| Total orders | 200 |
| Batch size | 25 |
| Planned batches | 8 |
| Maximum parallel Jobs | 2 |
| Maximum planned Job attempts | 9 |
| Intentional interruption checkpoint | 5 images |
| Budget | $5.00 |
| Runtime limit | 90 minutes |
| Individual Job timeout | 12 minutes |
| Minimum acceptance rate | 40% |
| Estimated Spot GPU hourly rate | $2.074 |

## Execution Results

| Metric | Result |
|---|---:|
| Valid illustrations generated | 50 |
| Workload completion | 25% |
| Spot Job attempts | 3 |
| Peak parallel Jobs | 2 |
| Completed before interruption | 5 |
| Generated during recovery | 20 |
| Regenerated illustrations | 0 |
| Original fingerprints unchanged | Yes |
| Reviewed illustrations | 5 |
| Accepted illustrations | 1 |
| Acceptance rate | 20% |
| Wall-clock time | 27.24 minutes |
| Estimated GPU cost | $0.739171 |
| Estimated judge cost | $0.000385 |
| Total estimated cost | $0.739557 |

## Homework Answers

1. Actual wall-clock time: 27.24 minutes
2. Highest number of concurrent Spot Jobs: 2
3. Total estimated cost: $0.739557
4. Number of regenerated illustrations: 0

## Interruption and Recovery

The first Spot Job was intentionally cancelled after
five valid illustrations had been generated.

The completed illustrations were fingerprinted using
SHA-256 hashes. A replacement Job processed only the
remaining 20 orders.

Recovery verification confirmed that all five original
illustrations remained unchanged and no completed
orders were regenerated.

The replacement Job and the second batch Job were
executed concurrently.

## Vision Judge Compatibility

The initial vision evaluation encountered an HTTP 400
error related to conversation role alternation.

The issue was resolved using Pydantic AI NativeOutput
and combining the review instructions and picture brief
into a single user message.

The corrected judge successfully returned structured
verdicts, reasons, suggested fixes, and token usage.

## Quality-Based Stopping Condition

The workflow stopped after reviewing five illustrations.

Only one illustration received a PASS verdict, resulting
in a 20% acceptance rate, below the predefined minimum
of 40%.

The remaining 150 orders were not submitted.

Outcome: stopped_on_quality_limit

The elapsed time includes troubleshooting and the
corrected review attempt.

## Cost Management

The estimated execution cost was $0.739557, approximately
14.79% of the configured $5 budget.

Costs are estimated from Job durations, the configured
Spot GPU rate, and reported vision model token usage.
Storage and other ancillary charges are excluded.

## Resource Cleanup

Final verification confirmed:

- No active GPU Jobs
- Both GPU endpoints stopped
- No active DevLabs
- Local and S3 summary files matched
- Live execution mode disabled

## Deliverables

- [Homework notebook](code/homework3.ipynb)
- [Execution summary](code/homework3-summary.json)

## Key Learnings

- Parallel GPU Jobs improve batch processing throughput.
- Spot interruption recovery avoids duplicate generation.
- SHA-256 fingerprints provide recovery evidence.
- Batch sizing reduces repeated startup overhead.
- Structured vision evaluation supports quality monitoring.
- Budget, deadline, and quality safeguards control execution.
- Model API compatibility should be tested before large runs.

