# 6. Runtime View

This section shows how the main scenarios run, step by step. The scenarios follow the code in `js/main.js`, `js/engine.js` and `js/ui.js`. They describe what the simulator shows, not what a browser would do with the learner's code. The participant names match [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: Run a program

The learner presses Run. The controller builds the full step list once, then plays it back with a timer. The delay per step comes from the speed slider: 850 ms at the default speed of 5.

```mermaid
sequenceDiagram
  participant L as Learner
  participant M as Controller
  participant E as Simulation Engine
  participant U as Renderer
  L->>M: press Run
  M->>U: resetAll
  M->>E: generate with editor text
  E-->>M: ordered step list
  M->>U: setTotalSteps
  loop every speed delay until the list ends
    M->>U: processStep for the next step
  end
  M->>U: mark status Complete
```

Notable points:

- Empty editor text does nothing when Run or Step is pressed (`generateSteps` in `js/main.js`).
- Pressing Run again while paused resumes the timer. Pressing Pause stops it and keeps the index.

## Scenario 2: Promise callbacks run before timers

The "mixed" example has two `setTimeout` calls and a Promise chain. The simulator registers the timers in the Web APIs, then queues the first `then` callback as a microtask. When the synchronous code ends, the event loop drains the microtask queue first. Then it runs the timer callbacks.

```mermaid
sequenceDiagram
  participant S as Synchronous code
  participant W as Web APIs
  participant MQ as Microtask queue
  participant CQ as Callback queue
  S->>S: log Script start
  S->>W: register timer 1
  S->>MQ: queue Promise 1
  S->>W: register timer 2
  S->>S: log Script end
  W->>CQ: timers complete
  MQ->>S: run Promise 1 then Promise 2
  CQ->>S: run timer 1 then timer 2
```

The log and console output are in the order Script start, Script end, Promise 1, Promise 2, setTimeout 1, setTimeout 2. Timers are ordered by registration, not by delay. See [section 11](11-risks-and-technical-debt.md), R-01.

## Scenario 3: async/await pauses at await

The "async/await" example calls `fetchData`. The function logs, calls `getAPI` and reaches `await`. The simulator records a pause and returns to the caller. The timer inside the Promise executor completes later.

```mermaid
sequenceDiagram
  participant S as Synchronous code
  participant F as fetchData
  participant W as Web APIs
  participant CQ as Callback queue
  S->>F: call fetchData
  F->>F: log Fetching
  F->>W: register timer 1000 ms
  F-->>S: paused at await
  S->>S: log After
  W->>CQ: timer completes
  CQ->>CQ: resolve data step
  Note over CQ: The line Got data is not simulated
```

Because the continuation after `await` is not simulated, the line that logs the awaited value never appears. The engine's detail text for the pause says the continuation "is registered as a microtask". No such microtask is created. See [section 11](11-risks-and-technical-debt.md), R-02.

## Other runtime behaviour

- **Pause** stops the timer and keeps the step index. **Resume** starts the timer again.
- **Step** advances exactly one entry in the list. If the run is active, it pauses first.
- **Reset** clears the timer, the list and all panels, and makes the editor editable again.
- **Speed change** while running restarts the timer with the new delay.
- **Animations** are CSS classes (`popping`, `completing`, `dequeuing`) that are removed after 400 ms by a timer in `js/ui.js`.

**Evidence:** `js/main.js`, `js/engine.js` (`_processAwait`, `_processEventLoop`), `js/ui.js` (`processStep`), `style.css`
