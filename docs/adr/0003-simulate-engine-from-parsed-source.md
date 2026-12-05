# ADR-0003: Simulate the runtime from parsed source instead of running the user code

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The tool must show each step of the call stack, the Web APIs, the microtask queue and the callback queue. The browser's own runtime does not expose these steps. The user's code must also not be run as a real program inside the page. The parser in `js/engine.js` is a small regular-expression and brace-counting parser. It recognises a limited set of statements: `console.log`, `setTimeout`, `Promise.resolve().then`, `new Promise`, `await`, `return`, `resolve` and `reject`, and calls to function declarations. Other statements are shown only as highlighted lines.

## Decision
We parse the learner's code into a small set of statement objects. A simulator in `ExecutionEngine` turns those objects into a list of steps that model the runtime. The code is never executed with `eval` or `new Function`.

## Alternatives Considered
### Alternative 1: Run the code with eval or new Function and record the calls
- **Pros**: Real values, real syntax coverage, real results in the console output.
- **Cons**: Runs arbitrary code in the page. The browser's real event loop decides the order, so the tool cannot pause on each step.
- **Why not**: The tool needs step control and a visible model of the queues. (inferred)

### Alternative 2: Use a full JavaScript parser library such as acorn
- **Pros**: Correct syntax tree for all of JavaScript.
- **Cons**: Adds a dependency, which conflicts with [ADR-0002](0002-use-vanilla-web-stack.md). A full tree still needs a simulator.
- **Why not**: The repository has no dependencies and no build step. (inferred: the repository does not discuss this option)

## Consequences
### Positive
- The simulation is deterministic and can be stepped.
- The code is easy to read: one file holds the parser and the simulator.

### Negative
- Only a subset of JavaScript is simulated. Unsupported code is not reported to the learner.
- Values are not evaluated. The console panel shows the argument text, not the result.
- Ordering of timers ignores the delay value. See [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md).

### Risks
- Learners may read the simulation as the real behaviour of all JavaScript. The page explains its scope only in the educational panel.
