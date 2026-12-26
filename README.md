# LYNX

**Pronunciation:** Links  
**Project focus:** Hypothesis-driven analytical reasoning and personalization research.

LYNX is an independent research and design space for exploring how a system can handle observations, contextual signals, evidence, uncertainty, and revisable hypotheses without prematurely turning them into fixed user profiles.

The first relocated workstream is the **Personalization Engine** proposal, originally explored inside the C2E design work and now maintained independently.

## Current status

- **Stage:** Concept / design research.
- **Implementation:** No standalone production runtime is claimed.
- **Validation:** The proposed behavior and practical value remain to be tested.
- **Theory selection:** Bayesian updating, fuzzy logic, and Dempster–Shafer evidence theory are candidates with distinct roles. The project does not assume all three must be implemented.
- **Decision status:** Drafts and debate records are research inputs, not automatically adopted specifications.

## Start here

1. [Project scope](docs/PROJECT_SCOPE.md)
2. [Documentation index](docs/README.md)
3. [Personalization Engine design proposal](docs/design/PERSONALIZATION_ENGINE_DESIGN_v0.1-draft.md)
4. [Development roadmap](docs/roadmap/PERSONALIZATION_ENGINE_ROADMAP_v0.1-draft.md)
5. [Debate 03 — Personalization Engine](docs/debates/DEBATE_03_PERSONALIZATION_ENGINE_2026-12-25.md)
6. [Open questions](docs/OPEN_QUESTIONS.md)

## Design Architect

**フィギュラス・マキナ (Figulus Makina)**  
Public / everyday name: **MAKINA**

Japanese name order is used: family name first, given name second.

## Working principles

- Keep observation separate from interpretation.
- Keep hypotheses revisable and preserve counterexamples.
- Do not mistake Bayesian probability, fuzzy membership, and D-S belief/plausibility for interchangeable quantities.
- Preserve uncertainty, conflict, and ignorance instead of forcing a single score.
- Treat current explicit instructions as current instructions, not as probabilistic profile updates.
- Prefer a simple evidence ledger and a Host-only baseline before adding mathematical machinery.
- Add complexity only when a concrete failure case demonstrates a need.
- Do not claim implementation, runtime behavior, or empirical improvement without corresponding evidence.

## Repository map

```text
LYNX/
├── README.md
├── docs/
│   ├── PROJECT_SCOPE.md
│   ├── OPEN_QUESTIONS.md
│   ├── MIGRATION_HISTORY.md
│   ├── CONTEXT_AND_BOUNDARIES.md
│   ├── DECISION_STATUS.md
│   ├── design/
│   ├── roadmap/
│   ├── theory/
│   └── debates/
└── tests/
    ├── README.md
    └── SCENARIO_TEMPLATE.md
```

This repository is intentionally allowed to remain incomplete while the model, responsibilities, and evidence requirements are being examined.
