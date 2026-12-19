---
name: agent-incident-response
description: Coordinate safe response to AI-agent incidents involving outages, runaway costs, unsafe actions, data exposure, or orchestration failures. Use when agent behavior or infrastructure causes unexpected impact.
version: 1.0.0
---

# Agent Incident Response

## Purpose

Provide a repeatable process to detect, contain, investigate, recover from, and learn from incidents involving AI agents and their tools.

This is an operational runbook template. Severity thresholds and escalation contacts must be configured by the organization; examples here are not universal service-level commitments.

## Incident classes

- **Availability:** model, provider, queue, tool, or orchestration unavailable.
- **Quality:** significant task correctness or tool-success regression.
- **Safety:** policy bypass, unauthorized action, harmful output, or repeated guardrail failure.
- **Data protection:** suspected secret exposure, cross-tenant access, or unintended disclosure.
- **Cost:** unexpected usage, runaway loops, duplicate billable calls, or quota exhaustion.
- **Integrity:** corrupted state, duplicate external side effects, or lost checkpoints.

One incident may belong to several classes. Record confirmed impact separately from suspected impact.

## First response

1. **Open an incident record.** Assign an incident ID, incident lead, time observed, affected system/version, reporter, and evidence links.
2. **Establish scope.** Identify affected agents, tenants, tools, data, environments, time window, and external services. Mark unknowns explicitly.
3. **Preserve evidence.** Retain relevant redacted logs, tool-call IDs, policy decisions, provider receipts, model/prompt versions, and deployment revisions. Restrict access to sensitive evidence.
4. **Assess severity.** Use the organization's approved severity matrix. Escalate immediately when there is credible data exposure, unauthorized financial activity, destructive action, or active compromise.
5. **Contain proportionately.** Pause the affected agent, revoke the specific tool capability, disable a faulty workflow, cap spend, or route to a safe read-only mode. Prefer the smallest containment that stops further harm.
6. **Protect credentials.** If exposure is confirmed or reasonably suspected, use the authorized secrets process to revoke or rotate affected credentials. Never paste secrets into the incident channel.
7. **Communicate facts.** Report what is known, unknown, contained, and still active. Avoid speculative root causes or unverified claims of resolution.

## Containment decision guide

| Signal | Initial safe response |
|---|---|
| Unexpected cost increase | Apply configured spend cap or pause affected paid workflow; reconcile provider usage |
| Unauthorized tool call | Disable that capability for the affected principal and inspect authorization logs |
| Prompt injection attempt without side effect | Preserve evidence and test trust-boundary controls |
| Confirmed data exposure | Restrict access, preserve audit evidence, activate privacy/security escalation |
| Provider outage | Use only a pre-approved fallback; do not silently change data handling or cost policy |
| Duplicate external action | Stop retries, query authoritative receipts, and reconcile before any compensating action |
| Corrupted agent state | Freeze writes, snapshot available state, restore from a verified checkpoint |

Do not delete logs, erase state, rotate unrelated credentials, or execute compensating financial actions without an approved plan.

## Recovery

1. Define recovery conditions with the incident lead and service owner.
2. Verify the underlying cause is contained; a successful retry alone is not proof.
3. Restore from a known-good version or checkpoint and validate data integrity.
4. Re-enable capabilities gradually, starting with read-only or low-risk scope.
5. Monitor task correctness, tool authorization denials, latency, errors, cost, and safety signals.
6. Obtain required human approval before restoring consequential write actions.
7. Close only when impact is reconciled, owners accept residual risk, and monitoring is stable for the configured observation period.

## Post-incident review

Record impact statement and timeline; contributing technical and organizational factors; detection and containment effectiveness; customer, tenant, financial, and data impact including unknowns; what prevented greater impact; corrective actions with owner, priority, and due date; regression tests, alerts, and runbook changes.

Focus on system improvements, not blame. Do not publish private data or secrets in the postmortem.

## Required incident record

~~~yaml
incident_id: unique-id
status: investigating
severity: organization-defined
classes: [availability, quality, safety, data-protection, cost, integrity]
detected_at: timestamp
affected_scope: []
confirmed_impact: []
suspected_impact: []
containment_actions: []
evidence_refs: []
incident_lead: owner-id
next_update_at: timestamp
recovery_criteria: []
unknowns: []
~~~

Values are illustrative. Never invent an incident ID, severity, impact, or completion status.

## Safety boundaries

- Use authorized controls and approved incident channels only.
- Preserve evidence and chain of custody where required.
- Do not perform destructive cleanup during investigation.
- Do not make public notifications or legal conclusions without the designated owner.
- Do not claim containment or recovery until verified with system evidence.
