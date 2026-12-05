# C4 Level 3: Component, Debugger Scripts

This diagram zooms into the Debugger Scripts container. It shows the four modules in `js/`, the page that calls them, and the calls between them. The Debugger Page is a container, so it is drawn outside the boundary. It is for developers.

```mermaid
flowchart TB
    page["<b>Debugger Page</b><br/>[Container: HTML5 and CSS3]<br/>Holds the panels and the controls"]
    subgraph scriptsBoundary ["Debugger Scripts [Container: vanilla JavaScript]"]
        controller["<b>Controller</b><br/>[Component: JavaScript]<br/>Playback state, buttons, keyboard, speed and examples"]
        engine["<b>Simulation Engine</b><br/>[Component: JavaScript]<br/>Parses the code and builds the ordered step list"]
        renderer["<b>Renderer</b><br/>[Component: JavaScript]<br/>Draws each step in the panels"]
        runtime["<b>Runtime Classes</b><br/>[Component: JavaScript]<br/>Stack and queue classes, defined but not used"]
    end

    page -->|"Sends clicks, key presses and slider changes to<br/>[DOM events]"| controller
    controller -->|"Builds the step list with<br/>[ExecutionEngine.generate]"| engine
    controller -->|"Plays each step through<br/>[processStep]"| renderer
    renderer -->|"Reads the step type names from<br/>[window.JSDebugger]"| engine
    renderer -->|"Updates the panels of<br/>[DOM API]"| page

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class page c4container
    class controller,engine,renderer,runtime c4component
    style scriptsBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

### Components

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Controller | Component | JavaScript, one closure | Holds the state (status, steps, index, timer, speed). Wires the buttons, the slider, the examples and the keyboard | `js/main.js` |
| Simulation Engine | Component | JavaScript, `Parser` and `ExecutionEngine` classes | Parses the code, runs the simulation and returns the step list. Also holds the five examples and the step type names | `js/engine.js` |
| Renderer | Component | JavaScript, one closure | Applies one step to the stack, Web APIs, queues, event loop, log, console, explanation and debug panels | `js/ui.js` |
| Runtime Classes | Component | JavaScript, `CallStack`, `Queue` and `WebAPIs` classes | Stack and queue data structures. No file creates an instance of them | `js/stack.js`, `js/queue.js` |

### Containers

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Debugger Page | Container | HTML5 and CSS3 | Layout, panel ids and script tags | `index.html`, `style.css` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Debugger Page | Controller | Sends clicks, key presses and slider changes | DOM events |
| Controller | Simulation Engine | Builds the step list from the editor text | `ExecutionEngine.generate` (`js/main.js` line 51) |
| Controller | Renderer | Plays each step | `UI.processStep` (`js/main.js` line 65) |
| Renderer | Simulation Engine | Reads the step type names | `window.JSDebugger.StepType` (`js/ui.js` line 10) |
| Renderer | Debugger Page | Updates the panels | DOM API |

No arrow is drawn to Runtime Classes, because no code calls them. The README and `ARCHITECTURE.md` show `js/stack.js` and `js/queue.js` feeding the engine. That is not what the code does. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-07 and R-08.

## Load order

`index.html` loads the scripts in this order: `js/stack.js`, `js/queue.js`, `js/engine.js`, `js/ui.js`, `js/main.js`. The engine must load before the renderer, because the renderer reads `StepType` when it starts. See [ADR-0005](../04-adr/0005-global-namespace-with-ordered-script-tags.md).

**Evidence:** `index.html`, `js/main.js`, `js/engine.js`, `js/ui.js`, `js/stack.js`, `js/queue.js`
