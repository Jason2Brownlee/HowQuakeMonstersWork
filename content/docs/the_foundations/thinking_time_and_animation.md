---
title: "Thinking, Time and Animation"
weight: 70
draft: true
---

# Thinking, Time and Animation

- How the engine invokes QuakeC; ordinary calls versus scheduled `think` functions and event callbacks.
- `time`, `nextthink`, `think` and how different entities can act at different times.
- `$frame` declarations and the special `[frame, next_function]` state-function syntax.
- Expand one state function into conceptual ordinary statements and explain the default 0.1-second schedule.
- Explain how a function body can replace its scheduled continuation, and why calling another state function is not the same as scheduling it.
- State at different levels: animation frame, current continuation, behaviour, attack mode and ordinary entity fields.
- Figures: annotated state-function syntax, a short frame loop, an interrupted frame loop and a scheduling timeline.
