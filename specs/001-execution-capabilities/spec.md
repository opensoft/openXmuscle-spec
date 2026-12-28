# Feature 001 · Execute a worker simulation

Status: implementation candidate

A developer can test a worker's next decision against either execution
model. The [change](../../openspec/changes/extract-execution-capabilities/proposal.md)
covers offline use only.

- FR-1 accepts an explicit engine and a named synthetic scenario. The
  workload checks the 43 worker vectors or evaluates one strict worker
  request. Invalid input fails without disclosing the payload.
- FR-2 uses the Foundry selected by this assembly. Report reservation,
  delivery and result evidence. A missing mount, reader disagreement or a
  mismatched delivery cannot yield a successful result.
- FR-3 runs independently with one provider reference, observable attempts
  and effects. Reuse the same effect on duplicate submission, reconcile
  lost replies, and withhold uncertain results.
- FR-4 records engine, scenario, status, execution count and optional
  worker result. Output has no role in real admission or domain policy.
