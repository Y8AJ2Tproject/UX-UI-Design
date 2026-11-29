# Design decision log

| Decision | Rationale | Evidence status |
|---|---|---|
| Central dashboard | Reduce scattered planning | Design hypothesis and research scenarios |
| Text and color priority | Communicate urgency without color alone | Design review |
| Three navigation tabs | Reduce navigation complexity | Designer pilot 7/10; independent card sort 10/30 (33.3%), target not met |
| Quick manual entry | Avoid integration complexity | Scope decision; willingness remains unvalidated |
| Save feedback | Communicate system status | Design review |
| Reusable components and variables | Consistent UI and easier handoff | Figma design system |

Open improvements: task state consistency, clearer priority options, completed-task discoverability, date indicators. Validate with participants before making outcome claims.

## 29 November 2026 — implemented prototype corrections

| Change | Evidence | Verification |
|---|---|---|
| Preserve original tasks after saving | State consistency inspection | Author walkthrough passed |
| Initial empty Completed screen | Premature completion state identified | Author walkthrough passed |
| Calendar Add Task shortcut | Designer card-sort mismatch | Author walkthrough passed |
| Disable empty Save and explicit restart | Error prevention and scripted demo clarity | Restart passed; disabled Save structurally configured |

Remaining: cross-flow persistence, broader usability tests, Home completion shortcut, weekly Calendar view, working priority filter and broader accessibility checks. These are not claimed as implemented.

## Participant evaluation follow-up

Author-reported results: 12/12 tasks successful across three participants; all three recognized priority within ten seconds. Creation was slowest (median 12 s). Retain the tested design; explore real-entry effort later. Small sample and scripted prototype constrain conclusions.

## Accessibility iteration

Palette audit found secondary text at 4.44:1 on app background and essential border color at 1.49:1 on white. Changed shared secondary text to #526278 (5.80:1 on app background), border to #78889E (3.61:1 on white; 3.37:1 on app background), and bound 24 formerly unbound text layers. Existing prototype interaction structure retained. These are calculated palette ratios, not full accessibility certification; visual/runtime recheck pending. See [HW03 audit](https://github.com/Y8AJ2Tproject/UX-UI-Design/blob/main/homework/03/README.md).

## Independent closed card sort — 29 November 2026
Author-reported placements from three independent participants; no qualitative feedback recorded. Small sample; recruitment, conditions and demographics not documented.

| Feature | Proposed | P01 | P02 | P03 |
|---|---|---|---|---|
| Completed assignments | Tasks | Calendar | Calendar | Home |
| Upcoming deadlines | Home | Tasks | Tasks | Tasks |
| Month view | Calendar | Calendar | Calendar | Calendar |
| Add a new assignment | Home | Calendar | Calendar | Calendar |
| Priority filters | Tasks | Home | Home | Home |
| Deadlines on a selected date | Calendar | Calendar | Calendar | Calendar |
| Weekly overview | Home | Calendar | Calendar | Calendar |
| Active assignments | Tasks | Tasks | Home | Home |
| Urgent assignments | Home | Tasks | Calendar | Tasks |
| Select a date | Calendar | Calendar | Calendar | Calendar |

Agreement with proposed primary category: P01 4/10, P02 3/10, P03 3/10; overall 10/30 (33.3%), below the 80% target. Seven of ten features had unanimous participant choices. Three unanimous choices matched the proposal (month view, selected-date deadlines, select a date). The designer pilot (70%) is separate. Retain three navigation tabs but provide cross-category access: Calendar Add Task already implemented; retain Home active preview, consider Calendar completion history and weekly view, Home priority filters, and clearer upcoming/urgent access in Tasks. Proposed enhancements are not claimed as implemented or validated. No post-change independent retest recorded.

## Official HW09 iteration decisions — 29 November 2026
| Evidence | Hypothesis | Implemented change | Rejected alternative / trade-off | Expected effect | Verification / open question |
|---|---|---|---|---|---|
| Designer card sort placed creation in Calendar; later 3/3 independent participants agreed | A shortcut reduces search | Calendar Add Task shortcut | Move creation exclusively to Calendar; would remove Home route | Easier discovery | Author walkthrough passed; independent findability retest pending |
| Initial Completed list misleadingly contained an item | Empty state clarifies status | Initial empty Completed list | Retain sample item; conflicts with initial active list | Accurate initial status | Author walkthrough passed; persistent state unimplemented |
| Secondary text 4.44:1 on app background; informative border 1.49:1 on white | Darker shared tokens improve legibility | Secondary #526278, border #78889E | Individually recolor layers; maintenance inconsistency | Meet 4.5:1 text and 3:1 border targets | 5.80:1 and 3.61:1 respectively; calculated palette ratios, not runtime accessibility certification |

Evidence includes inspection and card sorting preceding the HW08 test, rather than claiming all changes were caused by HW08 findings. Three university students later completed 12/12 tasks without guidance, with 3/3 identifying priority within 10 seconds (author confirmation). Small sample, scripted data entry; no post-contrast participant retest. Next: neutral real-entry and cross-category findability tasks; record first clicks, time, errors and help.

See [HW09 component variants and developer handoff](../../homework/09/README.md).
