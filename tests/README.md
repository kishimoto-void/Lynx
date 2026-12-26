# LYNX Test Strategy

Tests should begin with observable failure cases, not with the assumption that a preferred mathematical theory must be implemented.

## Initial comparison sequence

1. Host-only baseline.
2. Host plus a minimal qualitative evidence ledger.
3. Add one candidate theory only if a specific residual failure remains.
4. Compare the added theory against the same case and conditions.
5. Retain it only if the benefit is repeatable and proportionate to added complexity.

## Record for every test

- case identifier and failure being examined;
- exact user input and relevant context (with private data removed);
- Host/model/version and configuration;
- evidence ledger and dependency assumptions;
- engine configuration and theory components actually used;
- raw Host output and structured engine output;
- expected behavior and observed behavior;
- false inference, over-personalization, unnecessary question, or abstention behavior;
- run conditions, evaluator, and limitations.

## Important distinctions

- Structural validator PASS is not evidence of good Host behavior.
- A single successful conversation is not repeatable validation.
- No-op behavior can be a success when personalization adds no value.
- Tests must not infer hidden psychological or clinical states.
- Unexecuted cases remain untested; do not label prepared scenarios as results.
