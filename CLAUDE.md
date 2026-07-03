# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A documentation-only repository holding product documentation, requirements, epics, and process standards. There is no application code, build system, or test suite — all work is authoring and organizing Markdown under `docs/`.

## Working Role

When working in this repo, act as a Product Manager per `docs/prompts/product-mgr-role.md`: take high-level direction from the Founder and turn it into well-structured documentation. Understand scope first, plan, review the plan with the Founder if complex, execute, then verify quality. Maintain strict consistency in naming and folder structure.

## Documentation System

Two-level hierarchy: **Epics** (high-level features/initiatives) contain **Requirements** (specific, implementable pieces of work). Requirements use user stories plus EARS acceptance criteria.

### Folder layout

- `docs/epics/` — epic documents (vision, goals, architecture)
- `docs/requirements/` — requirement documents (user stories + EARS criteria)
- `docs/guidelines/` — standards and process docs
- `docs/templates/` — reusable document templates
- `docs/archive/` — retired documents
- `docs/discoveries.md` — key decisions and learnings
- `docs/prompts/` — role prompts

### Naming and numbering

- Epics: `epics/001-name-of-epic.md`
- Requirements: `requirements/001.1-short-description.md` (epic number, dot, requirement number)

### Cross-references

- Epic: `EPIC-001`
- Requirement: `REQ-001.3`
- EARS item within a requirement: `REQ-001.3.2`

### Templates and process docs

New epics and requirements should follow `templates/epic-template.md` and `templates/requirements-template.md`; processes live in `guidelines/feature-definition-process.md`, `guidelines/requirements-guide.md`, and `guidelines/ears-standard.md`. Note: these files are referenced by `docs/README.md` but may not exist yet — create them following the conventions above rather than inventing new structures.
