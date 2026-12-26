# Decision Status

**Last updated:** 2026-12-26  
**Decision authority:** Project owner / Design Architect.

This file records explicit project directions and decisions. A debate agreement, model suggestion, draft, or successful file migration is not by itself an implementation or validation result.

## Current recorded status

| Topic | Current status | Notes |
|---|---|---|
| Independent LYNX repository | Adopted | The project is maintained separately from C2E. |
| Design Architect name | Adopted | フィギュラス・マキナ (Figulus Makina); everyday name MAKINA. |
| General-purpose hypothesis-retention purpose | Owner-directed design philosophy | LYNX is not limited to user-preference personalization. |
| Common LYNX Core | Owner-directed architecture direction | Shared principles for hypothesis retention, uncertainty, provenance, scope, alternatives, and revision. |
| LYNX Chat | Owner-directed architecture direction | Host LLM is the primary conversational and cognitive decision-maker; LYNX Chat is a support module. |
| LYNX Physical | Owner-directed architecture direction | A specialized physical-domain track; distinct from Chat in responsibility and output. |
| Chat / Physical implementation split | Direction established; topology undecided | Separate specialization is intended; repository, package, process, and API boundaries remain open. |
| Second Frame relationship | Potential application context | LYNX Physical may support it; Second Frame's physical modules and control responsibilities are not absorbed by default. |
| Bayesian updating | Candidate | Not adopted as mandatory implementation. |
| Fuzzy logic | Candidate | Not adopted as mandatory implementation; continuous / graded evaluation is a Physical design direction to investigate. |
| Dempster–Shafer theory | Candidate | Not adopted as mandatory implementation. |
| Three-theory integration | Undecided | Distinct roles and resource boundaries; no requirement to use all three together. |
| Instruction vs. evidence separation | Design principle candidate | Meaning should be separated; ownership and persistence policy remain unresolved. |
| Physical execution and safety | Independent responsibility direction | Not delegated to LYNX Core or LLM inference. Detailed contracts remain open. |
| Canonical User Context owner | Undecided | No final cross-project decision. |
| Persistence and deletion policy | Undecided | Requires explicit design and consent boundaries. |
| CLAY / C2E integration | Undecided | No required dependency is established. |
| Runtime implementation | Not started / not evidenced | No production runtime is claimed. |
| Behavioral / physical validation | Not performed | No measured Host benefit, physical performance, or safety result is claimed. |

## Decision record template

For each future decision, record:

- Date:
- Decision owner:
- Question:
- Decision:
- Alternatives considered:
- Evidence / rationale:
- Scope:
- Consequences:
- Related files:
- Status: adopted / provisional / deferred / rejected
