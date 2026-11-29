# HW09 — Iteration and validation

Design decisions: text plus color for priorities; three primary navigation destinations; save/completion feedback; shared components and semantic tokens. Design system contains reusable cards, buttons, fields, navigation and color/radius variables. Trade-off: simple manual entry versus automatic synchronization. Developer handoff: task fields id, title, dueDate, priority, notes, completed; validate required fields; persist state and synchronize views. Formative iteration is documented below; independent participant validation remains pending.

## Design artifact
[Open in Figma](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=30-308)

[Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## Iteration report — 29 November 2026

| Before | Implemented change | Evidence | Verification |
|---|---|---|---|
| Saved example replaced Database Project | Preserve all four tasks and correct dashboard count | Prototype inspection | Author walkthrough passed |
| Completed list showed a task prematurely | Initial empty Completed screen | Prototype inspection | Author walkthrough passed |
| Calendar lacked task creation | Add Task shortcut in Calendar | Designer card sort: task creation assigned to Calendar | Author walkthrough passed |
| Empty form Save advanced the demo | Disable empty Save | Error prevention review | Structurally configured; separate user check not recorded |
| Scripted reset was unclear | Explicit Restart Demo button | State consistency review | Author walkthrough passed |

The revised ten-screen prototype passed 8/8 guided functional checks reported by the project author. This is not independent participant validation. Card-sort agreement was 7/10 for one designer. No measured timings, ease ratings or independent success rates are available.

Deferred: Home completed-task shortcut, weekly Calendar view, live priority filter, persistent cross-flow state and accessibility verification. Retain the three navigation categories and avoid scope expansion before submission.

[Evaluation board](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=17-99)
