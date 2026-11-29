# Design decision log

| Decision | Rationale | Evidence status |
|---|---|---|
| Central dashboard | Reduce scattered planning | Design hypothesis and research scenarios |
| Text and color priority | Communicate urgency without color alone | Design review |
| Three navigation tabs | Reduce navigation complexity | Designer card sort: 7/10 category matches; independent validation pending |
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
