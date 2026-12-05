# 12. Glossary

| Term | Meaning in this project |
|------|-------------------------|
| ADR | Architecture Decision Record. A short document that records one decision. See [docs/adr](../adr/README.md). |
| arc42 | A template for architecture documentation in twelve sections. See [arc42.org](https://arc42.org). |
| Async/await | JavaScript syntax for asynchronous code. `await` pauses an async function until a Promise settles. |
| Call stack | The list of function calls that are running now. The top item is the current call. |
| Callback queue | The queue of ready `setTimeout` callbacks. Also called the macrotask queue. |
| Event loop | The loop that moves ready callbacks onto the call stack, after the stack is empty and the microtasks are done. |
| Execution log | The panel that lists each simulated step in order. |
| Explanation panel | The panel that explains the last five steps in plain words. |
| Jekyll | The static site generator that GitHub Pages uses by default. |
| Mermaid | A text syntax for diagrams. GitHub renders Mermaid code blocks. |
| Microtask queue | The queue of Promise `then` callbacks. It is drained before the callback queue. |
| Parser | The part of `js/engine.js` that reads the learner's code and finds statements. |
| Promise | A JavaScript object for a value that arrives later. Its `then` callbacks are queued as microtasks. |
| RTM | Requirements traceability matrix. See [requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| Simulation step | One entry in the ordered list made by `ExecutionEngine.generate`. Each step has a type, a label and usually a line number. |
| Speed | The slider value from 1x to 10x. It sets the delay between steps. |
| Step | The Step button, which advances the simulation by one entry. |
| Web APIs | Browser features that run outside the JavaScript call stack, such as timers. In the simulation, the Web APIs panel lists pending timers. |
