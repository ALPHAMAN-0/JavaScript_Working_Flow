# ADR-0005: Use one global namespace and ordered script tags for modules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Every file in `js/` wraps its code in an immediately invoked function. Each one adds its exports to `window.JSDebugger`. `index.html` loads the five scripts in a fixed order, at lines 173 to 177: `js/stack.js`, `js/queue.js`, `js/engine.js`, `js/ui.js`, `js/main.js`. The root [CLAUDE.md](../../CLAUDE.md) says to keep this order. The README asks that the tool runs by opening `index.html` directly, with no server.

## Decision
Each module is a plain script that adds its exports to the shared `window.JSDebugger` object. Scripts are loaded with ordinary `script` tags in a fixed order.

## Alternatives Considered
### Alternative 1: ES modules with import and export
- **Pros**: Explicit dependencies. Load order follows the imports.
- **Cons**: Browsers often block module scripts when a page is opened from a file path, so the tool would need a local server. (inferred: the repository does not discuss this)
- **Why not**: The README says to open `index.html` directly. (inferred for the reason)

### Alternative 2: A bundler that joins the files
- **Pros**: One file, and real module syntax.
- **Cons**: Needs a build step. Conflicts with [ADR-0002](0002-use-vanilla-web-stack.md).
- **Why not**: The repository has no build step. (inferred)

## Consequences
### Positive
- No build or server needed. The files can be read in any editor.
- Each module is a self-contained closure.

### Negative
- Dependencies are implicit. For example, `js/ui.js` reads `StepType` from `window.JSDebugger` and therefore needs `js/engine.js` to load first.
- Reordering the script tags breaks the page without an error message at the top.

### Risks
- A new module that is not in the right place in the script order fails silently. The docs in [05-building-block-view](../architecture/05-building-block-view.md) list the current order.
