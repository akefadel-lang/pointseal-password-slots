# Test Summary Lite

## v0.2 generator test

The generator test produced no accepted malicious candidates, but all attempts were rejected at final-verifier level. This meant the inner shape vector validation path was not deeply exercised yet.

## v0.3 failure

v0.3 added several hardening concepts but failed valid control traffic. Valid data was rejected because final verifier derivation mixed static and session-specific context.

This was a useful failure because it led to a cleaner separation:

```text
static verifier != session-bound key schedule
```

## v0.3.1 baseline

A no-lockdown baseline stress test showed:

```text
valid accepted:       1020
unexpected accepted:  0
rejected:             2581
best checked units:   15
result:               PASS
```

Interpretation:

```text
valid data reached the full validation path;
mutated or adversarial data was rejected;
no unexpected acceptance occurred.
```

## Key lesson

A useful security test must show both:

```text
invalid data is rejected
valid data is accepted
```

A system that rejects everything is fail-closed, but not functionally correct.
