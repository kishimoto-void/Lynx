# LYNX — Project Scope

**Design Architect:** フィギュラス・マキナ (Figulus Makina) / MAKINA  
**Status:** Initial scope definition; draft, subject to owner revision.

## 1. Purpose

LYNX is an independent research and design project for hypothesis-driven analytical reasoning and personalization support.

The initial workstream examines how an engine could assess user-related observations and contextual signals while preserving uncertainty, provenance, dependencies, scope, exceptions, and the ability to revise or withdraw hypotheses.

The goal is not to infer a user's hidden identity or produce a definitive personality score. The goal is to provide a Host with carefully bounded, traceable assessments that may or may not be useful for the current interaction.

## 2. Initial workstream

The initial workstream is the Personalization Engine proposal relocated from the C2E design workspace.

It currently explores:

- an evidence ledger separating observation from Host interpretation;
- conditional, revisable hypothesis statements;
- source provenance, time, scope, dependency, and correction/deletion propagation;
- a separation between long-term tendency hypotheses and the current request;
- optional, distinct evaluation views using Bayesian updating, fuzzy logic, and Dempster–Shafer evidence theory;
- a short assessment packet returned to a Host, not an instruction that overrides Host judgement.

## 3. Non-goals and limits

At this stage, LYNX does not claim to be:

- a completed personalization runtime or production-ready engine;
- a persistent user-profile database or canonical memory owner;
- a psychological, clinical, emotional-state, or identity-detection system;
- a replacement for a Host LLM's semantic interpretation or response generation;
- a required component of CLAY or C2E;
- a system in which all three candidate theories must be used;
- a validated improvement over a Host-only baseline.

## 4. Responsibility boundaries

The following are working boundaries, not a final integration contract:

| Concern | Current working position |
|---|---|
| Natural-language interpretation | Host responsibility; the engine should not pretend raw text has an unambiguous meaning |
| Evidence bookkeeping and explicit calculations | Potential LYNX responsibility, subject to prototype validation |
| Canonical User Context and persistence | Unresolved; the initial proposal keeps it Host-owned |
| Persona identity, values, and expression | Not owned by LYNX |
| Immediate request and final response | Host retains final decision authority |
| Consent, sensitive information, deletion, and access | Must be explicit design constraints; detailed policy remains open |
| Integration with CLAY and C2E | Not settled; neither is a required dependency by virtue of historical origin |

LYNX should return assessments, supporting references, limitations, and abstention reasons. A Host may use, ignore, or request clarification about an assessment.

## 5. Evidence-first development

The project should begin from concrete failure cases and a Host-only baseline. A simple qualitative ledger should be tested before introducing a theory. Bayesian, fuzzy, or D-S machinery should be added individually only when a specific residual failure justifies it.

The combined use of all three theories is not a predetermined destination. Simpler, more interpretable, and empirically adequate designs are preferred.

## 6. Status discipline

Keep these states separate:

1. Concept proposed.
2. Design drafted.
3. Prototype implemented.
4. Structural tests passed.
5. Host integration exercised.
6. Behavioral value demonstrated under repeatable conditions.

Progress in one state does not imply progress in the next.
