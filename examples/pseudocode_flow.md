# Pseudocode Flow

This is intentionally non-deployable pseudocode.

```text
client receives challenge
client derives password material
client creates per-symbol validation units
client derives context-bound shape vectors
client serializes a compact bundle
client sends protected bundle to receiver
receiver validates context binding
receiver checks replay state
receiver verifies each shape vector against expected validation slots
receiver accepts valid traffic or rejects invalid traffic
```

Structural lockdown concept:

```text
if attack risk exceeds threshold:
    enter fail-closed state
    reject external bundles
    expose generic external error
    log internal lockdown reason
```
