# HW09 — Iteration and validation

Design decisions: text plus color for priorities; three primary navigation destinations; save/completion feedback; shared components and semantic tokens. Design system contains reusable cards, buttons, fields, navigation and color/radius variables. Trade-off: simple manual entry versus automatic synchronization. Developer handoff: task fields id, title, dueDate, priority, notes, completed; validate required fields; persist state and synchronize views. Formative iteration is documented below; small-sample participant results are now recorded.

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

The revised ten-screen prototype passed 8/8 guided functional checks reported by the project author. This is not independent participant validation. Card-sort agreement was 7/10 for one designer. Subsequent author-reported participant evaluation: 12/12 successes across three participants, 3/3 identified priority within 10 s. Creation median 12 s. Numerical ease ratings and error counts were not supplied. Retain tested design; investigate real entry friction later.

Deferred: Home completed-task shortcut, weekly Calendar view, live priority filter, persistent cross-flow state and accessibility verification. Retain the three navigation categories and avoid scope expansion before submission.

[Evaluation board](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=17-99)

## Accessibility iteration

Palette audit found secondary text at 4.44:1 on app background and essential border color at 1.49:1 on white. Changed shared secondary text to #526278 (5.80:1 on app background), border to #78889E (3.61:1 on white; 3.37:1 on app background), and bound 24 formerly unbound text layers. Existing prototype interaction structure retained. These are calculated palette ratios, not full accessibility certification; visual/runtime recheck pending. See [HW03 audit](https://github.com/Y8AJ2Tproject/UX-UI-Design/blob/main/homework/03/README.md).

## Component variants — 29 November 2026
Organized the existing task-card and bottom-navigation main components into two Figma component sets, retaining all seven original component IDs. Task card has Priority=High, Medium, Low, Done; navigation has Active=Home, Calendar, Tasks. Each variant is positioned separately in the set. Primary button and form field remain standalone components. This organizes existing visual states, rather than implementing new runtime behavior. Post-change prototype interaction and visual verification remain pending.

- [Task card variants](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=56-349)
- [Navigation variants](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=56-350)
