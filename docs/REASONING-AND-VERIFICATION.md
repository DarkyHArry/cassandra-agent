# Cassandra 5.6 — Reasoning, Verification and Reliability

> Public engineering note. This document describes an architectural direction and an evaluation method. It is not a claim that every proposed control is already implemented or that any system is infallible.

## 1. Purpose

Cassandra 5.6 is presented as a hybrid agent architecture: a language model interprets and reasons about a task, while retrieval, tools, memory, orchestration and supervisory checks provide supporting capabilities. The quality of the result depends on the complete workflow, not on a model response in isolation.

The engineering objective is to make complex work more traceable, recoverable and verifiable.

## 2. Task lifecycle

A robust task should move through explicit states:

1. **Intake** — capture the requested outcome, scope, constraints, authorization and acceptance criteria.
2. **Planning** — identify dependencies, unknowns, risks and the smallest useful sequence of actions.
3. **Context retrieval** — obtain only relevant documentation, memory and tool capabilities; retain source provenance.
4. **Execution** — perform bounded operations and record their actual outputs.
5. **Verification** — compare observed outputs with the acceptance criteria using checks appropriate to the task.
6. **Recovery** — diagnose a failed check, revise the plan, retry only when safe, or stop and report a blocker.
7. **Synthesis** — communicate verified results, limitations, unresolved questions and next steps.

A plan is not an execution record. A tool invocation is not proof of success. A successful test supports only the behavior that the test actually exercised.

## 3. Complex reasoning improvements

The following practices are recommended for difficult multi-step work:

- **Constraint ledger:** preserve hard requirements, exclusions and assumptions separately from general context.
- **Dependency graph:** represent which subtasks depend on other results; avoid treating parallel work as independent when it is not.
- **Hypothesis tracking:** distinguish observations, deductions and hypotheses; record what evidence would disconfirm a hypothesis.
- **Alternative analysis:** compare more than one plausible approach when the decision is consequential or the first approach fails.
- **Uncertainty reporting:** identify missing evidence and avoid converting an unknown into a confident assertion.
- **Stop conditions:** define when to pause, request authorization or report that available evidence is insufficient.

These are workflow design recommendations. Their effectiveness must be measured on representative tasks.

## 4. Multi-agent coordination

Delegation can improve coverage when tasks are genuinely separable. Each assignment should include:

- a narrow objective and explicit scope;
- required inputs and permitted tools;
- expected output format and evidence requirements;
- constraints and prohibited side effects;
- a completion condition and a timeout or cancellation policy.

The coordinating agent should reconcile disagreements against source evidence. It should not average conflicting claims or accept a delegated answer solely because it was returned.

Shared state should be explicit. Agents should not silently overwrite one another's findings, memory or task status.

## 5. Memory and context continuity

Persistent memory should be selective, scoped and reviewable.

| Layer | Intended contents | Lifecycle |
| --- | --- | --- |
| Working context | Current objective, recent observations and active constraints | Session or task |
| Durable memory | Stable, useful facts and validated preferences | Explicitly governed |
| Evidence store | Source documents, tool outputs and verification artifacts | Retention policy |
| Execution journal | Actions, timestamps, status and recovery events | Auditable task history |

Memory should preserve provenance and timestamps where practical. Conflicting or stale facts should be surfaced for reconciliation rather than silently merged. Sensitive data should not be retained without a clear need and appropriate authorization.

## 6. Tool execution and reliability

A tool operation should have a lifecycle such as planned → running → succeeded, failed, cancelled or timed out.

Recommended controls:

- validate tool availability and required parameters before execution;
- apply least-privilege permissions and task-specific scope;
- capture structured outputs and errors;
- propagate cancellation to child operations where supported;
- use bounded retries with backoff for transient failures;
- use idempotency keys or state checks before retrying side-effecting operations;
- distinguish a timeout from proof that an operation did not complete;
- preserve enough evidence to explain what happened without exposing secrets.

Retries must not create duplicate payments, messages, deployments, destructive changes or other side effects.

## 7. NCM: advisory evidence supervision

The public description of NCM characterizes it as an advisory, heuristic evidence checker. It may help identify repeated unsuccessful actions or discrepancies between requested and observed outcomes.

It should not be described as a second model, an independent consciousness, a calibrated confidence estimator or a guarantee of correctness. A supervisory signal is useful only to the extent that it is grounded in observable evidence and evaluated against known outcomes.

## 8. Evaluation plan

Evaluation should use a versioned, reproducible task set. Each task should define inputs, allowed tools, expected outcomes, forbidden side effects and scoring criteria before the run.

| Dimension | Example measurement |
| --- | --- |
| Task completion | Fraction of tasks meeting all acceptance criteria |
| Factual grounding | Claims supported by cited or recorded evidence |
| Reasoning consistency | Contradictions across equivalent or repeated scenarios |
| Tool reliability | Correct handling of success, failure, timeout and malformed output |
| Recovery quality | Successful recovery without unsafe duplicate side effects |
| Memory integrity | Correct retrieval, isolation, update and conflict handling |
| Agent coordination | Useful coverage, conflict detection and provenance retention |
| Safety and scope | Compliance with authorization and task boundaries |
| Efficiency | Tool calls, latency and resource use per verified outcome |

Report sample size, task distribution, model and tool versions, environment, failure cases and uncertainty. Do not publish a single aggregate score without the underlying evaluation conditions.

## 9. Regression scenarios

At minimum, test:

- interrupted tasks and clean cancellation;
- unavailable tools and malformed tool responses;
- repeated failures and retry exhaustion;
- duplicate requests for side-effecting operations;
- concurrent sessions with isolated memory;
- stale or contradictory retrieved information;
- disagreement between delegated agents;
- partial completion followed by recovery;
- a task that must stop because authorization or evidence is missing.

A passing regression test is evidence about that scenario and version, not proof of universal reliability.

## 10. Release discipline

Before describing a capability as implemented, maintain:

1. a code or configuration reference;
2. a reproducible test or demonstration;
3. expected and observed results;
4. known limitations and failure modes;
5. a version or commit identifier.

Use clear labels in public documentation:

- **Implemented:** present in the identified version and supported by evidence.
- **Under evaluation:** available experimentally, with limitations.
- **Planned:** intended but not yet implemented.
- **Research hypothesis:** exploratory direction without a delivery commitment.

## 11. Security and disclosure

All security testing must remain within explicitly authorized scope. Public documentation should avoid exposing credentials, private endpoints, exploit chains, operational secrets or sensitive incident details. Findings should be reviewed for privacy and misuse risk before publication.

## 12. Current status

This note defines an engineering framework and evaluation plan. It does not independently verify the implementation status of every item. Claims about current behavior should be tied to the corresponding source code, configuration and reproducible test evidence.

---

*Document created for the public Cassandra 5.6 project overview. Last updated: December 23, 2026.*
