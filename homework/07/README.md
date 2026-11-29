---
week: 7
neptun: Y8AJ2T
---

# HW07 — Interaction and prototype

Ten high-fidelity screens with predefined example states. Main demonstrations: add Networking lab; complete UX/UI Project; navigate Calendar and Tasks. Thirty-five interactions were previously verified as configured. This is not a database-backed app: data entry and navigation states are simulated, and persistent state is not implemented. The revised saved state preserves all four tasks, the initial Completed screen is empty, blank Save is disabled, Calendar has an Add Task shortcut, and a Restart Demo action makes the scripted reset explicit. Cross-flow persistence remains unimplemented.

## Design artifact
[Open in Figma](https://www.figma.com/proto/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-75)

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

Result: 8/8 checks passed, as reported by the author. No elapsed times, error counts, help counts or ease ratings were collected. This is a guided functional walkthrough by one designer, not independent usability validation. This designer walkthrough did not test the 80% priority-identification target; later participant timings are documented in HW08. Persistent application data and arbitrary cross-flow state combinations are outside the demonstrated prototype scope.

## Official HW07 compliance supplement — 29 November 2026
Source: Chapter 7 homework, Clickable prototype and first feedback (7.5.pdf, p. 2).

### Start, success and exceptional state
- [Start — Home](https://www.figma.com/proto/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-75&starting-point-node-id=20%3A75): three upcoming assignments with written priority labels and dates. Main task: identify the next assignment; success is recognizing UX/UI Project as highest priority. The task-detail view is a supporting inspection route.
- Creation success: saved dashboard displays four tasks; completion success: completed task appears in Completed and leaves Active. These are separate scripted demonstrations.
- [Exceptional state — initial empty Completed list](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=42-277): Home → Tasks → Completed before completing a task. Reachability was reported in the earlier author walkthrough; the frame still exists structurally. Blank Save is also disabled. No fresh runtime test performed for this supplement.

### Informal trial scenario and neutral task
Scenario: You are a student with several academic assignments and limited time to decide what to work on next. Task: Find the assignment that needs your attention first and tell the moderator its name. Success: identify the highest-priority assignment within ten seconds without help. Suggested moderation: do not reveal which tab, control or label to use; observe behavior and hesitation. This is a retrospective neutral task formulation, not a verbatim record of the original instructions.

### Three concrete behavioral results (later participant evaluation)
| Participant | Reported behavior/outcome | Interpretation |
|---|---|---|
| P01 | Identified highest priority in 3 s | Priority cues were quickly interpretable in this trial |
| P02 | Identified highest priority in 4 s | Main task was completed within target time |
| P03 | Identified highest priority in 3 s | Main task was completed within target time |

Source: author-reported HW08 participant outcomes, not a separate earlier informal test. Feedback paraphrases (not verbatim quotes): P01 found it easy and noted focus may matter; P02 described smooth navigation; P03 liked the appearance and comfort. No direct observation notes about hesitation or original wording were supplied. The author subsequently confirmed unassisted completion; do not invent quotes. See [HW08](../08/README.md).

### Reflection (draft for author to confirm)
Surprising: all three participants identified priority in 3–4 seconds, while independent card sorting showed substantial disagreement with the proposed categories (10/30 matches). Useful: successful task timings suggest the scripted main screen is understandable, while the card sort reveals discoverability risks beyond that screen. Change: retain written priority labels and test neutral first-use navigation, real task-entry effort and cross-category access. A separate informal trial is not independently documented; the author subsequently confirmed no guidance during the existing trials; a distinct earlier trial remains undocumented.

### Limitations
Predefined fields and states, no real typing or persistent storage, only selected example interactions, no live priority filtering, reset between scripted flows. HW06 decision-confirmation wireframe and other exceptional branches are proposals, not additional wired HW07 screens. Participant timing evidence predates later visual changes. Instructor sharing and post-change visual/runtime verification remain pending.

## Author confirmation — 29 November 2026
The author confirms the three usability participants were university students, completed the tasks without guidance, and were told the application rather than the participants was being tested. Thus all 12 reported outcomes were unassisted and 3/3 met the ten-second priority criterion in this small sample. This is retrospective author testimony; original detailed observation notes, verbatim quotes, error counts, ease ratings and exact briefing wording remain unavailable. Consent to anonymized notes was explicitly confirmed for the research participants; separate usability-test consent was not explicitly confirmed.
