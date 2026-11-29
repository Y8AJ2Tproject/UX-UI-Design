---
week: 9
neptun: Y8AJ2T
---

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
Organized the existing task-card and bottom-navigation main components into two Figma component sets, retaining all seven original component IDs. Task card has Priority=High, Medium, Low, Done; navigation has Active=Home, Calendar, Tasks. Each variant is positioned separately in the set. Original primary button and form field remain standalone components; additional reusable variant sets are documented below. This organizes existing visual states, rather than implementing new runtime behavior. Post-change prototype interaction and visual verification remain pending.

- [Task card variants](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=56-349)
- [Navigation variants](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=56-350)

## Official HW09 iteration decisions — 29 November 2026
| Evidence | Hypothesis | Implemented change | Rejected alternative / trade-off | Expected effect | Verification / open question |
|---|---|---|---|---|---|
| Designer card sort placed creation in Calendar; later 3/3 independent participants agreed | A shortcut reduces search | Calendar Add Task shortcut | Move creation exclusively to Calendar; would remove Home route | Easier discovery | Author walkthrough passed; independent findability retest pending |
| Initial Completed list misleadingly contained an item | Empty state clarifies status | Initial empty Completed list | Retain sample item; conflicts with initial active list | Accurate initial status | Author walkthrough passed; persistent state unimplemented |
| Secondary text 4.44:1 on app background; informative border 1.49:1 on white | Darker shared tokens improve legibility | Secondary #526278, border #78889E | Individually recolor layers; maintenance inconsistency | Meet 4.5:1 text and 3:1 border targets | 5.80:1 and 3.61:1 respectively; calculated palette ratios, not runtime accessibility certification |

Evidence includes inspection and card sorting preceding the HW08 test, rather than claiming all changes were caused by HW08 findings. Three university students later completed 12/12 tasks without guidance, with 3/3 identifying priority within 10 seconds (author confirmation). Small sample, scripted data entry; no post-contrast participant retest. Next: neutral real-entry and cross-category findability tasks; record first clicks, time, errors and help.

## HW09 component variants and developer handoff
Four component sets, 13 variants: original task cards (4) and navigation (3), new [buttons](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=69-365) (Primary, Secondary, Disabled) and [inputs](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=69-372) (Default, Focus, Error). Original standalone components and live prototype retained; new variant sets are separate reusable assets, not a migration of all prototype instances. 53 token-binding operations reported, including color, spacing and radius.

[Design system and annotated handoff](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=30-308): [empty form](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=69-388), [valid filled form](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=69-400), [validation error](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=69-412). Empty/valid are copies; error uses new component instances. Behavior: require trimmed title and valid due date; default Medium, optional notes. Disable Save until valid; show visible focus; preserve values; associate inline error and focus invalid field. While saving disable duplicate submissions; success returns updated overview; failure preserves data and permits retry; confirm dirty cancellation. Loading/failure/dirty cancel are specified, not wired. Accessible labels, logical keyboard order, visible focus, 44 × 44 px target goal, announced status; data fields id/title/dueDate/priority/notes/completed; persistence and synchronization are implementation requirements. Tokens: color/background, color/surface, color/primary, color/text/primary, color/text/secondary, color/border, color/priority/high/text; spacing/8,/16,/20,/24,/52; radius/10. Ready-for-dev flag not verified; visual and runtime checks pending.

[FigJam decision dossier](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99).
