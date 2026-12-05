# Architecture Decision Records

An Architecture Decision Record (ADR) describes one significant decision, the context that led to it, and its consequences. The format follows the Nygard style from [adr.github.io](https://adr.github.io). Use [template.md](template.md) for new records.

Rules:

- File names are `NNNN-kebab-case-title.md`. Numbers only go up.
- An accepted ADR is never rewritten. To change a decision, write a new ADR and mark the old one as superseded.
- ADRs in this folder were reconstructed from the code. Those marked `Backfilled: yes` have no original decision date in the repository.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-use-vanilla-web-stack.md) | Use a vanilla HTML, CSS and JavaScript stack with no build step | accepted | unknown |
| [0003](0003-simulate-engine-from-parsed-source.md) | Simulate the runtime from parsed source instead of running the user code | accepted | unknown |
| [0004](0004-precompute-steps-and-play-back.md) | Precompute all simulation steps and play them back | accepted | unknown |
| [0005](0005-global-namespace-with-ordered-script-tags.md) | Use one global namespace and ordered script tags for modules | accepted | unknown |
