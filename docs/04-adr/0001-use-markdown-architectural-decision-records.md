---
status: accepted
date: 2026-09-06
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The repository has a root [ARCHITECTURE.md](../../ARCHITECTURE.md) and a root [CLAUDE.md](../../CLAUDE.md), but they describe the current state, not the reasons or the options that were rejected. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code change, and records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the structure of the code adds a new ADR, and the [ADR index](README.md) lists every record. The repository has no automated check for this. Review is the only check.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short and well known.
* Bad, because it has no standard place for the options and their pros and cons (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code (inferred).

### No written records

* Good, because it needs no extra work.
* Bad, because the reasons for the current design stay unknown (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `ARCHITECTURE.md` and `CLAUDE.md` (first added 2026-09-06, commit `0f8ac40`), `docs/04-adr/README.md`. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
