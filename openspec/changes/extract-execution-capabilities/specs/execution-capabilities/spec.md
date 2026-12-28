## ADDED Requirements

### Requirement: Explicit execution choice

xMuscle SHALL select one requested offline engine and run only the
worker simulation. It SHALL refuse an unknown engine or scenario.

#### Scenario: No implicit fallback

- **WHEN** the requested managed assembly is missing or inconsistent
- **THEN** the command fails before work and never uses the independent path

#### Scenario: Standalone operation

- **WHEN** the independent simulation runs without Foundry or the parent
- **THEN** it produces the same worker result as a completed managed transfer

### Requirement: Managed delivery and evidence

xMuscle SHALL execute at most once per replay and return output only for
a matching accepted result after a fresh delivery.

#### Scenario: Confirmed transfer

- **WHEN** both Foundry readers confirm R12/transfer
- **THEN** one worker simulation runs and the accepted result is returned

#### Scenario: Blocked delivery

- **WHEN** authorization is withdrawn after reservation or capacity is merely reserved
- **THEN** no work runs and no result is returned

### Requirement: Independent retry behavior

The independent provider SHALL model duplicate sends, lost replies,
uncertain acceptance and stale writers without causing duplicate work.

#### Scenario: Recover a lost reply

- **WHEN** the provider confirms acceptance under the original reference
- **THEN** exactly one simulation result is returned without another submission

#### Scenario: Unresolved or rejected attempt

- **WHEN** no authoritative answer is available or a stale generation is fenced
- **THEN** no successful result is exposed and no blind retry occurs
