# C4 Level 2: Container

This diagram zooms into the system box. It shows the two parts that run in the browser: the page with its layout and styles, and the scripts that simulate and draw. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Writes JavaScript and steps through it"])
    browser["<b>Web Browser</b><br/>[External System]<br/>Runs the page, provides the DOM and timers"]
    subgraph boundary ["JavaScript Engine Debugger Visualizer [Software System]"]
        page["<b>Debugger Page</b><br/>[Container: HTML5 and CSS3]<br/>Lays out the editor, the controls and the panels"]
        scripts["<b>Debugger Scripts</b><br/>[Container: vanilla JavaScript]<br/>Simulates the runtime and draws each step"]
    end

    learner -->|"Uses the editor and buttons on<br/>[Browser UI]"| page
    browser -->|"Loads the page from<br/>[HTML and CSS]"| page
    page -->|"Loads the scripts in fixed order with<br/>[script tags]"| scripts
    scripts -->|"Reads and writes elements of<br/>[DOM API]"| page
    scripts -->|"Schedules the playback timer with<br/>[setInterval and setTimeout]"| browser

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class page,scripts c4container
    class browser c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Web browser | Uses the page |
| Web Browser | External system | Browser | Runs both containers |
| Debugger Page | Container | HTML5 and CSS3 | `index.html` holds the layout, the panel ids and the script tags. `style.css` holds the theme and the animations |
| Debugger Scripts | Container | Vanilla JavaScript | The five files in `js/`. They share one namespace, `window.JSDebugger` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Debugger Page | Types code and presses buttons | Browser UI |
| Web Browser | Debugger Page | Loads the page | HTML and CSS |
| Debugger Page | Debugger Scripts | Loads the scripts in a fixed order | Script tags (`index.html`, lines 173 to 177) |
| Debugger Scripts | Debugger Page | Updates panels, log and console | DOM API |
| Debugger Scripts | Web Browser | Runs the playback and the animation timers | `setInterval`, `setTimeout` |

There is no data store. The learner's code and the steps live in memory and are lost on reload. See [arc42 section 8](../02-arc42/08-crosscutting-concepts.md).

**Evidence:** `index.html`, `style.css`, `js/main.js`, `js/ui.js`
