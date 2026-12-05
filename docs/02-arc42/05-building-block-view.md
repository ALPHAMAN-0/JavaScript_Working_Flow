# 5. Building Block View

This section shows the modules of the system and what each one is responsible for. It has two levels: the whole page, and the inside of the two main modules.

## Level 1: the page and its modules

The app is one static page. `index.html` links one stylesheet and loads five scripts. The diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Debugger Page | Control bar, examples bar, editor, visualisation panels, debug panel, log, console and explanation panel | `index.html` |
| Styles | Dark theme, panel layout, animations and responsive rules | `style.css` |
| Controller | Button handlers, playback timer, keyboard shortcuts, speed mapping and example loading | `js/main.js` |
| Simulation Engine | Parser, step generation, event loop model and the five built-in examples | `js/engine.js` |
| Renderer | DOM updates for each step, line highlight, log entries and explanation text | `js/ui.js` |
| Runtime Classes | Stack and queue data structures. Defined but not used by the page | `js/stack.js`, `js/queue.js` |

**Note on the older diagrams.** [README.md](../../README.md) and [ARCHITECTURE.md](../../ARCHITECTURE.md) show `js/stack.js` and `js/queue.js` feeding `js/engine.js`, and they omit the dependency from `js/ui.js` to `js/engine.js`. That dependency is real. No file creates an instance of `CallStack`, `CallbackQueue`, `MicrotaskQueue` or `WebAPIs`. The engine keeps its own arrays. See [section 11](11-risks-and-technical-debt.md), R-07 and R-08.

## Level 2: inside the Simulation Engine (`js/engine.js`)

The file holds these parts. [C4 Level 3](../03-c4-model/03-component.md) shows the Simulation Engine as one component, and [C4 Level 4](../03-c4-model/04-code.md) shows its classes.

```mermaid
flowchart TD
  examples["EXAMPLES snippets"]
  parser["Parser class"]
  exec["ExecutionEngine class"]
  types["StepType constants"]
  parser -->|"functions and top level statements"| exec
  exec -->|"step type values"| types
  examples -->|"source text used by the controller"| exec
```

| Part | Responsibility | Source path |
|------|----------------|-------------|
| `StepType` | Names of the step kinds, such as `push_stack` and `enqueue_microtask` | `js/engine.js` |
| `EXAMPLES` | Five fixed code snippets, exported for the controller | `js/engine.js` |
| `Parser` | Finds function declarations and splits the code into statements | `js/engine.js` |
| `ExecutionEngine.generate` | Walks the statements and returns the ordered step list, including the event loop phase | `js/engine.js` |

## Level 2: inside the Controller and the Renderer

```mermaid
flowchart LR
  state["state object"]
  onrun["onRun, onPause, onStep, onReset"]
  play["executeNextStep and startAutoPlay"]
  draw["processStep"]
  state --> onrun
  onrun --> play
  play --> draw
```

| Part | Responsibility | Source path |
|------|----------------|-------------|
| `state` and `getDelay` | Status (idle, running, paused, complete), step index and speed-to-delay table | `js/main.js` |
| `onRun`, `onPause`, `onStep`, `onReset` | Button behaviour and status changes | `js/main.js` |
| `executeNextStep` and `startAutoPlay` | Plays one step, or runs a timer for the whole list | `js/main.js` |
| `init` | Wires buttons, slider, editor, examples and keyboard shortcuts | `js/main.js` |
| `dom` and `uiState` | Element lookups and the current rendered items | `js/ui.js` |
| `processStep` | Applies one step to every panel | `js/ui.js` |
| Render functions | Stack, Web APIs, callback and microtask queues, event loop indicator, log, console, explanation and debug values | `js/ui.js` |

## Important interfaces between blocks

- `window.JSDebugger` is the shared namespace. The engine exports `StepType`, `Parser`, `ExecutionEngine` and `EXAMPLES`. The renderer exports `UI`. See [ADR-0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md).
- The controller calls `ExecutionEngine.generate(code)` and receives an array of step objects. See [ADR-0004](../04-adr/0004-precompute-steps-and-play-back.md).
- The controller calls `UI.processStep(step)` once per step.

**Evidence:** `index.html`, `style.css`, `js/main.js`, `js/engine.js`, `js/ui.js`, `js/stack.js`, `js/queue.js`
