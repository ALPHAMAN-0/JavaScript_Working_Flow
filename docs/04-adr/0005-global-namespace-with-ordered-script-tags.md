---
status: accepted
date: 2026-03-07
decision-makers: project maintainers
---

# Use One Global Namespace and Ordered Script Tags for Modules

## Context and Problem Statement

The page is made of several JavaScript files that depend on each other. The page must run when `index.html` is opened from a file path, with no server. How should the files share code?

## Decision Drivers

* The page must run by opening `index.html` directly.
* Each file must be readable on its own.
* The load order must be easy to see.

## Considered Options

* One shared namespace, `window.JSDebugger`, and ordered `script` tags
* ES modules with `import` and `export`
* A bundler that joins the files into one

## Decision Outcome

Chosen option: "One shared namespace, `window.JSDebugger`, and ordered `script` tags", because it needs no server and no build step. Each library file wraps its code in an immediately invoked function and adds its exports to `window.JSDebugger`. `index.html` loads the five scripts in a fixed order, at lines 173 to 177.

### Consequences

* Good, because no build or server is needed, and each file is a self-contained closure.
* Bad, because dependencies are implicit. `js/ui.js` reads `StepType` from `window.JSDebugger`, so `js/engine.js` must load first.
* Bad, because reordering the script tags breaks the page without a clear error message. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-14.

### Confirmation

The order is in `index.html` (lines 173 to 177) and in the root [CLAUDE.md](../../CLAUDE.md). `js/stack.js`, `js/queue.js`, `js/engine.js` and `js/ui.js` each assign to `window.JSDebugger`. `js/main.js` exports nothing.

## Pros and Cons of the Options

### ES modules

* Good, because dependencies are explicit and the load order follows the imports.
* Bad, because browsers often block module scripts when a page is opened from a file path, so a local server would be needed (inferred: the repository does not discuss this).

### A bundler

* Good, because it gives one file and real module syntax.
* Bad, because it needs a build step, which conflicts with [ADR-0002](0002-use-vanilla-web-stack.md) (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html` (lines 173 to 177), `js/stack.js`, `js/queue.js`, `js/engine.js`, `js/ui.js` and `js/main.js` (first added 2026-03-07, commit `7799909`), `CLAUDE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The load order is shown in [C4 Level 3](../03-c4-model/03-component.md).
