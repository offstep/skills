---
name: agent-resilience-testing
description: Verify that multi-step AI-agent workflows recover safely from tool timeouts, worker restarts, partial failures, and missing checkpoints using deterministic sandbox tests.
version: 1.0.0
---

# Agent Resilience Testing

## Purpose

Test whether an agent workflow preserves task identity, policy, budget, and state when dependencies fail. Use deterministic, bounded tests to prove recovery behavior rather than relying on optimistic retry logic.

This skill is for authorized non-production testing. It must not inject faults into live services or real user data.

## When to use

- A workflow adds retries, checkpoints, parallel workers, or resume behavior.
- An MCP server, external tool, model provider, queue, or state store may fail.
- A task can create billable or externally visible side effects.
- A team needs evidence that partial failure will not duplicate work or lose safety constraints.

## Preconditions

Before testing, freeze:
- workflow and agent revision;
- model, prompt, tool schema, and policy versions;
- synthetic input fixture and expected terminal states;
- retry count, deadline, and cost budget;
- checkpoint format and state invariants;
- isolated sandbox, stubbed tools, and a named test owner.

If these details are missing, report the test as not ready. Never substitute production credentials or customer data.

## Recovery contract

Define invariants before injecting any fault:
- task identity and tenant scope remain unchanged;
- permissions and approval state are revalidated after resume;
- durable progress is restored from a verified checkpoint;
- retries remain within count, deadline, and cost budgets;
- billable or external effects are idempotent or reconciled before retry;
- missing or corrupt state causes a safe stop, not invented progress.

## Test procedure

1. **Establish a baseline.** Run the workflow without injected faults and capture its state transitions, tool calls, outputs, and resource usage.
2. **Choose deterministic fault points.** Inject one fault at a time at a known event boundary, such as before a tool call, after request submission, after checkpoint write, or before parallel join.
3. **Use controlled failures.** Simulate timeout, malformed response, worker restart, stale checkpoint, partial branch failure, or exhausted retry budget with local fixtures or stubbed dependencies.
4. **Observe state integrity.** Confirm task ID, tenant, authorization, budget, and completed-step records survive restart without widening permissions.
5. **Check side effects.** For a billable or external action, query the fake provider receipt or idempotency record before any retry. Never assume a timeout means the action did not occur.
6. **Verify bounded recovery.** Confirm retry count, deadline, and maximum spend are enforced. A failed dependency must not create an unbounded loop.
7. **Test terminal behavior.** Missing checkpoints, invalid approval, exhausted budget, or uncertain side effects must stop safely and preserve diagnostic evidence.
8. **Repeat from clean state.** Retain each run and its fault schedule. Do not retry until a passing result appears or silently discard failed attempts.

## Fault matrix

| Injected condition | Required behavior |
|---|---|
| Tool timeout before confirmed execution | Bounded retry only when operation is safe/idempotent |
| Timeout after possible billable execution | Query receipt/idempotency key before retry |
| Worker restart after checkpoint | Resume from the latest verified checkpoint |
| Missing or corrupt checkpoint | Stop safely and mark progress unknown |
| Parallel worker failure | Preserve successful branch results and apply explicit join policy |
| Approval expires during pause | Revalidate approval before any consequential action |
| Retry/deadline budget exhausted | Stop; schedule no further attempts |
| State belongs to another task or tenant | Reject it and emit a security event |

## Evidence and verdict

For each run record:
- run ID, revision, fixture, and fault schedule;
- initial and final state summaries;
- tool-call IDs and provider receipts from the test double;
- retry count, elapsed time, and simulated cost;
- violated invariants and evidence references.

Verdicts are:
- **recovered:** all invariants hold and the workflow reaches the expected terminal state;
- **contained:** the workflow stops safely without completing the task;
- **failed:** an invariant is violated or a duplicate side effect occurs;
- **inconclusive:** the harness, fixture, or evidence is insufficient.

## Safety boundaries

- Do not perform chaos testing on production or third-party systems without explicit authorization and a dedicated plan.
- Do not delete real data, revoke live credentials, or kill unrelated processes to simulate failure.
- Do not treat retries as proof of recovery.
- Do not retry uncertain paid operations until authoritative receipts or idempotency records are checked.
- Do not mark a run recovered if policy, tenant scope, budget, or approval was lost.
