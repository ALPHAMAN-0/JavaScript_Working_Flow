# C4 Level 1: System Context

This diagram shows the JavaScript Engine Debugger Visualizer as one box, the learner who uses it, and the web browser that runs it. It is for everyone. The system has no server and no external services.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Writes JavaScript and steps through how it runs"])
    system["<b>JavaScript Engine Debugger Visualizer</b><br/>[Software System]<br/>Simulates the call stack, Web APIs, queues and event loop for the code it is given"]
    browser["<b>Web Browser</b><br/>[External System]<br/>Loads the page and provides the DOM and timers"]

    learner -->|"Writes code and presses Run, Step, Pause, Reset using<br/>[Mouse and keyboard]"| system
    system -->|"Shows each simulated step in<br/>[Web page panels]"| learner
    browser -->|"Loads and runs the page using<br/>[HTML, CSS and JavaScript]"| system
    system -->|"Uses the DOM and the timer functions of<br/>[Browser APIs]"| browser

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class system c4system
    class browser c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Web browser | Writes a JavaScript program, or picks one of five examples, and watches the simulation |
| JavaScript Engine Debugger Visualizer | Software system | HTML, CSS, vanilla JavaScript | Parses the code, builds the steps and draws them |
| Web Browser | External system | Any modern browser (inferred, see [arc42 section 2](../02-arc42/02-architecture-constraints.md)) | Runs the page. The code uses its DOM and its `setInterval` and `setTimeout` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | JavaScript Engine Debugger Visualizer | Writes code and controls the run | Mouse and keyboard events |
| JavaScript Engine Debugger Visualizer | Learner | Shows the steps, the log and the console output | DOM updates |
| Web Browser | JavaScript Engine Debugger Visualizer | Loads and runs the page | HTML, CSS and JavaScript |
| JavaScript Engine Debugger Visualizer | Web Browser | Draws the panels and schedules the playback timer | DOM API, `setInterval`, `setTimeout` |

The learner's code is never executed. It is parsed as text. See [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md).

**Evidence:** `index.html`, `js/main.js`, `js/ui.js`, `js/engine.js`, `README.md`
