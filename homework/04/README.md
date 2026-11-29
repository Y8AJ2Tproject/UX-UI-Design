---
week: 4
neptun: Y8AJ2T
---

# HW04 — Project kickoff and problem exploration

Stakeholders: students, lecturers and university IT. How might we centralize deadlines, clarify urgency and minimize task-entry effort? Prioritize dashboard, quick entry, priority labels and completion as must-have; calendar and filters as should-have; reminders and categories as could-have. User story: as a student, I want a single deadline overview so I can avoid missed submissions. Scope excludes university integrations.

## Design artifact
[Open in Figma](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=15-51)

[Supplementary documentation](https://www.figma.com/board/m6fqG2Juae0zNMnxRiHDSQ/UniPlan---UX-Research-and-Documentation?node-id=23-99)

## Official HW04 compliance supplement — 29 November 2026
Source: Chapter 4 homework, Problem definition and opportunity search (4.5.pdf, pp. 1–2).

### Project brief
Problem statement: The problem of university students managing multiple courses is that academic deadlines are distributed across different communication platforms, because of which they struggle to identify urgent work and may overlook important submissions.
Target user: university students managing several courses. Primary task: identify the highest-priority upcoming assignment. Organizational goal: support timely academic submissions; actual submission improvement has not been measured. Constraints: limited planning time, manual entry, mobile-first scripted prototype. Exclusions: automatic platform synchronization, live data persistence and notifications.
User story: As a university student managing multiple courses, I want to quickly identify my highest-priority upcoming assignment so that I can decide what to work on next.
Success criterion: at least 80% identify the highest-priority task within 10 seconds without assistance. Later participant report: 3/3 within 10 seconds; assistance was not recorded, so the complete unassisted criterion is not verified.

### Stakeholders
| Stakeholder | Role | Need or interest |
|---|---|---|
| Students | Primary users | Fast, reliable deadline overview |
| Lecturers | Secondary stakeholders and deadline providers | Timely submissions (expected indirect benefit) |
| University / IT | Indirect stakeholders | Existing academic systems; potential future integration |

### Opportunities and solution ideas
| How Might We question | Ideas and descriptions |
|---|---|
| Help students manage deadlines scattered across platforms? | I1 central dashboard (weekly summary and upcoming deadlines); I5 calendar (monthly view); I8 course categories (group tasks by subject). |
| Help students immediately recognize urgent tasks? | I3 priority labels (High, Medium, Low, text and color); I4 task completion (distinguish finished work); I6 task filters (status and priority). |
| Minimize the effort of maintaining a deadline manager? | I2 quick task entry (title, date and priority in one form); I7 reminders (reduce repeated checking, rather than entry effort itself). |

### Impact × feasibility matrix
| Impact | High feasibility | Low feasibility |
|---|---|---|
| High | I1 dashboard, I2 quick entry, I3 priority labels, I4 completion | I5 calendar, I7 reminders |
| Lower | I6 filters | I8 course categories |

These are relative estimates for the scripted prototype, preserving the original impact/effort grouping with feasibility defined inversely to effort. They are not measured implementation costs or user impacts. I1–I4 are selected because they directly support the focused overview and manageable task lifecycle; calendar is a secondary route; live filters, reminders and categories remain deferred. Automatic integration requires external access and additional engineering, outside scope.

### Evidence and assumptions
Author-reported research paraphrases: P01 scattered Teams/email deadlines supports I1; P02 overlooked phone notes informs I1 and potential I7; P03 unclear calendar urgency informs I3 and potential I6. Later 3/3 participants recognized priority within ten seconds; no causal comparison or help counts. Unverified assumptions: real manual-entry willingness, mobile preference, impact of completion/reminders/categories, relative feasibility. No claim of reduced missed submissions. Next step: test real entry effort and cross-category discovery. The brief and matrix are retrospective clarifications, not newly collected research.
