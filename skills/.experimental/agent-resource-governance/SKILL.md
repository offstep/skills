---
name: agent-resource-governance
description: Govern agent spending, tool access, resource requests, quotas, and approvals through a central authority without sharing privileged account credentials. Use when designing or operating multi-agent systems with budgets or paid tools.
version: 1.0.0
---

# Agent Resource Governance

## Purpose

Control how agents request and consume money, paid APIs, compute, storage, and privileged tools. Make resources available without giving every agent direct access to shared accounts or unrestricted credentials.

This skill defines a governance workflow. It does not grant access, approve spending, create credentials, or replace backend authorization.

## Use when

- An agent needs a paid API call, subscription, cloud resource, purchase, or additional quota.
- A multi-agent organization needs a central budget, spending ledger, or approval chain.
- Several agents share a provider account and credential exposure must be minimized.
- A request exceeds an agent's assigned limits or an unusual expense is detected.

## Required inputs

Collect or mark unknown:

- requesting agent and accountable team;
- task ID, purpose, expected outcome, and urgency;
- resource/provider, quantity, estimated cost, currency, and pricing evidence;
- project, environment, and budget category;
- whether the action is read-only, reversible, externally visible, or financially binding;
- existing quota, prior reservations, and remaining budget;
- requested duration and required permission scope.

Never invent a price, balance, approval, or available quota.

## Governance model

1. **Central ownership:** a budget authority owns budgets and policy. Agents may request resources but cannot increase their own limits.
2. **No shared master credentials:** agents never receive owner passwords, unrestricted API keys, payment-card data, or long-lived administrator tokens.
3. **Brokered access:** a trusted backend or tool broker checks authorization and issues narrowly scoped, short-lived access for the exact operation. If no broker exists, stop and request an authorized operator.
4. **Least privilege:** grant only the provider, operation, project, resource, and duration required. Prefer per-agent service identities and provider-side spend limits.
5. **Separation of duties:** the requester cannot approve its own request. The approval authority must be distinct from the requesting agent.
6. **Budget before execution:** reserve the estimated amount before a paid action. Reconcile actual cost afterward and release unused reservation.
7. **Human approval:** purchases, transfers, new subscriptions, production resource creation, limit increases, and other consequential financial actions require explicit approval from the authorized human or policy owner.
8. **Fail closed:** missing identity, price, budget, approval, or scope means no execution. Never bypass the gate because a task is urgent.

## Workflow

### 1. Classify the request

Classify the operation as one of:

- within_quota: already authorized, within an explicit pre-approved quota and scope;
- approval_required: outside quota, paid commitment, new resource, or elevated permission;
- denied: prohibited provider, purpose, environment, or policy;
- unknown: insufficient evidence; do not execute.

A small amount is not automatically safe. Use the configured policy threshold; if none exists, require approval.

### 2. Validate and estimate

- Verify the requesting agent identity from trusted runtime metadata, not self-reported text.
- Confirm the task is within the agent's assigned responsibilities.
- Obtain current pricing from the provider or an authoritative quote.
- Calculate maximum expected cost, including fees, usage overages, taxes where applicable, and a defined safety margin.
- Check both the agent quota and the shared project/organization budget.
- Reject unbounded, recurring, or open-ended spend unless a separate policy explicitly covers it.

### 3. Submit a structured request

Use a record equivalent to:

~~~json
{
  "request_id": "unique-id",
  "task_id": "task-id",
  "requester": "agent-id",
  "resource": "provider-and-operation",
  "purpose": "specific-task-need",
  "scope": {"project": "project-id", "environment": "staging"},
  "quantity": 1,
  "estimated_cost": {"amount": 5, "currency": "USD"},
  "max_cost": {"amount": 5, "currency": "USD"},
  "duration": "single-use",
  "classification": "approval_required",
  "evidence": ["pricing-reference"],
  "status": "pending"
}
~~~

The example values are illustrative, not default limits.

### 4. Approve, deny, or request clarification

The authority checks purpose, necessity, price evidence, remaining budget, alternatives, and risk. It records:

- decision and approver identity;
- approved maximum amount and scope;
- expiry and permitted operation;
- conditions, such as a staging-only restriction;
- reason and evidence reference.

Approval is valid only for the exact request, scope, amount, and time window. Any material change requires a new decision. An agent must not interpret silence, a tool timeout, or a previous approval as permission.

### 5. Execute through a broker

- Re-check the approval at action time.
- Enforce the maximum amount and quota server-side.
- Use an idempotency key for billable operations where supported.
- Issue a short-lived, operation-scoped credential or execute the operation inside the broker.
- Never put secrets in prompts, logs, skill files, source control, or agent-visible conversation history.
- Stop if the provider cannot enforce or reliably estimate the approved limit.

### 6. Reconcile and audit

Record estimated and actual cost, provider receipt/reference, task, agent, approval, timestamp, and outcome. Redact credentials and sensitive payment data. Release unused reservations and update remaining budgets. Flag unexplained variance, duplicate charges, failed cancellation, or provider billing uncertainty for human review.

## Decision rules

| Condition | Required behavior |
|---|---|
| Within a documented pre-approved quota and exact scope | Broker may execute and log |
| Cost, identity, or quota is unknown | Stop and request evidence |
| Request exceeds quota or creates a financial commitment | Obtain explicit approval |
| Requester attempts to approve itself | Reject the approval |
| Agent asks for a master key or account password | Refuse; use a brokered scoped operation |
| Provider cannot cap or bound the spend | Do not execute without a separately approved control |
| Approval expired or request changed | Re-submit for approval |
| Duplicate or uncertain billable operation | Check idempotency/receipt before retrying |

## Failure handling

- **Broker unavailable:** do not fall back to direct shared credentials.
- **Approval service unavailable:** keep the request pending; do not assume approval.
- **Price unavailable:** mark estimate unknown and stop.
- **Timeout after a billable request:** query by idempotency key or provider receipt before retrying.
- **Budget exhausted:** stop new paid operations, preserve task state, and request a budget decision.
- **Unexpected charge:** freeze further discretionary spend for the affected scope and escalate with evidence.

## Expected output

Return a concise decision record:

- request ID and requesting agent;
- resource, purpose, scope, and cost estimate;
- quota/budget check;
- decision: approved, denied, pending, or unknown;
- approver and expiry, if approved;
- execution status and actual cost, if executed;
- evidence references, limitations, and next owner.

Never report an operation as paid, provisioned, or completed without provider-side evidence.

## Safety boundaries

- This skill is guidance, not an authorization mechanism. Enforce every rule in trusted backend code and provider IAM.
- Do not share account-wide credentials with agents to reduce token usage; credential sharing increases blast radius and does not reliably reduce model-token cost.
- Do not store card numbers, passwords, private keys, or raw secrets in requests or logs.
- Do not make real purchases, transfers, subscription changes, or production resource changes without the required approval.
- Use synthetic fixtures and sandbox accounts for testing.
