---
status: accepted
date: 2026-03-07
decision-makers: project maintainers
---

# Simulate the Runtime from Parsed Source Instead of Running the Learner's Code

## Context and Problem Statement

The tool must show each step of the call stack, the Web APIs, the microtask queue, the callback queue and the event loop. The browser's own runtime does not expose these steps, and it does not pause between them. The learner's code must also not run as a real program inside the page. How should the tool produce these steps?

## Decision Drivers

* Step control: the learner can pause, step and change speed.
* A visible model of the queues and the event loop.
* Safety: the learner's text is not executed.

## Considered Options

* Run the code with `eval` or `new Function` and record the calls
* Parse the code with a small regular-expression and brace-counting parser, then simulate the runtime
* Use a full JavaScript parser library such as acorn, then simulate the runtime

## Decision Outcome

Chosen option: "Parse the code with a small parser, then simulate the runtime", because it gives step control and a visible model of the queues, and it never runs the learner's code. The parser recognises a limited set of statements: `console.log`, `setTimeout`, `Promise.resolve().then`, `new Promise`, `await`, `return`, `resolve`, `reject` and calls to function declarations. Other statements are shown only as highlighted lines.

### Consequences

* Good, because the simulation is deterministic and can be stepped.
* Good, because the code is small. One file, `js/engine.js`, holds the parser and the simulator.
* Bad, because only a subset of JavaScript is simulated, and unsupported code is not reported to the learner. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-05.
* Bad, because values are not evaluated. The console panel shows the argument text, not the result. See R-06.
* Bad, because timers are ordered by registration, not by their delay. See R-01.

### Confirmation

`js/engine.js` contains no `eval` call and no `new Function`. A search of the tree for those names finds only a helper method called `_evaluateLogArgs`, which does not evaluate code. A review of any change to the parser should check that this stays true.

## Pros and Cons of the Options

### Run the code with eval or new Function

* Good, because the values and the syntax coverage are real.
* Bad, because it runs arbitrary code in the page (inferred).
* Bad, because the browser's own event loop decides the order, so the tool cannot pause on each step (inferred).

### Use a full parser library

* Good, because it gives a correct syntax tree for all of JavaScript.
* Bad, because it adds a dependency, which conflicts with [ADR-0002](0002-use-vanilla-web-stack.md). A syntax tree still needs a simulator (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `js/engine.js` (first added 2026-03-07, commit `7799909`), `js/main.js`, `docs/02-arc42/11-risks-and-technical-debt.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The parser and the simulator in `js/engine.js` are described in [C4 Level 3](../03-c4-model/03-component.md).
