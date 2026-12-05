# 3. Context and Scope

This section describes who uses the system, what goes in and out of it, and what is outside its scope.

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| Learner | JavaScript source text in the editor, and button or key presses | The simulated steps: call stack, Web APIs, queues, event loop, log, console output and explanations |
| Course author or teacher | Shares the page with learners (inferred) | Nothing from the system. The page is read-only in use |

The tool stores nothing and has no accounts. The business context is education only.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Editor text area | Plain text, the learner's JavaScript source (never executed) | DOM `textarea` (`id="code-editor"`) |
| Example buttons | One of five fixed snippets from `EXAMPLES` in `js/engine.js` | DOM buttons with `data-example` |
| Run, Pause, Step, Reset, Clear and speed slider | Click and input events | DOM events handled in `js/main.js` |
| Keyboard | Ctrl or Cmd with Enter runs. Space steps when the editor is not focused. Escape resets | `keydown` on the document, `js/main.js` |
| Page panels and console | DOM updates with text and elements | `js/ui.js` |
| Timers | `setInterval` for playback, `setTimeout` for animation resets and the Web APIs simulation | Browser timers |

**Diagram:** [C4 Level 1: System Context](../03-c4-model/01-system-context.md)

## Scope

| Inside the system | Outside the system |
|-------------------|--------------------|
| Parsing a subset of JavaScript: function declarations, `console.log`, `setTimeout`, Promise chains, `new Promise`, `await` and calls | Running the learner's code, or a full JavaScript parser |
| Simulating the call stack, the Web APIs, the microtask queue, the callback queue and the event loop | Real browser event loop behaviour, real timers and real values |
| Drawing each step in the panels | Saving code or results, user accounts and sharing |
| Serving the static files | Hosting, which is GitHub Pages (inferred). The tool does not call it |

## External systems

None. The page does not call any API or service. The browser runs the page, which is a platform, not an external service. See [C4 Level 1](../03-c4-model/01-system-context.md).

**Evidence:** `index.html`, `js/main.js`, `js/ui.js`, `js/engine.js`, `README.md`
