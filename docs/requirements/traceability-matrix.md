# Requirements traceability matrix

## Sources and status legend

**Sources.** The requirements come from the root [README.md](../../README.md) (features, built-in examples and how-to steps). Some were inferred from the code, and the source column says so. No issue tracker or separate requirements document exists in the repository.

**Status legend**
- `Implemented`: the code does what the requirement says (checked by reading the code).
- `Partial`: the code does part of it. The gap is described in the row and in the gaps list.
- `Not implemented`: the requirement is described in the README, but the code does not do it.
- `Unverified`: the code cannot show this by reading alone. It needs a browser test.

**Verification.** The repository has no automated tests. Every row shows `None (no automated test)`.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The code editor shows line numbers, and the Tab key inserts two spaces. | README.md (Code Editor); Inferred from code (Tab key) | [§5](../architecture/05-building-block-view.md) | `index.html`, `js/ui.js`, `js/main.js` | None (no automated test) | Implemented |
| FR-02 | The code editor has syntax highlighting. | README.md | [§5](../architecture/05-building-block-view.md) | None: `index.html` has a hidden `code-highlight` element that no script fills (see `style.css`) | None (no automated test) | Not implemented |
| FR-03 | Run executes the whole program as a timed simulation. | README.md (How to Use, step 3) | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-precompute-steps-and-play-back.md) | `js/main.js`, `js/engine.js` | None (no automated test) | Implemented |
| FR-04 | Step advances the simulation by one action. | README.md (How to Use, step 3) | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-precompute-steps-and-play-back.md) | `js/main.js` | None (no automated test) | Implemented |
| FR-05 | Pause, Resume and Reset control the simulation. | README.md (How to Use, step 4) | [§6](../architecture/06-runtime-view.md) | `js/main.js` | None (no automated test) | Implemented |
| FR-06 | The speed slider (1x to 10x) changes the delay between steps from 2000 ms to 150 ms. | README.md (How to Use, step 5) | [§10](../architecture/10-quality-requirements.md) | `js/main.js`, `index.html` | None (no automated test) | Implemented |
| FR-07 | The call stack panel shows pushes and pops for `main()`, user functions, `console.log`, `setTimeout` and Promise calls. | README.md (Call Stack visualization) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-08 | The Web APIs panel shows pending `setTimeout` timers. | README.md (Web APIs panel) | [§5](../architecture/05-building-block-view.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-09 | The microtask queue holds Promise `then` callbacks, the callback queue holds `setTimeout` callbacks, and microtasks run first. The event loop panel shows the check cycle. | README.md (Microtask Queue, Callback Queue, Event Loop animation) | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Implemented |
| FR-10 | The execution log, the debug information panel and the educational explanation panel show each step. | README.md (Execution Log, Debug Information) | [§8](../architecture/08-crosscutting-concepts.md) | `js/ui.js`, `index.html` | None (no automated test) | Implemented |
| FR-11 | The console output panel shows the values that the program logs. | README.md (Console Output) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Partial |
| FR-12 | The async/await flow is shown, including the continuation after `await`. | README.md (Built-in Examples: async/await) | [§6](../architecture/06-runtime-view.md) | `js/engine.js` | None (no automated test) | Partial |
| FR-13 | Other Web APIs, such as `fetch`, are shown in the Web APIs panel. | README.md (Web APIs panel: "setTimeout, fetch, etc.") | [§5](../architecture/05-building-block-view.md) | None: `js/engine.js` handles `setTimeout` only | None (no automated test) | Not implemented |
| FR-14 | Five built-in examples load into the editor from buttons. | README.md (Built-in Examples) | [§4](../architecture/04-solution-strategy.md) | `index.html`, `js/engine.js`, `js/main.js` | None (no automated test) | Implemented |
| FR-15 | Keyboard shortcuts: Ctrl or Cmd with Enter runs, Space steps when the editor is not focused, and Escape resets. | Inferred from code (not in README) | [§8](../architecture/08-crosscutting-concepts.md) | `js/main.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The app runs by opening `index.html` in a browser, with no build step and no dependencies. | README.md (How to Use, Technologies) | [§7](../architecture/07-deployment-view.md), [ADR-0002](../adr/0002-use-vanilla-web-stack.md) | `index.html`, `js/main.js` | None (no automated test) | Implemented |
| NFR-02 | Scripts load as plain global scripts in a fixed order. | Inferred from code; also root `CLAUDE.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0005](../adr/0005-global-namespace-with-ordered-script-tags.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | The app makes no network requests and loads no external resources. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html`, `style.css`, `js/main.js` | None (no automated test) | Implemented |
| NFR-04 | The layout adapts to screens under 1200 px and under 768 px. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `style.css` | None (no automated test) | Unverified |
| NFR-05 | The app runs in a modern browser, because it uses optional chaining and nullish coalescing. | Inferred from code | [§7](../architecture/07-deployment-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `js/engine.js`, `js/ui.js` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 15 |
| Non-functional requirements (NFR) | 5 |
| Requirements with an automated test | 0 |
| Implemented | 14 |
| Partial | 2 (FR-11, FR-12) |
| Not implemented | 2 (FR-02, FR-13) |
| Unverified | 2 (NFR-04, NFR-05) |

Counts of Implemented include both FR and NFR rows: 11 FR and 3 NFR.

## Gaps

**Requirements without automated tests.** All 20 requirements. The repository has no test suite (see [R-10 in §11](../architecture/11-risks-and-technical-debt.md)).

**Documented features missing from the code.**
- FR-02: syntax highlighting, listed in the README.
- FR-13: `fetch` and other Web APIs beyond `setTimeout`, mentioned in the README.

**Partial features.**
- FR-11: console output shows argument text, not values.
- FR-12: the continuation after `await` is not simulated.

**Behaviour that conflicts with the teaching goal (not a requirement row).** Timers fire in registration order, and their delays do not affect the order. See [R-01 in §11](../architecture/11-risks-and-technical-debt.md).
