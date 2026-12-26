# LYNX — Project Scope

**Design Architect:** フィギュラス・マキナ (Figulus Makina) / MAKINA  
**Status:** Architecture direction / draft, subject to owner revision.

## 1. Purpose

LYNX is an independent research and design project for **general-purpose hypothesis retention and uncertainty-aware reasoning**.

Its central concern is how a system can retain observations, hypotheses, uncertainty, provenance, applicability scope, alternatives, conflicts, dependencies, and revision history without prematurely converting incomplete information into fixed facts.

The scope is not limited to user-preference personalization. The same principles may be applied to conversation, user context, physical objects, environments, work states, and embodied interaction. The exact application-specific behavior must be specialized for each domain.

The goal is not to infer a user's hidden identity or produce a definitive personality score. Nor is it to decide or execute physical actions by itself. LYNX provides bounded, traceable assessments and hypothesis states to a Host or application-specific system.

## 2. Architecture direction

The current design direction is a **common LYNX Core with independently specialized application tracks**.

| Track | Working role |
|---|---|
| LYNX Core | Shared hypothesis retention, uncertainty, provenance, applicability scope, dependency, alternatives, and revision principles |
| LYNX Chat | Host LLM-led conversational and cognitive support; LYNX provides hypothesis and assessment modules |
| LYNX Physical | Physical-domain specialization for object / environment / state hypotheses and continuous operating-condition candidates |
| Physical execution and safety | Separate low-level control and safety responsibilities; not delegated to LYNX Core or LLM inference |

This is a design direction, not a finalized package layout, API, or runtime topology.

## 3. Initial workstream and research inputs

The initial relocated workstream concerned the Personalization Engine proposal developed during C2E work. It remains a relevant application and research input, but it does not define the entire scope of LYNX.

Current research inputs include:

- an evidence ledger separating observation from interpretation;
- conditional, revisable hypothesis statements;
- source provenance, time, scope, dependency, and correction/deletion propagation;
- a separation between long-term tendency hypotheses and current context;
- optional, distinct evaluation views using Bayesian updating, fuzzy logic, and Dempster–Shafer evidence theory;
- alternative hypotheses and explicit unknown states;
- assessment outputs for a Host, not instructions that override Host judgment.

Second Frame is a potential physical application context. LYNX Physical may provide hypothesis-retention and assessment capabilities useful to it, but Second Frame's body modules, physical models, actuation, real-time control, and independent safety responsibilities are not absorbed into LYNX by default.

## 4. Non-goals and limits

At this stage, LYNX does not claim to be:

- a completed personalization or physical-reasoning runtime;
- a persistent user-profile database or canonical memory owner;
- a psychological, clinical, emotional-state, or identity-detection system;
- a replacement for a Host LLM's semantic interpretation or response generation;
- a physical actuator controller or safety certification mechanism;
- a system in which all three candidate theories must be used;
- a validated improvement over a Host-only or existing physical-control baseline.

## 5. Responsibility boundaries

The following are working boundaries, not a final integration contract.

| Concern | Current working position |
|---|---|
| Natural-language interpretation and high-level intent | Host LLM / application responsibility |
| Hypothesis retention, provenance, uncertainty, scope, and alternatives | Potential LYNX Core responsibility, subject to prototype validation |
| Chat-specific assessment and personalization | LYNX Chat |
| Physical object / environment hypothesis handling | LYNX Physical |
| Technical physical models and sensor calibration | Physical application / domain modules |
| Real-time actuator control and independent safety limits | Separate physical control and safety system |
| Canonical user context, persistence, and memory ownership | Unresolved |
| Persona identity, values, and expression | Not owned by LYNX |
| Consent, authorization, sensitive information, deletion, and access | Must be explicit design constraints; detailed policy remains open |
| Integration with CLAY, C2E, and Second Frame | Not settled; no dependency is established by historical origin alone |

LYNX should provide assessments, references, limitations, and abstention reasons. A Host or application may use, ignore, or request clarification about an assessment. A hypothesis or preference estimate is not an instruction, authorization, or safety decision.

## 6. Theory boundaries

Bayesian updating, fuzzy logic, and Dempster–Shafer evidence theory remain distinct candidates:

- Bayesian methods may update conditional hypotheses from evidence under justified assumptions.
- Fuzzy methods may represent degrees of fit or graded contextual states; they do not automatically constitute physical control commands.
- Dempster–Shafer methods may represent support, ignorance, and conflict over a defined frame; they do not replace physical failure models or safety analysis.

No theory is mandatory by default. A qualitative evidence ledger or abstention may be more appropriate.

## 7. Evidence-first development

Development should begin from concrete failure cases and an appropriate baseline. A simple qualitative ledger should be tested before introducing mathematical machinery. A theory or specialized module should be added only when a specific residual failure justifies it.

Chat and Physical must have separate application-specific validation. Structural correctness in the common Core does not establish conversational value, physical performance, or physical safety.

## 8. Status discipline

Keep these states separate:

1. Concept proposed.
2. Design drafted.
3. Prototype implemented.
4. Structural tests passed.
5. Host or application integration exercised.
6. Behavioral value demonstrated under repeatable conditions.
7. For Physical: physical performance and safety validation completed for a defined scope.
