---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: Arial, sans-serif;
    background: #F5F7FB;
    color: #172033;
    padding: 58px 72px;
    font-size: 30px;
  }
  h1 { color: #3458A8; font-size: 48px; }
  h2 { color: #3458A8; }
  a { color: #3458A8; }
  table { font-size: 24px; }
  li { margin-bottom: 12px; }
---

<!-- _class: lead -->
# UniPlan
## Student Deadline Manager

One place. Clear priorities.

UX/UI Design • University of Pécs

---

# 01 — Problem definition

- Academic deadlines arrive through Teams, email, lectures and university systems.
- Students must manually organize scattered information.
- Important tasks can be overlooked.

**Goal:** Make upcoming academic work easier to find and prioritize.

---

# 02 — User research

**Target user:** Busy university students.

Research questions:
- Where do students receive and record deadlines?
- What makes urgent work difficult to identify?
- How much effort is acceptable when adding a task?

Design hypotheses: central overview, clear priorities, quick entry.

[Research board and user journey](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation)

---

# 03 — Scope and information architecture

| Home | Calendar | Tasks |
| --- | --- | --- |
| Weekly overview | Month view | Active tasks |
| Urgent deadlines | Selected day | Completed tasks |
| Add task | Date-specific tasks | Priorities |

**Main flow:** Home → Add task → Enter details → Save → View task.

Manual entry is in scope; automatic university integrations are not.

---

# 04 — Design evolution

| Low-fidelity | High-fidelity |
| --- | --- |
| Six grayscale wireframes | Nine interactive screen states |
| Layout and hierarchy | Color, typography and feedback |
| Navigation structure | Reusable UI components |

[Open wireframes](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=18-2) · [Open high-fidelity design](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-74)

---

# 05 — Live prototype demonstration

1. Identify the highest-priority deadline.
2. Add the example Networking lab task.
3. Open a task and mark it completed.
4. Navigate to the calendar.

**[Launch UniPlan prototype](https://www.figma.com/proto/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-75&starting-point-node-id=20%3A75)**

The prototype uses predefined interaction states rather than a live database.

---

# 06 — Usability and iteration

- Target: at least 80% identify the highest priority within 10 seconds.
- Evaluation tasks cover priority, creation, completion and calendar navigation.
- Designer walkthrough: readable interface and smooth overall navigation.
- Participant timings and task outcomes have not been verified.

**Design review:** improve priority selection, deadline indicators and state consistency.

---

# 07 — Mini design system

- Inter typography and consistent spacing.
- Written priority labels supported by color.
- Reusable task cards, buttons, fields and navigation.
- Semantic design variables and developer handoff.

[Explore the design system](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=30-308)

---

# 08 — Conclusion

UniPlan demonstrates a focused approach to student deadline management.

**What we learned:** visual simplicity must be supported by clear navigation and feedback.

**Next steps:** validate with students, refine interaction states and implement persistent task data.

Thank you — questions?
