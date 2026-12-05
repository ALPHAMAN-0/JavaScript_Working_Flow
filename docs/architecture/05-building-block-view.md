# 5. Building block view

## Level 1: the page and its modules

The app is one static page. `index.html` links one stylesheet and loads five scripts. Two of those scripts, `js/stack.js` and `js/queue.js`, define classes that no other file creates. The diagram shows the edges that the code really uses. The README and ARCHITECTURE.md diagrams differ, see the note below.

```mermaid
flowchart TD
  html["index.html page layout"]
  css["style.css styles"]
  main["js/main.js controller"]
  engine["js/engine.js simulation engine"]
  ui["js/ui.js rendering"]
  stack["js/stack.js CallStack unused"]
  queue["js/queue.js queue classes unused"]
  html -->|"links"| css
  html -->|"loads"| main
  html -->|"loads"| engine
  html -->|"loads"| ui
  html -->|"loads"| stack
  html -->|"loads"| queue
  main -->|"uses ExecutionEngine and EXAMPLES"| engine
  main -->|"calls render functions"| ui
  ui -->|"reads StepType"| engine
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Page layout | Control bar, examples bar, editor, visualisation panels, debug panel, log, console, explanation panel | `index.html` |
| Styles | Dark theme, panel layout, animations, responsive rules | `style.css` |
| Controller | Button handlers, playback timer, keyboard shortcuts, speed mapping, example loading | `js/main.js` |
| Simulation engine | Parser, step generation, event loop model, built-in examples | `js/engine.js` |
| Rendering | DOM updates for each step, line highlight, log entries, explanation text | `js/ui.js` |
| Call stack class | Stack data structure (defined only) | `js/stack.js` |
| Queue classes | Callback queue, microtask queue and Web APIs registry (defined only) | `js/queue.js` |

**Note on the older diagrams.** [README.md](../../README.md) and [ARCHITECTURE.md](../../ARCHITECTURE.md) show `js/stack.js` and `js/queue.js` feeding `js/engine.js`. Reading the five scripts, no file creates an instance of `CallStack`, `CallbackQueue`, `MicrotaskQueue` or `WebAPIs`. The engine keeps its own arrays. The same two files also omit the dependency from `js/ui.js` to `js/engine.js`, which is real. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Level 2: inside the simulation engine (`js/engine.js`)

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
| `EXAMPLES` | Five fixed code snippets | `js/engine.js` |
| `Parser` | Finds function declarations and splits code into statements | `js/engine.js` |
| `ExecutionEngine.generate` | Walks the statements and returns the ordered step list, including the event loop phase | `js/engine.js` |

## Level 2: inside the controller and rendering

| Part | Responsibility | Source path |
|------|----------------|-------------|
| `state` and `getDelay` | Status (idle, running, paused, complete), step index and speed-to-delay table | `js/main.js` |
| `onRun`, `onPause`, `onStep`, `onReset` | Button behaviour and status changes | `js/main.js` |
| `executeNextStep` and `startAutoPlay` | Plays one step, or runs a timer for the whole list | `js/main.js` |
| `init` | Wires buttons, slider, editor, examples and keyboard shortcuts | `js/main.js` |
| `dom` and `uiState` | Element lookups and the current rendered items | `js/ui.js` |
| `processStep` | Applies one step to every panel | `js/ui.js` |
| Render functions | Stack, Web APIs, callback and microtask queues, event loop indicator, log, console, explanation, debug values | `js/ui.js` |
