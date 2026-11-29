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

Author-confirmed qualitative summaries: scattered deadlines, forgotten notes, unclear urgency.

Design response: central overview, clear priorities, quick entry. Manual-entry willingness remains untested.

[Research board and user journey](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation)

---

# 03 — Scope and information architecture

| Home | Calendar | Tasks |
| --- | --- | --- |
| Weekly overview | Month view | Active tasks |
| Urgent deadlines | Selected day | Completed tasks |
| Add task | Date-specific tasks and Add task | Priority filter (concept) |

**Main flow:** Home → Add task → Enter details → Save → View task.

Manual entry is in scope; automatic university integrations are not.

---

# 04 — Design evolution

| Low-fidelity | High-fidelity |
| --- | --- |
| Six grayscale wireframes | Ten interactive screen states |
| Layout and hierarchy | Color, typography and feedback |
| Navigation structure | Reusable UI components |

[Open wireframes](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=18-2) · [Open high-fidelity design](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-74)

---

# 05 — Live prototype demonstration

1. Identify the highest-priority deadline.
2. Add the example Networking lab task.
3. Restart Demo, then open UX/UI Project and mark it completed.
4. Restart the prototype, then open Calendar and its Add Task shortcut.

**[Launch UniPlan prototype](https://www.figma.com/proto/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=20-75&starting-point-node-id=20%3A75)**

The prototype uses predefined interaction states rather than a live database.

---

# 06 — Usability and iteration

- Target: at least 80% identify the highest priority within 10 seconds.
- Evaluation tasks cover priority, creation, completion and calendar navigation.
- Independent card sort: 10/30 category matches (3 participants); 80% target not met.
- 7/10 features had unanimous choices; retain tabs, improve cross-category access.
- Revised prototype: 8/8 guided author checks passed.
- Three participants: 12/12 successful tasks (author-reported).
- 3/3 recognized priority in 3–4 seconds; 80% target met in sample.
- Task creation took longest (median 12 seconds).

**Implemented:** preserve four tasks after Save; empty initial Completed view; Calendar Add Task shortcut; disabled blank Save; explicit restart.

---

# 07 — Mini design system

- Inter typography: 16 reusable text styles; responsive 320/393/768 px examples.
- Written priority labels supported by color.
- Two component sets with seven variants; reusable buttons and fields.
- Semantic design variables and developer handoff.

[Explore the design system](https://www.figma.com/design/gPV8VJq1AvCVxcPyPp7Xyx/UniPlan?node-id=30-308)

---

# 08 — Conclusion

UniPlan demonstrates a focused approach to student deadline management.

**What we learned:** visual simplicity must be supported by clear navigation and feedback.

**Next steps:** broader student testing, priority filters, accessibility verification and persistent task data.

Thank you — questions?
