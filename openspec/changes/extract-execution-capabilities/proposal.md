# Extract offline execution capabilities

## Why

[The component decision](https://github.com/opensoft/openXfactory/pull/1395)
assigns execution engine selection to xMuscle. A consumer currently has
to run the worker decision interpreter in the reference repository. The
Foundry dependency check on its own never runs a worker capability.

## What Changes

- Run the public worker recovery simulation through a managed attempt or
  an independently operated provider simulation.
- Make engine choice explicit and return evidence of attempts, execution
  and the result. Never silently switch to a second engine.
- Preserve the reference interpreters, decision table, conformance corpus,
  policy, contract release and deployment paths in openXfactory.

## Capabilities

### New Capabilities

- `execution-capabilities` covers offline engine selection, worker
  simulation, refusal and result handling.

## Impact

The implementation lives in openXmuscle-code. The assembly selects it
and runs the integration tests against the existing Foundry mount.
Only the xMuscle dependency advances in the reference stack.
