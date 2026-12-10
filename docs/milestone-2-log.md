# Milestone 2 log: mobile-ai-harness v2.1 on Leafly

Hypothesis: the v2.1 harness lets an agent deliver a dual-platform feature with fewer
undetected deviations and clearer state than an unstructured workflow.
Limits: n=1 per arm. This finds failures; it does not prove an advantage.

## Baseline (v2.0 loop, before migration)
- verify-feature --check-board: <ok / fail>
- selftest-gate: <ok / fail>

## Metrics per feature
| Metric | With harness | Control |
| --- | --- | --- |
| Feature | | |
| Sessions needed | | |
| Human interventions (correct, re-prompt, unblock) | | |
| Spec deviations caught (by whom) | | |
| Tests added | | |
| Parity differences found | | |
| Handoff worked after a restart? | | |
| Time to sensors green (each platform) | | |

## Friction log
| When | What happened | Fix (rule / spec / test) |
| --- | --- | --- |