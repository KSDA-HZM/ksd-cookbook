# Kitchen-Rai Field Guide

This guide outlines the critique fields used for different task types. 
Add or edit rows below to customize which critique fields are used per task type.
If a task type is missing, Claude infers fields from general context.

## Web app / API
- **security** — Check for authentication flaws, injection risks, secret leakage, XSS/CSRF, privilege escalation, and data exposure.
- **performance** — Check for latency bottlenecks, memory/CPU waste, N+1 queries, missing caching, and inefficient algorithms.
- **correctness** — Check algorithm soundness, edge cases, concurrency bugs, race conditions, idempotency, and logical consistency.
- **maintainability** — Check code clarity, testability, coupling, naming, duplication, and future-proofing.
- **scalability** — Check horizontal scaling readiness, statelessness, bottlenecks, data growth limits, and load distribution.

## CLI tool
- **correctness** — Check algorithm soundness, edge cases, concurrency bugs, race conditions, idempotency, and logical consistency.
- **maintainability** — Check code clarity, testability, coupling, naming, duplication, and future-proofing.
- **UX** — Check flow clarity, error messages, discoverability, friction, and user journey completeness.
- **ops** — Check deployability, observability, rollback, config management, env parity, and monitoring.

## Data pipeline
- **correctness** — Check algorithm soundness, edge cases, concurrency bugs, race conditions, idempotency, and logical consistency.
- **performance** — Check for latency bottlenecks, memory/CPU waste, N+1 queries, missing caching, and inefficient algorithms.
- **scalability** — Check horizontal scaling readiness, statelessness, bottlenecks, data growth limits, and load distribution.
- **ops** — Check deployability, observability, rollback, config management, env parity, and monitoring.

## Frontend / UI
- **UX** — Check flow clarity, error messages, discoverability, friction, and user journey completeness.
- **accessibility** — Check WCAG compliance, screen-reader support, color contrast, keyboard navigation, and inclusive language.
- **performance** — Check for latency bottlenecks, memory/CPU waste, N+1 queries, missing caching, and inefficient algorithms.
- **correctness** — Check algorithm soundness, edge cases, concurrency bugs, race conditions, idempotency, and logical consistency.

## Infrastructure
- **security** — Check for authentication flaws, injection risks, secret leakage, XSS/CSRF, privilege escalation, and data exposure.
- **ops** — Check deployability, observability, rollback, config management, env parity, and monitoring.
- **scalability** — Check horizontal scaling readiness, statelessness, bottlenecks, data growth limits, and load distribution.
- **cost** — Check resource efficiency, pricing model fit, waste, and cost-at-scale projections.

## Writing / content
- **clarity** — Check readability, structure, logical flow, jargon, and figure/table quality.
- **accuracy** — Check factual correctness, source reliability, date/version currency, and claim support.
- **tone** — Check voice consistency, audience appropriateness, emotional neutrality, and brand alignment.
- **structure** — Check heading hierarchy, section balance, narrative arc, and information density.
- **accessibility** — Check WCAG compliance, screen-reader support, color contrast, keyboard navigation, and inclusive language.

## Business strategy
- **feasibility** — Check timeline realism, resource availability, dependency risks, and execution path.
- **risk** — Check failure modes, mitigation plans, external dependencies, and contingency coverage.
- **cost** — Check resource efficiency, pricing model fit, waste, and cost-at-scale projections.
- **scalability** — Check horizontal scaling readiness, statelessness, bottlenecks, data growth limits, and load distribution.
- **compliance** — Check regulatory requirements, data residency, audit trails, and policy adherence.

## ML / AI system
- **correctness** — Check algorithm soundness, edge cases, concurrency bugs, race conditions, idempotency, and logical consistency.
- **fairness** — Check bias in data, algorithmic discrimination, representation gaps, and equity impact.
- **performance** — Check for latency bottlenecks, memory/CPU waste, N+1 queries, missing caching, and inefficient algorithms.
- **scalability** — Check horizontal scaling readiness, statelessness, bottlenecks, data growth limits, and load distribution.
- **maintainability** — Check code clarity, testability, coupling, naming, duplication, and future-proofing.

## IMRD research
- **methodology** — Check study design, sampling validity, control groups, instrument choice, and methodological soundness.
- **reproducibility** — Check data/code availability, protocol documentation, environment pinning, and replication feasibility.
- **statistical_rigor** — Check significance tests, power analysis, assumption checks, p-hacking risks, and bias controls.
- **clarity** — Check readability, structure, logical flow, jargon, and figure/table quality.
- **ethics** — Check IRB approval, informed consent, data privacy, conflicts of interest, and harm minimization.
- **novelty** — Check original contribution, gap analysis, citation accuracy, related work coverage, and incremental value.
- **limitations** — Check boundary claims, generalizability, bias acknowledgment, confounding factors, and future work.