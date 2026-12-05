# 1. Introduction and goals

## Purpose
The JavaScript Engine Debugger Visualizer is an interactive educational tool. A learner writes JavaScript, then watches it run step by step. The page shows the call stack, the Web APIs, the microtask queue, the callback queue and the event loop. Source: [README.md](../../README.md).

The tool does not run the learner's code. It parses the code and simulates the runtime. See [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md).

## Key features
- Code editor with line numbers. The current line is highlighted during a run.
- Call stack panel with push and pop animations.
- Event loop indicator, Web APIs panel for timers.
- Microtask queue (Promise `then` callbacks) and callback queue (`setTimeout` callbacks).
- Execution log, console output panel and debug information panel.
- Educational explanation panel that keeps the last five steps.
- Five built-in examples: sync call stack, setTimeout, Promise, async/await and mixed async.
- Run, Pause, Step, Reset and a speed slider from 1x to 10x.

The README also lists syntax highlighting. The code does not implement it. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Top quality goals
1. **Learnability.** Each step is shown with a plain explanation. Evidence: the education panel in `index.html`, the `updateEducation` function in `js/ui.js`.
2. **Zero setup.** Opening `index.html` in a browser is enough. Evidence: the README "How to Use" section.
3. **Clear step control.** The learner can run, pause, step and reset at any time. Evidence: the button handlers in `js/main.js`.
4. **Usable on small screens.** Panels stack in one column below 1200 px and 768 px. Evidence: media queries in `style.css`.

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Learners who use the tool in a browser | A clear picture of how JavaScript runs. (inferred from the README) |
| Teachers or course authors who share the tool | A simple setup they can hand out. (inferred) |
| Repository maintainers | Small, readable code with clear rules. See [CLAUDE.md](../../CLAUDE.md). |
