# Requirements Traceability Matrix

The requirements below come from the root [README.md](../../README.md) (features, built-in examples and how-to steps), from the code itself (behaviour the code clearly implements, marked `Inferred from code`), and from the non-functional rules visible in the code and the root notes. No issue tracker or separate requirements document exists in the repository. The matrix was traced on 2026-12-06 against commit `ee1aaff`. The code in `js/`, `index.html` and `style.css` last changed in commit `2d808c7` (2026-11-01).

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

**Verification.** The repository has no automated tests, so every row shows `None (no automated test)`. Status describes the code only, as read on 2026-12-06. The tests were not run.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The code editor shows line numbers, and the Tab key inserts two spaces. | `README.md` (Code Editor); Inferred from code (Tab key) | [§5](../02-arc42/05-building-block-view.md) | `index.html`, `js/ui.js`, `js/main.js` | None (no automated test) | Implemented |
| FR-02 | The code editor has syntax highlighting. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | None: `index.html` has a `code-highlight` element that `style.css` hides and no script fills | None (no automated test) | Not implemented |
| FR-03 | Run executes the whole program as a timed simulation. | `README.md` (How to Use, step 3) | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-precompute-steps-and-play-back.md) | `js/main.js`, `js/engine.js` | None (no automated test) | Implemented |
| FR-04 | Step advances the simulation by one action. | `README.md` (How to Use, step 3) | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-precompute-steps-and-play-back.md) | `js/main.js` | None (no automated test) | Implemented |
| FR-05 | Pause, Resume and Reset control the simulation. | `README.md` (How to Use, step 4) | [§6](../02-arc42/06-runtime-view.md) | `js/main.js` | None (no automated test) | Implemented |
| FR-06 | The speed slider (1x to 10x) changes the delay between steps from 2000 ms to 150 ms. | `README.md` (How to Use, step 5) | [§10](../02-arc42/10-quality-requirements.md) | `js/main.js`, `index.html` | None (no automated test) | Implemented |
| FR-07 | The call stack panel shows pushes and pops for `main()`, user functions, `console.log`, `setTimeout` and Promise calls. | `README.md` (Call Stack visualization) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-08 | The Web APIs panel shows pending `setTimeout` timers. | `README.md` (Web APIs panel) | [§5](../02-arc42/05-building-block-view.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-09 | The microtask queue holds Promise `then` callbacks, the callback queue holds `setTimeout` callbacks, and microtasks run first. The event loop panel shows the check cycle. | `README.md` (Microtask Queue, Callback Queue, Event Loop animation) | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-10 | The execution log, the debug information panel and the educational explanation panel show each step. | `README.md` (Execution Log, Debug Information) | [§8](../02-arc42/08-crosscutting-concepts.md) | `js/ui.js`, `index.html` | None (no automated test) | Implemented |
| FR-11 | The console output panel shows the values that the program logs. | `README.md` (Console Output) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Partial |
| FR-12 | The async/await flow is shown, including the continuation after `await`. | `README.md` (Built-in Examples: async/await) | [§6](../02-arc42/06-runtime-view.md) | `js/engine.js` | None (no automated test) | Partial |
| FR-13 | Other Web APIs, such as `fetch`, are shown in the Web APIs panel. | `README.md` (Web APIs panel: "setTimeout, fetch, etc.") | [§5](../02-arc42/05-building-block-view.md) | None: `js/engine.js` handles `setTimeout` only | None (no automated test) | Not implemented |
| FR-14 | Five built-in examples load into the editor from buttons. | `README.md` (Built-in Examples) | [§4](../02-arc42/04-solution-strategy.md) | `index.html`, `js/engine.js`, `js/main.js` | None (no automated test) | Implemented |
| FR-15 | Keyboard shortcuts: Ctrl or Cmd with Enter runs, Space steps when the editor is not focused, and Escape resets. | Inferred from code (not in README) | [§3](../02-arc42/03-context-and-scope.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `js/main.js` | None (no automated test) | Implemented |
| FR-16 | The educational explanation panel keeps the last five step explanations. | Inferred from code (not in README) | [§8](../02-arc42/08-crosscutting-concepts.md) | `js/ui.js` (`updateEducation`), `index.html` | None (no automated test) | Implemented |
| FR-17 | The Clear button empties the execution log and the console output. | Inferred from code (not in README) | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html`, `js/main.js`, `js/ui.js` (`clearLogs`) | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The app runs by opening `index.html` in a browser, with no build step and no dependencies. | `README.md` (How to Use, Technologies) | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-use-vanilla-web-stack.md) | `index.html`, `js/main.js` | None (no automated test) | Implemented |
| NFR-02 | Scripts load as plain global scripts in a fixed order. | Inferred from code; also root `CLAUDE.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | The app makes no network requests and loads no external resources. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html`, `style.css`, `js/main.js` | None (no automated test) | Implemented |
| NFR-04 | The layout adapts to screens under 1200 px and under 768 px. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `style.css` | None (no automated test) | Unverified |
| NFR-05 | The app runs in a modern browser, because it uses optional chaining and nullish coalescing. | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Unverified |
| NFR-06 | The learner's code is never executed. The engine parses the text and does not call `eval` or `new Function`. | Inferred from code; also [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 23 (17 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 17 / 2 / 2 / 2 / 0 |

Of the 17 Implemented rows, 13 are FR and 4 are NFR.

## Gaps

**Requirements without automated tests.** All 23 requirements. The repository has no test suite (see R-10 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).

**Documented features missing from the code.**
- FR-02: syntax highlighting, listed in the README. The element is hidden by CSS and never filled.
- FR-13: `fetch` and other Web APIs beyond `setTimeout`, mentioned in the README.

**Partial features.**
- FR-11: console output shows argument text, not values (R-06).
- FR-12: the continuation after `await` is not simulated (R-02).

**Unverified.**
- NFR-04 and NFR-05: reading the code cannot show the layout on a phone or the browser versions that work. A browser test is needed.

**Behaviour that conflicts with the teaching goal (not a requirement row).** Timers fire in registration order, and their delays do not affect the order. See R-01 in [section 11](../02-arc42/11-risks-and-technical-debt.md). The possible duplicate steps in a chain of three or more `then` calls are R-03.

**Rows added on 2026-12-06:** FR-16, FR-17 and NFR-06. They were missing from the earlier matrix.
