# HW08 — Usability testing

Evaluation goal: measure task success and priority recognition. Proposed test: 3–5 students, neutral instructions, four tasks: identify highest priority within ten seconds; add Networking lab due 4 Dec; complete UX/UI Project; find deadline for 30 Nov. Record outcome, time, errors, help and ease rating. Designer reports smooth walkthrough and visible information; participant timings are reported below. Potential issues: priority selection, completed-task discoverability and calendar indicators. These require validation. UI guideline: contrast, labels, target size, consistent feedback and focus.

## Design artifact
[Open in Figma](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=17-99)

[Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## Revised prototype — designer functional walkthrough (29 November 2026)

The project author reported passing all eight predefined checks:

1. Home displays the three original tasks.
2. Add Task opens the example form and saves.
3. The saved dashboard displays all four tasks.
4. Restart Demo restores the initial demonstration.
5. Tasks → Completed initially displays an empty state.
6. UX/UI Project can be marked complete.
7. Active Tasks after completion shows two remaining tasks.
8. Calendar → Add Task opens the task creation flow after restarting.

Result: 8/8 checks passed, as reported by the author. No elapsed times, error counts, help counts or ease ratings were collected. This is a guided functional walkthrough by one designer, not independent usability validation. The designer walkthrough alone did not establish the 80% target. Persistent application data and arbitrary cross-flow state combinations are outside the demonstrated prototype scope.

## Participant evaluation — reported 29 November 2026

Source: project author supplied anonymized results for three participants using the revised prototype. Times in seconds; all twelve outcomes reported successful.

| Task | P01 | P02 | P03 | Mean | Median | Success |
|---|---:|---:|---:|---:|---:|---:|
| T1 Identify highest priority | 3 | 4 | 3 | 3.33 | 3 | 3/3 |
| T2 Add Networking lab | 11 | 13 | 12 | 12.00 | 12 | 3/3 |
| T3 Complete UX/UI Project | 6 | 7 | 7 | 6.67 | 7 | 3/3 |
| T4 Find 30 Nov deadline | 5 | 5 | 4 | 4.67 | 5 | 3/3 |

Overall: 12/12 successful; mean 6.67 s. Priority target: 3/3 (100%) within 10 s, meeting the 80% target in this sample.

Feedback (paraphrased): P01 found it easy and noted performance may depend on focus; P02 described smooth navigation; P03 liked the appearance and comfortable interface.

Findings: task creation took longest (median 12 s), a low-priority efficiency opportunity rather than an observed failure. No blocking difficulty was reported. Retain the current design; investigate real typing effort and independent card sorting later.

Limitations: small convenience sample; scripted example interactions, not real data entry; error counts, numerical ease ratings, consent procedure and test conditions were not supplied. Outcomes and times are author-reported. Do not generalize to all students or infer accessibility compliance.

## Reusable typography — 29 November 2026
Created 16 local Figma text styles matching existing Inter Regular and Bold formatting: display 34; title 28; headings 26, 22, 20, 18; body 16, 15, 14 (Regular and Bold); captions 13 and labels 12 (Regular and Bold). Applied matching styles to 133 non-instance text layers across prototype screens, responsive examples and component sources; instance descendants were not directly modified. Existing automatic line height and zero letter spacing retained. Post-change visual/runtime verification pending.
