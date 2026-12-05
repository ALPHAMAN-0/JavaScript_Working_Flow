# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  q["Quality"]
  q --> usability["Usability"]
  q --> portability["Portability"]
  q --> accuracy["Teaching accuracy"]
  q --> maint["Maintainability"]
  usability --> ux1["Step control and speed"]
  usability --> ux2["Plain explanations"]
  portability --> p1["Runs by opening index.html"]
  portability --> p2["Works without network"]
  accuracy --> a1["Ordering of supported examples"]
  maint --> m1["No build step to maintain"]
  maint --> m2["No automated tests yet"]
```

## Quality scenarios

| ID | Quality | Scenario | Evidence in code | Status |
|----|---------|----------|------------------|--------|
| QS-01 | Usability | Given the sync example is loaded, when the learner presses Run, then each step appears at the speed set on the slider, from 2000 ms (1x) to 150 ms (10x), until the list ends. | `getDelay` in `js/main.js` | Implemented (by reading) |
| QS-02 | Usability | Given a run is in progress, when the learner presses Pause and then Step, then exactly one step is added and the run stays paused. | `onPause`, `onStep` in `js/main.js` | Implemented (by reading) |
| QS-03 | Portability | Given the files are on a local disk and the network is off, when the learner opens `index.html`, then the page loads and the five examples run. | No external resources in the files | Unverified (not run) |
| QS-04 | Portability | Given a phone-width screen (under 768 px), when the page loads, then the panels stack in one column. | Media queries in `style.css` | Unverified (not run) |
| QS-05 | Accuracy | Given the mixed example, when it runs, then the simulated log shows Promise callbacks before timer callbacks. | Event loop model in `js/engine.js` | Implemented (by reading) |
| QS-06 | Accuracy | Given two timers with different delays, when the simulation runs, then the shorter delay fires first. | Not met: timers fire in registration order | Not implemented |

QS-06 is a known gap. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Measures
No performance or timing measures are recorded in the repository. None are stated here.
