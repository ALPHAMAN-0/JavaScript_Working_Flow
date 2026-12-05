# 1. Introduction and Goals

This section says what the system does for its learner, the features that matter most, the quality goals in priority order, and who cares about it.

## Requirements overview

The JavaScript Engine Debugger Visualizer is an interactive educational tool. A learner writes JavaScript, or picks one of five examples, and watches it run step by step. The page shows the call stack, the Web APIs, the microtask queue, the callback queue and the event loop. The tool does not run the learner's code. It parses the code and simulates the runtime. See [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md).

The most important features:

- A code editor with line numbers. The current line is highlighted during a run.
- A call stack panel with push and pop animations.
- An event loop indicator and a Web APIs panel for timers.
- A microtask queue for Promise callbacks, and a callback queue for `setTimeout` callbacks.
- An execution log, a console output panel and a debug information panel.
- An educational explanation panel that keeps the last five steps.
- Five built-in examples: sync call stack, setTimeout, Promise, async/await and mixed async.
- Run, Pause, Resume, Step, Reset and a speed slider from 1x to 10x.

The full list, with IDs, is in the [RTM](../05-rtm/README.md). The README also lists syntax highlighting. The code does not implement it, see [section 11](11-risks-and-technical-debt.md), R-09.

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability: learnability. Each step has a plain explanation. ([FR-10](../05-rtm/README.md#functional-requirements)) | The purpose is teaching how JavaScript runs. The explanation panel is the main teaching aid. |
| 2 | Portability: zero setup. The page runs by opening `index.html`. ([NFR-01](../05-rtm/README.md#non-functional-requirements)) | The README asks for "Open index.html in a web browser". No build, no server. |
| 3 | Usability: clear step control. The learner can run, pause, step and reset at any time. ([FR-03](../05-rtm/README.md#functional-requirements), [FR-04](../05-rtm/README.md#functional-requirements), [FR-05](../05-rtm/README.md#functional-requirements)) | Step control is what makes the simulation useful. (inferred) |
| 4 | Functional suitability: teaching accuracy for the supported subset. The order of synchronous code, microtasks and callbacks is right. ([FR-09](../05-rtm/README.md#functional-requirements)) | A wrong order teaches the wrong model. Known gaps are in [section 11](11-risks-and-technical-debt.md). |
| 5 | Usability on small screens. The panels stack in one column. ([NFR-04](../05-rtm/README.md#non-functional-requirements)) | Media queries in `style.css` at 1200 px and 768 px. (inferred motivation) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner | A clear picture of how JavaScript runs, with no setup. (inferred from the README) |
| Course author or teacher | A simple page to share with students. (inferred) |
| Maintainer | Small, readable code with clear rules. See the root [CLAUDE.md](../../CLAUDE.md). |

**Evidence:** `README.md`, `index.html`, `js/main.js`, `js/engine.js`, `style.css`, `CLAUDE.md`
