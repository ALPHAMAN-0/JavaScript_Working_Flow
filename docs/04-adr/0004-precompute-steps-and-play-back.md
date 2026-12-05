---
status: accepted
date: 2026-03-07
decision-makers: project maintainers
---

# Precompute All Simulation Steps and Play Them Back

## Context and Problem Statement

The learner needs Run, Pause, Resume, Step, Reset and a speed control. Step must move exactly one action forward, and Pause must stop in the middle of a run. Each step must be shown in order with its line highlighted. How should the controller get the steps from the engine?

## Decision Drivers

* Pause, Resume, Step and speed changes must be simple.
* Reset must return the page to a clean state.
* The engine and the UI must stay apart.

## Considered Options

* `ExecutionEngine.generate` returns the complete ordered list of steps, and the controller plays it back
* A generator or callback engine that produces each step on demand
* The engine updates the UI directly while it runs

## Decision Outcome

Chosen option: "`ExecutionEngine.generate` returns the complete ordered list, and the controller plays it back", because Pause, Resume, Step and speed changes become index operations on a list. `js/main.js` builds the list when the learner presses Run or Step from idle or complete, keeps an index in `state.currentStep`, and advances it with a timer or with the Step button.

### Consequences

* Good, because Pause, Resume, Step and speed changes are simple index operations.
* Good, because the steps can be inspected and tested without the UI. (inferred: no test exists yet.)
* Bad, because the full run is computed at once, even when the learner only steps through a few actions.
* Bad, because the output is a flat list, so nesting, such as a callback inside a timer, is flattened.
* Bad, because a parser bug affects the whole list. The list is rebuilt each time a run starts from idle or complete.

### Confirmation

`js/main.js` calls `new ExecutionEngine()` and `engine.generate(code)` in `generateSteps`, and `executeNextStep` reads `state.steps[state.currentStep]`. A change to that flow should update this record or supersede it.

## Pros and Cons of the Options

### A generator or callback engine

* Good, because it uses less memory for long programs (inferred).
* Bad, because Pause and Step need the engine's internal state kept between calls, and Reset must clean that state up (inferred).
* Neutral, because the examples are short, so the memory cost is small (inferred).

### The engine updates the UI directly

* Good, because it has fewer data structures (inferred).
* Bad, because Pause and Step become hard, since the engine would have to stop in the middle of its own run (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `js/main.js` and `js/engine.js` (first added 2026-03-07, commit `7799909`). The original reasoning was not recorded; points marked (inferred) are reconstructed. Playback is shown in [arc42 section 6](../02-arc42/06-runtime-view.md).
