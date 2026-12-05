# 10. Quality Requirements

This section lists the quality goals as a tree and as scenarios. Each scenario is linked to its NFR or FR in the [RTM](../05-rtm/README.md). No automated test checks any of them.

## Quality tree

```mermaid
flowchart LR
  q["Quality"]
  q --> usability["Usability"]
  q --> portability["Portability"]
  q --> suitability["Functional suitability"]
  q --> maint["Maintainability"]
  usability --> qs01["QS-01 step speed"]
  usability --> qs02["QS-02 pause and step"]
  portability --> qs03["QS-03 runs offline"]
  portability --> qs04["QS-04 small screens"]
  suitability --> qs05["QS-05 microtasks first"]
  suitability --> qs06["QS-06 timer order by delay"]
  maint --> m1["No build step to maintain"]
  maint --> m2["No automated tests yet"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response.

| ID | Quality | Scenario | Measure | Related requirement | Status |
|----|---------|----------|---------|---------------------|--------|
| QS-01 | Usability | The learner, on the page, presses Run on the sync example. The page shows each step at the speed on the slider, from 2000 ms at 1x to 150 ms at 10x, until the list ends. | Delay table in `getDelay` (`js/main.js`): 2000, 1600, 1300, 1050, 850, 700, 550, 400, 280, 150 ms | [FR-06](../05-rtm/README.md#functional-requirements) | Implemented (by reading) |
| QS-02 | Usability | The learner, during a run, presses Pause and then Step. The page adds exactly one step and stays paused. | One step per Step press (`onStep`, `onPause` in `js/main.js`) | [FR-04](../05-rtm/README.md#functional-requirements), [FR-05](../05-rtm/README.md#functional-requirements) | Implemented (by reading) |
| QS-03 | Portability | The learner, with the files on disk and no network, opens `index.html`. The page loads and the five examples run. | Target not defined. No external resources in the files | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-03](../05-rtm/README.md#non-functional-requirements) | Unverified (not run) |
| QS-04 | Portability | The learner, on a screen under 768 px, opens the page. The panels stack in one column. | Media queries at 1200 px and 768 px in `style.css` | [NFR-04](../05-rtm/README.md#non-functional-requirements) | Unverified (not run) |
| QS-05 | Functional suitability | The learner runs the mixed example. The log shows Promise callbacks before timer callbacks. | Order in the simulated log. Event loop model in `js/engine.js` | [FR-09](../05-rtm/README.md#functional-requirements) | Implemented (by reading) |
| QS-06 | Functional suitability | The learner runs two timers with different delays. The shorter delay fires first. | Target not defined. The code fires timers in registration order | [FR-09](../05-rtm/README.md#functional-requirements) | Not met (see R-01) |

QS-06 is a known gap. See [section 11](11-risks-and-technical-debt.md), R-01.

## Measures

No performance or timing measures are recorded in the repository. The only timing values are the step delays in `getDelay` and the animation time of 400 ms in `js/ui.js`. Target not defined for speed or memory.

**Evidence:** `js/main.js` (`getDelay`), `js/ui.js`, `js/engine.js`, `style.css`, `docs/05-rtm/README.md`
