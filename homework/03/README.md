---
week: 3
neptun: Y8AJ2T
---

# HW03 — Usability and accessibility

## Competitor walkthrough — Microsoft To Do

Date: 29 November 2026. Method: designer walkthrough of the desktop web interface using example academic tasks. Three screenshots were supplied by the project author: My Day Grid view, task creation with due-date menu, and List view with selected task details. This is a qualitative inspection, not a participant experiment.

| Evidence | Observed interface behavior | Heuristic | Design implication for UniPlan |
|---|---|---|---|
| S1: Grid, Importance column | Outline stars indicate importance; dates are shown separately. | Recognition rather than recall | Show written High, Medium and Low labels alongside color; distinguish priority from due date. |
| S1: Grid, task list | Column headings make titles and dates scannable; nearest deadline appears last in this captured ordering. | Aesthetic and minimalist design | Keep task title, date and priority visible; offer a useful default ordering. |
| S2: Add task, calendar icon | Clicking the calendar opens Today, Tomorrow, Next week and Pick a date. | Recognition rather than recall | Retain convenient date choices, but label the date control explicitly. |
| S3: Grid versus List | Author reported that Grid allowed inline editing; switching to List and selecting the task opened its details panel. | Consistency and standards | Make task-detail navigation predictable across views. |
| S3: Selected UX/UI Project | Selected row has a pale blue highlight; details panel shows the selected title. | Visibility of system status | Show selection and clear feedback. |
| S3: Details panel | Steps, reminders, due date, repeat, category, file and note are available. | Aesthetic and minimalist design | Prioritize academic essentials; defer secondary options. |

## Severity and limitations

Medium: potential discoverability friction for importance, date control and differing navigation. Low: possible excess options for the student-specific workflow. These are design-review estimates, not measured user difficulty. Grid and List serve different purposes; the observed difference is not necessarily a defect for experienced users.

Accessibility: written labels supplement icons and colors in UniPlan. Target WCAG AA contrast of 4.5:1 for normal text, meaningful labels, visible keyboard focus and adequate touch targets. Screenshot inspection alone cannot establish keyboard accessibility, screen-reader behavior or contrast compliance. No deceptive pattern was established by these screenshots.

## Evidence

Three source screenshots were supplied in the project conversation; annotated image files are separate from this written analysis. 
- [Original audit board](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=13-51)
- [Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## UniPlan palette contrast audit — 29 November 2026

Method: WCAG 2.2 relative luminance contrast calculation from actual Figma color variables. Normal text threshold 4.5:1 (SC 1.4.3); essential non-text control boundaries 3:1 (SC 1.4.11). Values rounded for display; decisions based on unrounded ratios.

| Pair | Original ratio | Revised ratio | Result |
|---|---:|---:|---|
| Primary text #172033 / #F5F7FB | 15.17 | 15.17 | Pass |
| White / primary blue #3458A8 | 6.76 | 6.76 | Pass |
| High #B91C1C / #FEE2E2 | 5.30 | 5.30 | Pass |
| Medium #92400E / #FEF3C7 | 6.37 | 6.37 | Pass |
| Low #166534 / #DCFCE7 | 6.49 | 6.49 | Pass |
| Secondary text / #FFFFFF | 4.76 | 6.22 | Pass |
| Secondary text / #F5F7FB | 4.44 | 5.80 | Corrected |
| Secondary text / #E1E9F8 | 3.90 | 5.10 | Corrected |
| Border / #FFFFFF | 1.49 | 3.61 | Corrected |
| Border / #F5F7FB | 1.38 | 3.37 | Corrected |

Implemented in Figma: secondary primitive #64748B → #526278; border primitive #CBD5E1 → #78889E. Existing aliases retained. 24 unbound prototype text layers bound to the corrected variable. Structural inspection reported no remaining unbound old text or border paints in its queried scope. The intermediate border #8493A8 was rejected because contrast against the app background was only 2.91:1. Severity: medium design-review estimate for readability/control discoverability, not a participant-reported defect.

Limits: palette-pair analysis, not a full rendered-screen or WCAG compliance audit. Disabled states, opacity, focus, target sizes, keyboard/screen-reader behavior and post-change visual/runtime testing remain to be verified. Decorative borders do not necessarily require 3:1. Participant tests preceded these corrections.

References: [WCAG 2.2 SC 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum), [SC 1.4.11](https://www.w3.org/TR/WCAG22/#non-text-contrast).

## Official HW03 compliance supplement — 29 November 2026
Source: Chapter 3 homework (3.6.pdf, pp. 1–2). Examined task: a university student reviews academic deadlines, identifies urgent work and adds a new deadline in Microsoft To Do web. Evidence: three annotated screenshots S1–S3 and author-reported walkthrough.

| Finding and screenshot | Principle | Possible user consequence | Improvement direction |
|---|---|---|---|
| F1 S1 #1 / S3 #3: star importance control, no visible caption in detail | Recognition; accessibility (WCAG 3.3.2 / 4.1.2 relevant) | Unfamiliar symbol may obscure importance | Written priority labels and accessible name |
| F2 S1 #2: nearest date last in captured order | Visibility / recognition | Urgent deadline may be overlooked | Useful default ordering and explicit sorting |
| F3 S2 #1: date action icon without visible caption before menu opens | Recognition; accessibility (WCAG 3.3.2 / 4.1.2 relevant) | Date entry may be difficult to discover | Explicit date label and accessible name |
| F4 S3 #1: list opens details; author reports Grid permits inline editing | Consistency | Different interactions may confuse | Predictable task navigation |
| F5 S3 #2: numerous secondary actions | Minimalist design | Essential fields compete for attention | Prioritize title, date, priority and completion |
| F6 S1 vs S3: numeric vs relative/day date formatting | Consistency / real-world match | Extra interpretation when comparing dates | Consistent unambiguous dates |

Manual visual screenshot review identifies two icon-only discoverability risks. Contextual heading/menu cues exist; neither finding proves a WCAG violation. Accessible names, tooltip behavior, focus and keyboard operation cannot be confirmed from screenshots. Live manual accessibility check remains pending. No deceptive pattern established.

### State inventory
Normal: observed. Loading, empty and error: not captured. Success: Networking Lab appears in S3; separate success feedback not evidenced. Disabled: muted blank Add in S1 and active appearance after input in S2; actual disabled behavior untested. Missing evidence does not establish missing functionality.

### Persona update and prevention
The Busy Student may have trouble recognizing unfamiliar icon-only actions and comparing inconsistent dates. This is an audit-derived risk, not new interview evidence.
- R1: overlooked urgency — written priority labels, visible dates and useful ordering; later 3/3 participants recognized priority within ten seconds.
- R2: undiscoverable deadline entry — explicit date label, validation, accessible names and keyboard access specified; runtime accessibility not verified.
- R3: weak contrast or unclear focus — palette contrast corrections above, visible focus specification and manual keyboard verification needed.

[Consolidated FigJam audit](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=13-51)
