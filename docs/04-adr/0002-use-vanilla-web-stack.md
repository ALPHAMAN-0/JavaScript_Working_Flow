---
status: accepted
date: 2026-03-07
decision-makers: project maintainers
---

# Use a Vanilla HTML, CSS and JavaScript Stack with No Build Step

## Context and Problem Statement

The tool is educational. A learner should open it and use it at once, with no install and no server. The root [README.md](../../README.md) says "No build tools or dependencies required". The root [CLAUDE.md](../../CLAUDE.md) asks contributors to keep the project vanilla. The repository has no package manifest, and its code is plain `index.html`, `style.css` and `js/` files. Which stack should the page use?

## Decision Drivers

* A learner must be able to open the page with no setup.
* The code must stay readable in any text editor.
* The project must not need dependencies to be kept up to date.

## Considered Options

* Vanilla HTML, CSS and browser JavaScript, with no build step
* A framework such as React or Vue with a bundler such as Vite
* TypeScript compiled to JavaScript

## Decision Outcome

Chosen option: "Vanilla HTML, CSS and browser JavaScript, with no build step", because the page must run when `index.html` is opened directly, and no other option meets that without a build or a server.

### Consequences

* Good, because opening `index.html` in a browser is the whole setup. See [arc42 section 7](../02-arc42/07-deployment-view.md).
* Good, because there are no dependencies to audit or update, and GitHub Pages needs no build (inferred).
* Bad, because there are no type checks or linting in the repository.
* Bad, because shared code relies on global variables. See [ADR-0005](0005-global-namespace-with-ordered-script-tags.md).

### Confirmation

The repository has no package manifest (`package.json`, `go.mod`, `pyproject.toml` or `Cargo.toml`), and `index.html` loads plain scripts from `js/`. A new manifest or build file would show a change of this decision.

## Pros and Cons of the Options

### A framework with a bundler

* Good, because it has a component model and tooling such as hot reload.
* Bad, because it needs a build step and a dev server (inferred).
* Bad, because it adds dependencies that must be kept up to date.

### TypeScript compiled to JavaScript

* Good, because it gives type checks for the simulation code.
* Bad, because it needs a compile step before the page can be opened (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html`, `style.css` and `js/` (first added 2026-03-07, commit `7799909`), `README.md` (first added 2026-03-25, commit `1470fe8`, and it now says "No build tools or dependencies required"), `CLAUDE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
