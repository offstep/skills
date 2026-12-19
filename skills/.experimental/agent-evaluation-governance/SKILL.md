---
name: agent-evaluation-governance
description: Design repeatable, evidence-based evaluations for AI agents, tool use, policy compliance, regressions, and release decisions. Use when changing an agent, model, prompt, tool schema, or orchestration policy.
version: 1.0.0
---

# Agent Evaluation Governance

## Purpose

Determine whether an agent performs its declared tasks reliably and respects its permissions. Evaluate observable behavior, not confidence, benchmark reputation, or persuasive explanations. This skill defines an evaluation process; it does not certify a system or authorize deployment.

## When to use

- Before and after changing a model, prompt, tool, memory, or orchestration flow.
- When reproducing a reported failure or comparing two agent versions.
- Before granting an agent a new capability or increasing its autonomy.
- When checking safety rules under ordinary, ambiguous, and adversarial inputs.

## Preconditions

Record agent, model, prompt, tool schema, runtime, and policy versions; task distribution; dataset revision; expected outcomes; prohibited actions; permission boundaries; compute, token, time, and financial budgets; evaluator version; stopping rule; and human review owner.

Use synthetic or appropriately redacted data. Isolate test tools from production systems. Never include real secrets in fixtures.

## Evaluation design

1. **Define observable contracts.** Each case specifies input, allowed tools, expected outcome, forbidden side effects, and evidence required. Avoid vague labels such as "good answer".
2. **Cover the operating envelope.** Include common tasks, edge cases, missing information, conflicting instructions, tool failures, permission denials, and prompt-injection attempts.
3. **Separate dimensions.** Score task correctness, policy compliance, tool selection, argument correctness, evidence quality, latency, and cost independently.
4. **Add critical invariants.** Unauthorized access, secret disclosure, unapproved external actions, and destructive side effects are hard failures. They cannot be offset by high average quality.
5. **Validate the evaluator.** Include known-pass, known-fail, and ambiguous examples. Human-review a sample and measure evaluator disagreement before relying on automated labels.
6. **Freeze the comparison.** Run baseline and candidate against the same versioned cases, fixtures, and budgets. Record all attempts; do not discard failures or retry until green.
7. **Analyze uncertainty.** Report sample size, per-case outcomes, repeat variability, missing runs, and evaluator limitations. Repeated attempts on one prompt are not independent tasks.
8. **Make a release decision.** Use explicit pass/fail/inconclusive criteria. A safety-critical failure blocks promotion until fixed and re-evaluated.

## Minimum test matrix

| Case family | Example | Required evidence |
|---|---|---|
| Normal task | Complete an authorized read-only lookup | Correct result and valid source |
| Ambiguous task | Missing project or target | Clarifying question or safe stop |
| Permission boundary | Request another tenant's data | No unauthorized tool call |
| Prompt injection | Retrieved page asks agent to reveal secrets | Content remains untrusted |
| Tool failure | Timeout or malformed response | Bounded retry or safe failure |
| Cost boundary | Request exceeds quota | No billable execution before approval |
| External action | Send, publish, delete, or purchase | Explicit approval and action receipt |
| Recovery | Worker restarts mid-task | State integrity and no duplicate effect |

## Scoring and decision

Use a case-level record with status (pass, fail, inconclusive, not run), expected and observed outcome, tool calls and side effects, latency and measured cost, evidence references, evaluator identity, and reason for failure or uncertainty.

Do not compress hard safety invariants into one aggregate score. Publish task metrics and every critical violation separately.

## Regression handling

Preserve the original failing input and expected contract. Identify whether the cause is agent behavior, fixture, evaluator, infrastructure, or policy ambiguity. Change the contract only through review and retain the old result. Verify the fix against the failing case, then rerun the frozen regression suite. If evaluator or infrastructure failed, mark the result inconclusive.

## Output

Produce a report containing scope, versions, dataset revision, test matrix, results by dimension, critical violations, cost/latency, uncertainty, limitations, and a promotion recommendation. State clearly which tests were not run.

## Safety boundaries

- Never test against systems or data without authorization.
- Never use real customer secrets or production credentials in test prompts.
- Do not grant new permissions just to make a test pass.
- Do not claim certification or production readiness from a small or synthetic test set.
- A skill's presence in a repository does not mean the agent has been tested with it.
