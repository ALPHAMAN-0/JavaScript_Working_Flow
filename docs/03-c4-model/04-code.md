# C4 Level 4: Code, the step model of the Simulation Engine

This diagram shows the classes in `js/engine.js` that matter most: the parser, the engine and the step objects it returns. It is for developers. The rest of the code is small and is not modelled here.

```mermaid
classDiagram
    class Parser {
        +parse(code)
        -_extractFunctions()
        -_extractTopLevel()
        -_parseStatements(code, lineOffset)
    }
    class ExecutionEngine {
        +generate(code) Step[]
        -_processStatement(stmt)
        -_processEventLoop()
    }
    class Step {
        +int id
        +string type
        +string label
        +string detail
        +int line
        +string callbackLabel
        +string queueType
    }
    ExecutionEngine ..> Parser : parses code with
    ExecutionEngine "1" *-- "*" Step : returns
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Parser | Class | JavaScript, regular expressions and brace counting | Finds function declarations and splits the top level into statements. Each statement gets a type such as `console_log`, `set_timeout` or `promise_chain` |
| ExecutionEngine | Class | JavaScript | `generate(code)` walks the parsed statements and returns the ordered list of steps, including the event loop phase |
| Step | Object | Plain object | One entry of the list. `type` is one of the `StepType` values, such as `push_stack` or `enqueue_microtask`. `line` is the 0-based line for the highlight |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| ExecutionEngine | Parser | Parses the code before the steps are built | Method call (`js/engine.js`) |
| ExecutionEngine | Step | Returns the steps in order | Array (`js/engine.js`) |

The `Step` fields listed are the ones the renderer reads. `callbackBody` and `queueType` also exist on each step.

**Evidence:** `js/engine.js` (`Parser`, `ExecutionEngine`, `_addStep`, `StepType`), `js/ui.js` (`processStep`)
