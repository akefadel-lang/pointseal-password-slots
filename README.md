# PointSeal Password Slots

**Context-Bound Authentication Research Prototype**

> Public showcase version. This repository is intentionally limited: it does not contain production secrets, deployment code, or a complete authentication system.

PointSeal Password Slots is a closed-lab research prototype exploring how password-derived validation data can be bound to a specific user, receiver, session, nonce, protocol version, and internal validation structure.

The core idea is simple:

```text
valid-looking data is not enough;
the data must fit the expected context and validation structure.
```

## What this repository demonstrates

This public showcase documents the research concept and testing methodology around:

- per-symbol validation units
- context-bound **shape vectors**
- validation-slot matching
- compact binary bundle design
- HKDF-style key separation
- AEAD/AAD context binding concepts
- replay and receiver-context rejection
- fail-closed structural lockdown behavior
- baseline stress-test interpretation

## Terminology

| Term | Public description |
|---|---|
| Validation unit | One password-symbol-derived unit in the prototype model |
| Shape vector | A deterministic binary descriptor derived from secret and session context |
| Validation slot | The receiver-side expected structure for a shape vector |
| Bundle | A compact binary package containing validation units |
| AAD context | Visible but authenticated context binding, such as user/session/receiver/version |
| Structural lockdown | A fail-closed mode that rejects external bundles after sufficient attack signals |

## What “shape vector” means

In this prototype, a **shape vector** is not a visual object or image. It is a canonical binary descriptor used for validation.

Conceptually:

```text
password symbol
-> validation unit
-> context-bound shape vector
-> receiver-side validation slot
-> accept/reject
```

## Research milestone summary

The prototype evolved through several stages:

```text
v0.2   generator attempts rejected, but only at final-verifier level
v0.3   HKDF/AES-GCM/AAD/compact-binary concepts added, but valid control failed
v0.3.1 static verifier and session keys separated; valid path fixed
```

The v0.3 failure was intentionally documented because it was a useful research finding: fail-closed behavior can be a bug when uncontrolled, but a defensive feature when intentionally designed and recoverable.

## Sanitized v0.3.1 baseline result

A no-lockdown 10-minute baseline stress test produced:

```text
duration:             600 s
attempts:             3601
valid accepted:       1020
unexpected accepted:  0
rejected:             2581
best checked units:   15
result:               PASS
```

Interpretation:

```text
valid control traffic reached the full validation path;
mutated/adversarial traffic was rejected;
no unexpected malicious acceptance occurred.
```

## Important limitations

This is **not** production authentication.

It is not:

- a replacement for TLS
- a replacement for passkeys/WebAuthn
- a formal PAKE/OPAQUE protocol
- a constant-time proof
- a side-channel proof
- a complete cryptographic standard
- a deployment-ready login system

## Intended use of this repository

This public version is meant to show:

- research thinking
- threat-model awareness
- test interpretation
- failure documentation
- layer-by-layer hardening
- responsible security claims

It is **not** intended to provide a directly deployable authentication mechanism.

## Suggested review questions

A reviewer should ask:

- Can a valid-looking bundle be accepted in the wrong context?
- Can old bundles be replayed?
- Can receiver identity be spoofed?
- Can AAD context be modified undetected?
- Can structural lockdown be abused as denial-of-service?
- Are error surfaces too informative?
- Is static verifier derivation separated from session-bound key derivation?

## Repository structure

```text
README.md
SCOPE.md
docs/
  architecture_lite.md
  test_summary_lite.md
  limitations.md
examples/
  pseudocode_flow.md
```

## Responsible framing

A safe description of this project is:

> A research prototype for context-bound password-derived validation bundles using per-symbol shape vectors and fail-closed validation behavior.

Avoid claiming that this is “unbreakable”, “production-ready”, or a replacement for established authentication standards.
