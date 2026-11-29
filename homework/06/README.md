---
week: 6
neptun: Y8AJ2T
---

# HW06 — Wireframes and visual hierarchy

Six grayscale 393 × 852 screens: dashboard, add task, details, calendar, all tasks and completed tasks. Layout emphasizes heading, summary, cards, primary actions and bottom navigation. Reusable wireframe cards, fields, buttons and navigation support consistency.

## Design artifact
[Open in Figma](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=18-2)

[Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## Responsive examples — 29 November 2026
The author created and visually checked compact mobile (320 × 852) and tablet (768 × 1024) dashboard examples. Content, summary, task cards, button and navigation use Fill container; the three navigation tabs distribute available width. Existing 393 × 852 prototype remains separate. These are static responsive demonstrations, not additional tested prototype flows or a production tablet redesign.
[Responsive layouts](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=54-349)

## Official HW06 compliance supplement — 29 November 2026
Source: Chapter 6 homework, Low-fidelity wireframe, page 2. Four additional editable grayscale frames are in the existing HW06 section:
- [WF07 — Larger-screen dashboard (768 × 1024)](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=64-349)
- [WF08 — Empty active list](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=64-364)
- [WF09 — Required date missing](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=64-373)
- [WF10 — Next assignment identified](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=64-387)

All four new frames structurally verified as vertical Auto Layout. Existing six mobile wireframes retained. The tablet uses the existing dashboard and expands Content and navigation to 768 px. Visual screenshot retrieval returned no usable image; clipping and rendering remain to be manually checked.

### Flow and layout logic
WF01 → WF03 → WF10 (decision confirmation); WF01 → WF02 → WF09 (missing date) → correct date → overview; empty active list → WF08 → Add Task. WF03 → WF06 only after actual completion. WF04 Calendar and WF05 Tasks are secondary routes. These are annotated wireframe references, not assertions that each branch is implemented in HW07. Main action is identifying next assignment by written priority and date. Hierarchy: title, weekly summary, task cards, Add Task, navigation. Vertical Auto Layout supports consistent spacing and reusable elements. Larger-screen example preserves content order with more width. See [flow annotations](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=64-397). Instructor access remains to be checked.
