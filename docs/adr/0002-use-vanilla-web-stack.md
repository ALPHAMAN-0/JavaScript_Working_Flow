# ADR-0002: Use a vanilla HTML, CSS and JavaScript stack with no build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The tool is educational. A learner should open it and use it at once, with no install. The root [README.md](../../README.md) says "No build tools or dependencies required". The root [CLAUDE.md](../../CLAUDE.md) asks contributors to keep it vanilla and not to add a bundler or a framework. The repository has no package manifest file, and the files are plain `index.html`, `style.css` and `js/` scripts.

## Decision
We build the tool with plain HTML, CSS and browser JavaScript. We do not use a framework, a bundler or a package manager.

## Alternatives Considered
### Alternative 1: A framework such as React or Vue with a bundler such as Vite
- **Pros**: Component model, tooling, hot reload.
- **Cons**: Needs a build step and a dev server. Adds dependencies that must be kept up to date.
- **Why not**: The README and CLAUDE.md say no build tools and no dependencies. (inferred: the reasons for the rule are not stated)

### Alternative 2: TypeScript compiled to JavaScript
- **Pros**: Type checks for the simulation code.
- **Cons**: Needs a compile step before the page can be opened.
- **Why not**: The page must run by opening `index.html` directly. (inferred)

## Consequences
### Positive
- Opening `index.html` in a browser is the whole setup (see [07-deployment-view](../architecture/07-deployment-view.md)).
- No dependencies to audit or update. Hosting on GitHub Pages needs no build.

### Negative
- No type checks or linting in the repository.
- Shared code relies on global variables. See [ADR-0005](0005-global-namespace-with-ordered-script-tags.md).

### Risks
- Without a build step, syntax errors show up only when a learner opens the page. The repository has no automated checks (see [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md)).
