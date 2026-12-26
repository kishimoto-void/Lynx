# LYNX

**Pronunciation:** Links  
**Project focus:** General-purpose hypothesis retention and uncertainty-aware reasoning research, with Chat and Physical application tracks.

LYNX is an independent research and design project for systems that preserve hypotheses, uncertainty, evidence provenance, applicability scope, alternatives, and revision history rather than prematurely converting incomplete observations into fixed facts.

Its scope is broader than user-preference personalization. The same core principles may apply to conversation, physical objects, environments, work states, and embodied interaction. Application-specific systems must still be specialized for their own inputs, outputs, constraints, and responsibilities.

## Start here

1. [Makina's design philosophy and architecture direction](docs/design/MAKINA_LYNX_DESIGN_PHILOSOPHY_v0.1-draft_2026-12-26.md)
2. [Project scope](docs/PROJECT_SCOPE.md)
3. [Documentation index](docs/README.md)
4. [Personalization Engine design proposal](docs/design/PERSONALIZATION_ENGINE_DESIGN_v0.1-draft.md)
5. [Development roadmap](docs/roadmap/PERSONALIZATION_ENGINE_ROADMAP_v0.1-draft.md)
6. [Open questions](docs/OPEN_QUESTIONS.md)

## Current status

- **Stage:** Concept and architecture research.
- **Architecture direction:** A common LYNX Core with specialized Chat and Physical tracks.
- **LYNX Chat:** Host LLM-led; LYNX provides hypothesis-retention and assessment support.
- **LYNX Physical:** A physically specialized track for uncertainty-aware assessment and continuous operating-condition candidates; physical execution and safety control remain separate responsibilities.
- **Second Frame:** A potential physical application context, not a subsystem absorbed into LYNX by default.
- **Implementation:** No standalone production runtime is claimed.
- **Validation:** Behavioral, physical, and safety validation remain future work.
- **Theory selection:** Bayesian updating, fuzzy logic, and Dempster–Shafer evidence theory are candidates with distinct roles. Their use is conditional, not mandatory in every case.

## Design Architect

**フィギュラス・マキナ (Figulus Makina)**  
Public / everyday name: **MAKINA**

## Working principles

- Preserve hypotheses, uncertainty, applicability scope, provenance, and alternatives.
- Keep observation, interpretation, instruction, authorization, and execution distinct.
- Do not convert one observation into a broader or exclusive preference without evidence.
- Keep Bayesian, fuzzy, and Dempster–Shafer reasoning within distinct boundaries.
- Use continuous ranges and gradual adaptation where the application requires them; do not confuse a fuzzy assessment with a physical control command.
- Keep physical execution and safety control independent from LLM inference and preference estimation.
- Prefer simple qualitative retention before adding mathematical machinery.
- Treat doing nothing, abstaining, or handing control back as valid outcomes.
- Do not claim implementation, runtime behavior, or empirical improvement without corresponding evidence.

## Repository map

~~~text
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
~~~

This repository is intentionally allowed to remain incomplete while the model, responsibilities, and evidence requirements are being examined.
