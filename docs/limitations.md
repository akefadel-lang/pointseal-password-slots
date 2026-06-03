# Limitations

This project is a research prototype.

It does not claim:

- production readiness
- formal security proof
- constant-time behavior
- side-channel resistance
- PAKE/OPAQUE equivalence
- WebAuthn/passkey replacement
- TLS replacement

## Known risk areas

- Structural lockdown can become denial-of-service if triggered too easily.
- Error surfaces must not reveal too much to attackers.
- Prototype-level key schedules require expert cryptographic review.
- Compact binary parsers need fuzzing and strict bounds checking.
- The model needs independent red-team and appsec review.

## Recommended next work

- Threat model document
- Red-team scope document
- Deep shape vector mutation tests
- Parser fuzzing
- Error-surface review
- DoS analysis for lockdown triggers
- Comparison with established PAKE/OPAQUE models
