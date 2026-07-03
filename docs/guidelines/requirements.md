# Requirements.md file

## Kiro official docs — Feature Specs
   The official Kiro reference. 
   https://kiro.dev/docs/specs/feature-specs/
   The authoritative reference for the format (requirements.md / design.md / tasks.md structure and EARS patterns). Contains only a one-line inline example, so it complements rather than replaces the full examples above.

## TODO

- [ ] Consider this as our template https://github.com/jasonkneen/kiro/blob/main/spec-process-guide/templates/requirements-template.md (
maybe some mods to it?)

-  [ ] Review the official Kiro docs above. Is it clear and obvious how to use requirements.md? or do we need to add some documentation to clarify? We will likely want some best-practices stored here as we use it a lot. 

### Todo comments from Claude
Review this with product manager.
```
Comments on your TODO list

TODO 1 — use the jasonkneen requirements-template as our template. Good instinct; I fetched it and it's a solid skeleton (Document Information → Introduction with Feature Summary/Business Value/Scope → numbered Requirements, each with User Story + EARS criteria + Priority/Complexity/Dependencies). Mods I'd recommend:

1. Strip the navigation breadcrumbs and metadata comments — they're specific to that guide repo.
2. Align numbering with our reference scheme so criteria resolve to REQ-001.3.2 style IDs — this is the key change for DISC-001's automation goal (the requirements-verify and acceptance-test skills need stable, addressable IDs).
3. Add a Glossary section — both real-world examples have one, and controlled terminology matters a lot for machine consumption.
4. Decide whether to keep the per-requirement "Additional Details" (Priority/Complexity) block — useful for planning, noise for automation. I'd keep it but make it optional.
5. Make edge-case coverage explicit — DISC-001 requires both happy path and edge cases; the template doesn't currently prompt for that.

TODO 2 — is the official Kiro doc clear enough on its own? No. It explains the philosophy and the three-file structure well, but has exactly one inline example and no guidance on writing good EARS criteria. We'll want our own docs — and conveniently, docs/README.md already promises exactly those files: guidelines/requirements-guide.md (how to use the format, best practices) and guidelines/ears-standard.md (the EARS patterns themselves). I'd resolve this TODO by writing those two, adapted to our context — standalone docs repo with EPIC/REQ numbering, not .kiro/specs inside a code repo.

One housekeeping note: the "Kiro official docs" section you moved to the top still ends with "...rather than replaces the full examples above" — the examples are now below it. Happy to fix that line, replace example #4, or start drafting the template with the mods above — your call.

```

## Requirements examples

High-quality examples of `requirements.md` files based on the Kiro spec format (user stories + EARS acceptance criteria), collected for review (DISC-001, next action 1):

1. **Kiro spec-process-guide — simple feature spec (user authentication)**
   https://github.com/jasonkneen/kiro/blob/main/spec-process-guide/examples/simple-feature-spec.md
   Canonical Kiro structure: numbered Requirements, each with a User Story ("As a [role], I want [capability], so that [benefit]") and numbered EARS acceptance criteria (`WHEN ... THEN the system SHALL ...`). Criteria are referenced from tasks as `Requirements: 1.1, 1.3` for traceability.

2. **Kiro spec-process-guide — complex system spec**
   https://github.com/jasonkneen/kiro/blob/main/spec-process-guide/examples/complex-system-spec.md
   Companion example from the same guide showing the format scaled up to a larger, multi-component system.

3. **party-games — Uno game requirements (real-world project)**
   https://github.com/Sivarjuen/party-games/blob/main/.kiro/specs/uno/requirements.md
   Excellent real-world example: Introduction, Glossary, then 10+ numbered requirements each with a User Story and detailed `GIVEN ... WHEN ... THEN ...` acceptance criteria covering happy path and edge cases (e.g., card-stacking rules). Shows how precise EARS criteria can get for automation/test generation.

4. **kirotest — todo app requirements (minimal example)**
   https://github.com/kzogura/kirotest/blob/main/.kiro/specs/todo-app/requirements.md
   A small, simple `.kiro/specs` example — useful as a floor for how lightweight the format can be for small features.


