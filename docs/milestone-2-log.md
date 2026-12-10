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
| Migration | Validator crashed with a Python traceback on the legacy array board instead of saying "run import-legacy" | Template improvement: friendly error |
| Migration | Validator required POSIX sh for every script; Leafly's gate needs bash | Template: BASH_SCRIPTS declaration (merged) |
| ...otras filas que ya añadiste... | | |
| CI, first run | Leafly's own scripts (verify-feature.sh, init.sh, selftest-gate.sh) assumed the v1 board (a list) and broke on the v2 board (an object); init.sh also looked for status "pending" while v2 uses "planned" | Scripts accept both formats. Lesson: after changing a shared data format, run EVERY consumer locally (init.sh, selftest, gate), not only the new validator |