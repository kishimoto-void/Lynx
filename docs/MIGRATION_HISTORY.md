# Migration History

**Migration date:** 2026-12-26  
**Destination:** `kishimoto-void/Lynx`  
**Design Architect:** フィギュラス・マキナ (Figulus Makina) / MAKINA

## 1. Reason for relocation

The Personalization Engine proposal was originally placed under the C2E working tree. The design discussion identified that its mechanism, host policy, user-context ownership, and persona/application integrations should not be assumed to belong to C2E by naming or folder placement alone.

The proposal is therefore maintained in LYNX as an independent research workstream. This relocation does not decide the final responsibility boundary among LYNX, CLAY, C2E, and a Host.

## 2. Transferred source documents

| New LYNX path | Original CLAY path |
|---|---|
| `docs/design/PERSONALIZATION_ENGINE_DESIGN_v0.1-draft.md` | `c2e/docs/C2E_PERSONALIZATION_ENGINE_DESIGN_v0.1-draft.md` |
| `docs/roadmap/PERSONALIZATION_ENGINE_ROADMAP_v0.1-draft.md` | `c2e/C2E_PERSONALIZATION_ENGINE_ROADMAP_v0.1-draft.md` |
| `docs/theory/THREE_THEORY_SKELETON_MUSE_2026-12-25.md` | `c2e/C2E_PERSONALIZATION_ENGINE_THREE_THEORY_SKELETON_MUSE_2026-12-25.md` |
| `docs/theory/THREE_THEORY_SKELETON_v0.2-draft_MUSE_2026-12-26.md` | `c2e/C2E_PERSONALIZATION_ENGINE_THREE_THEORY_SKELETON_v0.2-draft_MUSE_2026-12-26.md` |
| `docs/debates/DEBATE_03_PERSONALIZATION_ENGINE_2026-12-25.md` | `docs/debate_minutes/CLAY_C2E/DEBATE_03_C2E_PERSONALIZATION_ENGINE_2026-12-25.md` |

The source debate is retained as a historical transcript. Its contents are not silently reinterpreted as LYNX decisions.

## 3. Related material not transferred

The following remain in CLAY because they describe broader project responsibilities or existing CLAY-specific systems rather than the initial LYNX workstream:

- CLAY Personalization v0.4.3 package and its runtime/contracts/tests.
- Debate 01 on CLAY/C2E responsibility boundaries.
- Debate 02 on YAE-first C2E reverse design.
- Debate 04 on broader C2E/Muse improvement review.

These may be referenced for context, but their continued existence does not make CLAY or C2E a dependency of LYNX.

## 4. Source preservation

At the time of migration, the original files in CLAY are left unchanged. This preserves existing paths, manifests, historical provenance, and any links or branches that still refer to them.

This is a verified copy/rehoming step, not a destructive deletion from CLAY. Any later removal or cleanup in the source repository requires a separate review of references and an explicit decision.

## 5. Integrity and status

The transferred drafts preserve their authorship labels and proposal status. Some titles and internal path references were updated to reflect LYNX's new home; the debate transcript remains a historical record.

No implementation, test pass, Host behavior, or empirical benefit is claimed by this migration.
