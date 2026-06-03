# Architecture Lite

PointSeal Password Slots explores a context-bound validation model.

High-level flow:

```text
password-derived material
-> per-symbol validation units
-> context-bound shape vectors
-> compact bundle
-> authenticated context binding
-> receiver-side validation slots
-> accept / reject / fail-closed
```

## Shape vectors

A shape vector is a deterministic binary descriptor. It is not a visual shape. It is derived from secret and contextual inputs and is expected to match a receiver-side validation slot.

## Context binding

The bundle is bound to context such as:

```text
user identity
receiver identity
session id
challenge nonce
protocol version
bundle size / unit count
```

## Static vs session-bound separation

The project learned that static verifier material and session-bound key material must be separated.

Static verifier material should not depend on session nonce or session id.

Session-bound keys may depend on nonce and session id.

## Structural lockdown

Structural lockdown is a fail-closed mode. It is intended to make the system reject external bundles after sufficient attack signals.

A real implementation would need careful controls to avoid denial-of-service risk.
