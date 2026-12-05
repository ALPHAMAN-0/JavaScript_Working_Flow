# 8. Crosscutting Concepts

This section describes the concepts that apply to many parts of the code: input, errors, feedback, state, security and rendering.

## Authentication and authorisation

Not applicable: the tool has no users, accounts or access control.

## Input handling and validation

- The editor accepts any text. Empty input does nothing when Run or Step is pressed (`generateSteps` in `js/main.js`).
- The parser does not reject invalid code. A statement it does not recognise is shown only as a highlighted line, with the type `expression` (`js/engine.js`).
- Unbalanced braces are tolerated. The brace matcher returns the end of the text when no closing brace is found, so the result is a partial simulation with no warning (`_findMatchingBrace`).
- Tab inside the editor inserts two spaces (`onEditorKeydown` in `js/main.js`).

## Error handling

- The code has no `try` and `catch` blocks, and it shows no error message to the learner. (observed in all five scripts)
- Failures in the learner's code are not reported, because the code is not run. See [ADR-0003](../04-adr/0003-simulate-engine-from-parsed-source.md).

## Logging and feedback

- **Execution Log** (`#execution-log`) lists each step in order, with a step number and a symbol for the kind of step. For example `+` is a push and `-` is a pop (`addLogEntry` in `js/ui.js`). The Clear button empties it.
- **Console Output** (`#console-output`) shows the text of each `console.log` call in the simulation. It is not the browser console.
- **Educational Explanation** (`#education-text`) keeps the last five step explanations (`updateEducation` in `js/ui.js`).
- **Debug Information** shows the status, the current function, the stack depth, the pending Web APIs, callbacks and microtasks, and the step counter.
- No logging library or remote logging exists.

## State management

- `state` in `js/main.js` holds the status, the step list, the current index, the timer id and the speed.
- `uiState` in `js/ui.js` holds the step index and the counts that the panels show.
- All state lives in memory. Reloading the page clears it.

## Persistence

Not applicable: nothing is saved. The editor text is lost on reload. The code uses no storage API (observed).

## Security

- The app makes no network calls and loads no external resources (observed).
- The learner's code is never executed. `eval` and `new Function` are not used (observed).
- The log, console and explanation panels write text with `innerHTML` in `addLogEntry`, `updateEducation` and `getStepDescription`. The text includes the learner's own code, so HTML in that code is rendered. This is a self-injection risk. See [section 11](11-risks-and-technical-debt.md), R-04.

## Rendering and animation

- Panels are updated by DOM calls with `getElementById`, through the `dom` object in `js/ui.js`.
- Animations are CSS classes (`popping`, `completing`, `dequeuing`) that are removed after 400 ms by a timer in `js/ui.js`.
- The theme uses CSS custom properties defined in `:root` in `style.css`.

## Internationalisation

English only. The page declares `lang="en"` in `index.html`.

## Accessibility

Not assessed. The page has one `label` element (for the speed slider). No other accessibility work is visible (observed).

## Testing

No automated tests exist. See [section 10](10-quality-requirements.md) and the [RTM](../05-rtm/README.md).

**Evidence:** `js/main.js`, `js/ui.js`, `js/engine.js`, `index.html`, `style.css`
