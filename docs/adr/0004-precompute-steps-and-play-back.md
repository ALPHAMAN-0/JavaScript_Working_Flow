# ADR-0004: Precompute all simulation steps and play them back

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The learner needs Run, Pause, Resume, Step, Reset and a speed control. Step must move one action forward, and Pause must stop in the middle of a run. The steps must also be shown in order, with a highlighted line for each one. The code in `js/main.js` builds the full list with `ExecutionEngine.generate` when the learner presses Run or Step. It keeps an index into that list, `state.currentStep`.

## Decision
`ExecutionEngine.generate` returns the complete ordered array of step objects before any step is shown. `js/main.js` plays the array back: a timer calls `executeNextStep` at the chosen speed, or the learner advances one index with Step.

## Alternatives Considered
### Alternative 1: A generator or callback engine that produces each step on demand
- **Pros**: Lower memory use for long programs. Steps are produced lazily.
- **Cons**: Pause and Step need the engine's internal state kept between calls. Reset must clean up that state.
- **Why not**: The programs in the examples are short, so the memory cost is small. (inferred)

### Alternative 2: Update the UI directly while the engine runs
- **Pros**: Fewer data structures.
- **Cons**: Pause and Step become hard, because the engine would have to stop in the middle of its own run.
- **Why not**: The repository keeps the engine and the UI apart. (inferred)

## Consequences
### Positive
- Pause, Resume, Step and speed changes are simple index operations.
- The steps can be inspected and tested without the UI.

### Negative
- The full run is computed at once, even when the learner only steps through a few actions.
- The engine's output is a flat list, so nested structure (such as a callback inside a timer) is flattened.

### Risks
- A parser bug affects the whole list. The list is recomputed each time Run or Step starts from idle or complete.
