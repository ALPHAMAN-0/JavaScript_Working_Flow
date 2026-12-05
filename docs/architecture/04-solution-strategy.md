# 4. Solution strategy

The main choices are below. Each one links to its ADR.

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Technology | Vanilla HTML, CSS and JavaScript, no build step | Opens with no setup, no dependencies | [ADR-0002](../adr/0002-use-vanilla-web-stack.md) |
| Core approach | Parse the learner's code and simulate the runtime | Step control and a visible model of the queues | [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md) |
| Playback | Build the full list of steps, then play it back | Pause, Step and speed are simple index operations | [ADR-0004](../adr/0004-precompute-steps-and-play-back.md) |
| Code structure | One global namespace and ordered script tags | Works when the file is opened directly | [ADR-0005](../adr/0005-global-namespace-with-ordered-script-tags.md) |
| Decisions | Record each one as an ADR | Keeps reasons visible | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Structure in one sentence
The engine turns source text into a list of step objects. The controller in `js/main.js` plays the list back. The rendering code in `js/ui.js` draws each step. The page layout and styles are in `index.html` and `style.css`.

## Quality approach
- Readability over features: short files, no dependencies.
- Teaching accuracy for the supported subset: the simulator models the usual order (synchronous code, then microtasks, then callbacks). It does not use timer delays for ordering, and other gaps exist. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).
