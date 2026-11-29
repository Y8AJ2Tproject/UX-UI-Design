---
week: 8
neptun: Y8AJ2T
---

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

Overall: 12/12 successful; mean 6.67 s. Priority target: 3/3 (100%) within 10 s, meeting the 80% target in this sample (author subsequently confirmed no guidance).

Feedback (paraphrased): P01 found it easy and noted performance may depend on focus; P02 described smooth navigation; P03 liked the appearance and comfortable interface.

Findings: task creation took longest (median 12 s), a low-priority efficiency opportunity rather than an observed failure. No blocking difficulty was reported. Retain the current design; investigate real typing effort and independent card sorting later.

Limitations: small convenience sample; scripted example interactions, not real data entry; error counts, numerical ease ratings, consent procedure and test conditions were not supplied. Outcomes and times are author-reported. Do not generalize to all students or infer accessibility compliance.

## Reusable typography — 29 November 2026
Created 16 local Figma text styles matching existing Inter Regular and Bold formatting: display 34; title 28; headings 26, 22, 20, 18; body 16, 15, 14 (Regular and Bold); captions 13 and labels 12 (Regular and Bold). Applied matching styles to 133 non-instance text layers across prototype screens, responsive examples and component sources; instance descendants were not directly modified. Existing automatic line height and zero letter spacing retained. Post-change visual/runtime verification pending.

## Official HW08 compliance supplement — 29 November 2026
Source: Chapter 8 homework and lessons on findings, severity and mini UI guideline.

### Test plan (retrospective clarification)
Learning goals: determine whether students can identify urgent assignments quickly and create, complete and locate deadlines. Target participants: university students managing several courses; actual recruitment details not supplied. Neutral task scenarios: T1 decide which assignment needs attention first; T2 record Networking lab due 4 Dec, Medium; T3 you finished UX/UI Project, update its status and locate it; T4 tell me what is due 30 November. Success: correct assignment name, saved four-task state, completed item and correct date-specific task respectively. Planned measures: outcome, time, assistance, errors and ease. Only outcomes and timings were supplied. See actual anonymized results above.

### Proposed verbal briefing (not historical evidence)
We are evaluating the interface, not you. Participation is voluntary; you may stop at any time. With your permission I will record anonymized outcomes, timings and comments for this course project. No audio or video recording without separate permission. You can decline or ask for your notes to be removed before submission. Do you agree to participate and allow anonymized notes to be used?
The author subsequently confirmed participants were told the application, not the participants, was being tested. Exact briefing wording and consent to use usability-test notes remain unconfirmed; the text above is a proposed template.

### Findings ranked by severity
| Finding / task | Evidence | Consequence | Assumed cause | Severity | Improvement direction |
|---|---|---|---|---|---|
| T2 creation longest | 11/13/12 s; 3/3 succeeded | Relative time cost | Multiple form steps, unconfirmed | 1 provisional efficiency opportunity, not established defect | Test real typing and effort before optimizing |
| T1 priority recognition | 3/4/3 s; 3/3 correct | Quick recognition | Written cues may help; no comparison | 0 positive observation | Retain priority text |
| T3/T4 completion and date lookup | 6/7/7 and 5/5/4 s; all succeeded | Successful scripted flows | Clear feedback/navigation may help | 0 positive observation | Preserve feedback and date visibility |

No critical or serious participant failure was reported. Feedback is paraphrased above; no verbatim quotes or direct behavior notes supplied. Separate evidence: HW05 card-sort disagreement (10/30) suggests discoverability risk; HW03 palette audit identified contrast failures, subsequently corrected. Prioritize verifying contrast correction for legibility, preserve Calendar Add Task shortcut, then investigate real task-entry effort. No post-change participant retest documented.

### Mini UI guideline
[Figma guideline](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=30-308) and [FigJam evidence](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=17-99).
- Existing primitive and semantic color collections; corrected secondary #526278 and border #78889E. Normal text >=4.5:1; informative boundaries >=3:1. Secondary on background 5.80:1, on white 6.22:1; border on white 3.61:1, on background 3.37:1. See HW03 for full palette calculation. Not a full accessibility certification.
- 16 Inter text styles; automatic line heights retained, implementation body line-height target 1.4–1.6. 
- Created numeric spacing/4, /8, /12, /16, /20, /24, /32, /52 in existing semantic collection. Verified 15 matching padding/gap bindings across Home content, header, summary and compact content, preserving original numeric values. Other frames not comprehensively bound.
- Button: one primary action per screen, consequence named, default/focus/pressed/disabled/loading states specified; aim for 44×44 px targets. Input: persistent above-field label, default/focus/filled/error/disabled states; text error and preserve input. Icons: consistent set and stroke, label ambiguous actions, accessible names in implementation. State rules are specifications, not proof of all variants or runtime behavior.
- Dark mode written proposal: background #172033, surface #243247, text #FFFFFF, secondary #CBD5E1, primary action #AFC6FF with dark text #172033. Recheck status colors, focus and borders before implementation. Mode availability not confirmed; no actual dark mode or tested switch claimed. Course permits written description if modes unavailable.

Updated guideline swatches and research board structurally verified; visual verification and instructor access remain pending.

## Author confirmation — 29 November 2026
The author confirms the three usability participants were university students, completed the tasks without guidance, and were told the application rather than the participants was being tested. Thus all 12 reported outcomes were unassisted and 3/3 met the ten-second priority criterion in this small sample. This is retrospective author testimony; original detailed observation notes, verbatim quotes, error counts, ease ratings and exact briefing wording remain unavailable. Consent to anonymized notes was explicitly confirmed for the research participants; separate usability-test consent was not explicitly confirmed.
