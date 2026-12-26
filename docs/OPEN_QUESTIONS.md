# Open Questions

**Status:** Open. This document is not a decision record.

## Architecture and responsibility

- What is the minimum responsibility that belongs in LYNX rather than in the Host?
- Is LYNX best implemented as a library, service, structured protocol, or a set of optional capabilities?
- What interface should connect LYNX to a Host without making the Host surrender final conversational judgement?
- What is the eventual relationship, if any, to CLAY and C2E?
- Which data remains Host-owned, and which derived evidence can be ephemeral?

## Evidence model

- What is the smallest useful evidence-ledger schema?
- How should observation, Host interpretation, alternative interpretations, provenance, conditions, dependencies, and user correction be represented?
- How should evidence induced by a Host's own suggestions or questions be distinguished from independent user preference?
- How should correction, expiry, withdrawal, and deletion propagate to derived hypotheses and assessments?
- Which consent dimensions must be represented separately: inference, use, persistence, sharing, derivation, and deletion?

## Candidate theories

### Bayesian updating
- Which hypothesis classes have defensible priors and likelihood models?
- How should conditional tendencies and non-exclusive preferences be represented?
- How will evidence dependence and feedback loops be handled?
- When is qualitative updating more honest than a numerical posterior?

### Fuzzy logic
- Which observable contextual states are useful to define?
- Who defines membership functions, and how can arbitrary or stereotyped thresholds be detected?
- How can temporary context fit be kept separate from a durable user preference?
- When should explicit current instructions bypass fuzzy evaluation entirely?

### Dempster–Shafer evidence theory
- How should the frame of discernment be defined for each assessment?
- What evidence-independence and source-reliability assumptions are justified?
- How should conflict, ignorance, and uncommitted mass be explained to the Host?
- Does D-S add practical value over a simpler qualitative ledger?

## Validation

- Which real failure cases should be selected first?
- What is the Host-only baseline?
- Can a qualitative ledger address the selected failures without any theory?
- Does adding one theory at a time improve behavior enough to justify complexity?
- Which negative outcomes must be measured: over-personalization, unnecessary questions, misattributed preferences, update errors, latency, and Host reading burden?
- How should tests distinguish structural correctness from actual Host behavior?

## Adoption

No answer above should be filled in merely to make the design appear complete. Record adopted decisions separately in [Decision Status](DECISION_STATUS.md).
