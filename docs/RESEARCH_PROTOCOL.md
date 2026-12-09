# Research protocol — proposed v0.1

## Question and hypotheses

Can adaptive orchestration improve successful task completion at equal resource budgets compared with a single agent or fixed-role multi-agent workflow?

- H1: Adaptive routing increases the proportion of tasks passing independent acceptance tests.
- H2: Structured memory and error feedback reduce repeated failures and rework on related tasks.
- H3: Resource-aware selection reduces cost per successful task without unacceptable quality loss.

These hypotheses are untested; null or adverse outcomes are valid findings.

## Experimental design

Use versioned, legally reusable software tasks with fixed starting commits and hidden or independent acceptance tests. Include bug fixes, small features and refactoring tasks. Compare three arms: single agent; fixed-role multi-agent coordination; adaptive orchestration. Add ablations for memory, feedback and resource routing when feasible. Hold task inputs, available tools and resource ceilings constant; document model versions and provider limitations. Where model differences cannot be controlled, report that limitation explicitly.

Randomize task order where feasible and repeat trials with recorded configurations. Begin with a pilot to estimate variability and set the final sample size. Isolate each run; prevent cross-arm memory contamination. Do not use evaluation answers in prompts. Record failed and timed-out runs rather than excluding them.

## Metrics

- Primary: fraction of tasks passing acceptance tests within budget.
- Secondary: cost per successful task (where measurable), token consumption, elapsed time, regression failures, number of retries, human interventions, error recovery rate.
- Report local compute separately from metered API costs and subscription entitlements. Record unavailable telemetry as missing rather than inventing estimates.

Report per-arm sample counts, uncertainty intervals, task-level paired comparisons where appropriate, and observed trade-offs. Preserve run manifests, starting revisions, tool versions and sanitized logs.

## Proposed use of Google Antigravity

Subject to eligibility and actual access, evaluate Antigravity as an authorized agent workspace for implementation, parallel task execution, verification and comparative experiments. Do not assume any particular model, quota or integration is available. Separate non-commercial research usage from any commercial development.

## Safety and reproducibility

Use least-privilege credentials, sandboxed execution, explicit budgets and approval gates for external side effects. Do not bypass quotas or account restrictions. Keep private repositories and sensitive logs out of public datasets. Require review before publishing or deploying code. Document deviations from this protocol.
