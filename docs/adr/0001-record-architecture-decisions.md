# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The repository has no earlier decision record, so the date above is the date this record was written, not the date of a decision.

## Context
The repository has an architecture note in the root [ARCHITECTURE.md](../../ARCHITECTURE.md) and working rules in the root [CLAUDE.md](../../CLAUDE.md). Neither one records why the main choices were made, or which alternatives were rejected. A later change could undo a choice without anyone knowing the reason. The project is small, so the records must be short.

## Decision
We record each significant architecture decision as a short ADR in `docs/adr/`, using the template in [template.md](template.md), and we list every ADR in the [index](README.md).

## Alternatives Considered
### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file to read. It already exists.
- **Cons**: It describes the current state, not the reasons. It has no status or history, so a changed decision is hard to spot.
- **Why not**: The root notes do not hold reasons or rejected options. (inferred)

### Alternative 2: Record decisions as code comments
- **Pros**: Close to the code.
- **Cons**: Comments are scattered across five JavaScript files. A reader cannot see the whole set of decisions in one place.
- **Why not**: The repository has no such comments today. (inferred)

## Consequences
### Positive
- New contributors can see why the stack, the engine design and the script loading work as they do.
- Changes to a decision are visible, because a new ADR supersedes the old one.

### Negative
- Each significant change needs a short extra document.

### Risks
- The records can go stale if contributors skip them. The rules in [docs/README.md](../README.md) ask for an ADR with each new decision.
