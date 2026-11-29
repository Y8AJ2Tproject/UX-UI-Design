---
week: 5
neptun: Y8AJ2T
---

# HW05 — Information architecture and task flows

Navigation: Home (overview, add, details); Calendar (selected date); Tasks (active/completed). Primary flows: Home → Add task → fill example → save → overview; Home → task details → complete → completed list. Required title and date; default Medium priority; planned validation and cancellation. Proposed card grouping is documented; independent card-sort results are recorded below.

## Design artifact
[Open in Figma](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=16-51)

[Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## Closed card sort — designer pilot (29 November 2026)

One project author independently submitted ten category choices in a structured exercise. This is a formative designer pilot; it is not independent participant validation.

| Feature | Proposed category | Pilot choice |
|---|---|---|
| Completed assignments | Tasks | Home |
| Upcoming deadlines | Home | Home |
| Month view | Calendar | Calendar |
| Add a new assignment | Home | Calendar |
| Priority filters | Tasks | Tasks |
| Deadlines on a selected date | Calendar | Calendar |
| Weekly overview | Home | Calendar |
| Active assignments | Tasks | Tasks |
| Urgent assignments | Home | Home |
| Select a date | Calendar | Calendar |

Agreement: 7 of 10 choices (70%). Three mismatches suggest that features may be expected in more than one location. Keep Home, Calendar and Tasks as primary categories. Propose a completed-task shortcut on Home, an Add Task shortcut on Calendar, and a weekly calendar view as a later enhancement. Calendar Add Task shortcut was subsequently implemented; other enhancements remain proposed. Priority filters also remain a proposed feature rather than a working prototype control. The pilot does not establish the 80% independent first-choice target.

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

## Official HW05 compliance supplement — 29 November 2026
Source: Chapter 5 homework, Information architecture and user flow (5.5.pdf, p. 2).

### Ranked content inventory
1. Essential: task title, due date, written priority, active/completed status; identify next assignment.
2. Essential: upcoming task list, weekly count, details and completion after finishing work.
3. Essential for maintaining list: Add Task, title/date fields, priority selection, Save and Cancel.
4. Secondary: month calendar, selected-day deadlines, active/completed lists.
5. Deferred: working priority filters, reminders, categories and synchronization. Ranking is a design judgment aligned with HW04.

### Sitemap and screen inventory
| Screen | Supported function / intended behavior |
|---|---|
| Home | Weekly count, upcoming cards, written priority, Add Task, details |
| Add Task | Title, date, priority, notes, Save/Cancel |
| Task Details | Inspect deadline and priority; complete only after finishing |
| Calendar | Month view, selected-day list, Add Task shortcut |
| All Tasks | Active list and conceptual priority filter |
| Completed Tasks | Finished items and initial empty state |

Home, Calendar and Tasks are sibling navigation destinations. Add Task is reachable from Home and Calendar; task details from other tabs are intended routes, not all wired in the scripted prototype. All six listed screens were selected for HW06 low-fidelity wireframes. High-fidelity examples use predefined states.

### Main user flow (goal-first)
```mermaid
flowchart TD
  G[Goal: choose next assignment] --> H[Open Home and scan deadlines]
  H --> A{Any active tasks?}
  A -- No --> E[Empty list: offer Add Task]
  A -- Yes --> D[Compare written priority and due date]
  D --> V{Date information valid?}
  V -- No --> X[Flag missing or invalid date; correct details]
  V -- Yes --> P{Clear highest priority?}
  P -- No --> T[Compare due dates and inspect details]
  P -- Yes --> N[Identify next assignment]
  T --> N
  N --> F[Choose assignment; complete only after finishing]
```
Three exceptional states: empty active list, ambiguous/tied priority, missing or invalid date. Empty-list guidance and date correction are intended design rules; not all branches are implemented or tested. Ties should be resolved by comparing dates/details rather than treating color alone as decisive. The main flow begins with the user's goal, not the opening screen.

### Label check lessons
The three-person closed card sort (30 placements) is documented above. Calendar grouping unanimous for month view, date selection and selected-day deadlines; Add Task also unanimously expected there and now has a shortcut. Upcoming deadlines unanimously expected in Tasks, priority filters in Home, weekly overview in Calendar. Preserve tabs while offering cross-category access. Next: goal-based findability retest. Target agreement 80% not met (10/30); no new participant feedback or retest was collected. 
