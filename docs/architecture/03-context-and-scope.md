# 3. Context and scope

## Business context
A learner opens the page, writes or picks a JavaScript example, and runs it. The page shows how the engine handles each step. The tool stores nothing and has no accounts. The business context is education only.

## Technical context
The system has no server and no external services. Its only runtime environment is a web browser. The files are static.

```mermaid
flowchart LR
  learner["Learner"] --> browser["Web browser"]
  browser --> page["Debugger page index.html"]
  page --> sim["Simulation in the page js files"]
  sim --> page
```

## Inputs and outputs

| Channel | Input or output |
|---------|-----------------|
| Editor text area | The learner's JavaScript source, as text. It is not executed. |
| Example buttons | One of five fixed snippets from `EXAMPLES` in `js/engine.js`. |
| Buttons and slider | Run, Pause, Step, Reset, Clear log, speed value. |
| Keyboard | Ctrl or Cmd with Enter runs. Space steps. Escape resets. |
| Page panels | Steps, call stack, queues, log, console text, explanations. |

## External systems
None. The page does not call any API or service. GitHub Pages serves the files, but it is not part of the running tool.
