# 4. Solution Strategy

This section explains the main technology and design choices, how each quality goal is met, and which decision record holds each choice.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| No setup for the learner | Vanilla HTML, CSS and browser JavaScript, with no build step and no dependencies | [ADR-0002](../04-adr/0002-use-vanilla-web-stack.md) |
| Show the runtime without running the learner's code | Parse the code with a small parser, then simulate the call stack, Web APIs, queues and event loop | [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) |
| Pause, Step, Resume and speed control | Build the full list of steps first, then play the list back with a timer | [ADR-0004](../04-adr/0004-precompute-steps-and-play-back.md) |
| Code that works when opened from disk | One shared namespace, `window.JSDebugger`, and ordered script tags | [ADR-0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md) |
| Record reasons for decisions | One MADR file per decision in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Quality goal 1: learnability | Each step gets a plain explanation in the explanation panel | [FR-10](../05-rtm/README.md#functional-requirements) |
| Quality goal 2: portability | No server, no network calls, static files | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| Quality goal 3: step control | Run, Pause, Resume, Step, Reset and speed mapping in `js/main.js` | [FR-03](../05-rtm/README.md#functional-requirements) to [FR-06](../05-rtm/README.md#functional-requirements) |
| Quality goal 4: teaching accuracy | Model the usual order: synchronous code, then microtasks, then callbacks | [FR-09](../05-rtm/README.md#functional-requirements), [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md) |

## Structure in one sentence

The engine turns the source text into an ordered list of step objects. The controller in `js/main.js` plays the list back, and the renderer in `js/ui.js` draws each step. The page layout and styles are in `index.html` and `style.css`.

## Quality approach

- Readability over features: short files and no dependencies.
- Teaching accuracy for the supported subset. The simulator does not use timer delays for ordering, so it does not show a shorter timer firing first. See [section 11](11-risks-and-technical-debt.md), R-01.
- Known gaps are listed, not hidden. See [section 10](10-quality-requirements.md).

**Evidence:** `js/main.js`, `js/engine.js`, `js/ui.js`, `index.html`, `style.css`, `docs/04-adr/`
