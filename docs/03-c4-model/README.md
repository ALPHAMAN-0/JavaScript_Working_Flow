# C4 Model

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole system down to the code. These pages are the only place where the diagrams are drawn. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its user and the platform it runs on | Everyone |
| 2 | [02-container.md](02-container.md) | The two parts that run in the browser, and how they talk | Technical people |
| 3 | [03-component.md](03-component.md) | The main modules inside the scripts container | Developers |
| 4 | [04-code.md](04-code.md) | The engine's step objects and parser, only where it helps | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the files are served and run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Names used on every page

The same names are used in every C4 level, in [arc42](../02-arc42/README.md), in the [ADRs](../04-adr/README.md) and in the [RTM](../05-rtm/README.md).

| Name | Type | Where it lives |
|------|------|----------------|
| Learner | Person | Writes JavaScript and steps through it |
| JavaScript Engine Debugger Visualizer | Software system | The whole repository |
| Web Browser | External system | Runs the page and provides the DOM and timers |
| Debugger Page | Container | `index.html` and `style.css` |
| Debugger Scripts | Container | The files in `js/` |
| Controller | Component | `js/main.js` |
| Simulation Engine | Component | `js/engine.js` |
| Renderer | Component | `js/ui.js` |
| Runtime Classes | Component | `js/stack.js` and `js/queue.js`, defined but not used |
| GitHub Pages | External system | Serves the repository files (inferred, see level 5) |

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements.
5. The names in the table above are used everywhere.
6. Only what exists is drawn. Every element and arrow is backed by code or by a file in the repository. Platform behaviour that the code calls directly is allowed, and its label is marked `(inferred)` when the repository does not show it.
