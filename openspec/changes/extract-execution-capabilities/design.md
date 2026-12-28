## Context

[Feature 050](https://github.com/opensoft/openXfactory/tree/007943cce3ee78a29c6ab28a61caaa3fca00ce2a/scripts/headless_profile)
provides a standalone decision interpreter and a synthetic provider with
deduplication, fences and lost replies. The reference retains ownership.
Use only the public worker table, vectors and offline behavior, recorded by
path and original digest in the code leg. These provisional inputs are
outside contract-v4.9. This work adds no headless profile rules.

## Goals / Non-Goals

Separate what runs from who manages the attempt. Run the same deterministic
simulation on both paths. No enrollment, real credential handling, external
connector, shell payload, service launch or production authority. Decisions
about modeled sends are data and cannot trigger real sends.

## Decisions

Select one engine explicitly. On the managed path validate the recursive
assembly and use its mounted Foundry. Match both readers to packaged
observations. Require an ordered reservation, fresh delivery and matching
result acceptance for one attempt before releasing output. Delivery starts
work once. A replay, reservation alone or an unrelated result cannot do so.
The independent path uses an in-memory provider. Deduplicate retries and
reconcile uncertain delivery by the original reference. Neither path may
fall back to the other.

## Risks / Trade-offs

The model separates synthetic authority from real grants. Reports are local
test evidence. There is no cross-process idempotency guarantee. Verify every
worker vector against the reference before adoption and use no mutable
selectors or second Foundry pin.

## Migration Plan

Verify the independent package, then the recursive assembly, then the
parent integration. Restore each consumer by reverting its complete
selection, synchronizing the submodules and repeating its own checks.
