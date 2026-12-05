# 8. Crosscutting concepts

## Authentication and authorisation
Not applicable: the tool has no users, accounts or access control.

## Input handling and validation
- The editor accepts any text. Empty input does nothing when Run or Step is pressed.
- The parser does not reject invalid code. Statements it does not recognise are shown only as a highlighted line (`expression` type in `js/engine.js`).
- Tab inside the editor inserts two spaces.

## Error handling
- The code has no `try` and `catch` blocks and shows no error message to the learner. (observed in all five scripts)
- Unbalanced braces are tolerated: the brace matcher returns the end of the text when no closing brace is found. The result is a partial simulation with no warning. (observed)
- Failures in the learner's code are not reported, because the code is not run. See [ADR-0003](../adr/0003-simulate-engine-from-parsed-source.md).

## Logging and feedback
- The **Execution Log** panel lists each step in order, with a step number and a symbol for the kind of step (for example `+` for push and `-` for pop).
- The **Console Output** panel shows the text of each `console.log` call in the simulation. It is not the browser console.
- The **Educational Explanation** panel keeps the last five step explanations.
- No logging library or remote logging exists.

## State management
- `state` in `js/main.js` holds the status, the step list, the current index, the timer id and the speed.
- `uiState` in `js/ui.js` holds the rendered elements and the counters.
- All state lives in memory. Reloading the page clears it.

## Persistence
Not applicable: nothing is saved. The editor text is lost on reload. The code uses no storage API. (observed)

## Security
- The app makes no network calls and loads no external resources.
- The learner's code is never executed, and `eval` and `new Function` are not used. (observed)
- The log and explanation panels insert text with `innerHTML`. The text includes the learner's own code. This is a self-injection risk. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Rendering and animation
- Panels are updated by DOM calls with `getElementById`.
- Animations are CSS classes (`popping`, `completing`, `dequeuing`) that are removed after 400 ms by `setTimeout` in `js/ui.js`.
- The theme uses CSS custom properties defined in `:root` in `style.css`.

## Internationalisation
English only. The page is declared as `lang="en"` in `index.html`.

## Accessibility
Not assessed. The repository contains one `label` element (for the speed slider). No other accessibility work is visible. (observed)

## Testing
No automated tests exist. See [10-quality-requirements](10-quality-requirements.md).
