# Stores

Every database and page the core needs, with its fields and the order to build them in. The setup skill reads this file. Modules list their own stores in their `module.md`.

Everything goes under one home page, at the top level of it. Never nest a database inside a project page or inside Artifacts. Names stay short and easy to scan; longer context for Claude goes in a description field.

## Home page

A plain page, named by the person at setup (default "Second Brain"). Its body is a short list of links to everything below, Briefing first.

## Databases

Create them in this order, because later ones link to earlier ones.

### 1. Projects

One page per project.

| Field | Type | Options or notes |
| --- | --- | --- |
| Name | Title | Short, a few words |
| Status | Select | Idea, Exploring, Active, Paused, Done |
| Priority | Select | High, Medium, Low |
| Next step | Text | One line |
| Description | Text | Context for Claude |
| Resume when | Text | The trigger that brings a Paused project back |
| Last worked on | Date | |

### 2. Queue

One piece of work for Claude per row. Unrelated pieces of work never share a row.

| Field | Type | Options or notes |
| --- | --- | --- |
| Task | Title | |
| Status | Select | Suggested, Discussing, Approved, In progress, Needs review, Done, Dropped |
| Project | Relation | Projects |
| Notes | Text | What the person asked for, with context |
| Feedback | Text | The person's notes when they send work back |
| Result | Text | Link to the Artifact, or a one-line outcome |
| Source | Select | Check-in, Call, Worker (modules add their own) |
| Added | Date | |
| Approved on | Date | |

### 3. Artifacts

Everything Claude makes.

| Field | Type | Options or notes |
| --- | --- | --- |
| Name | Title | Short |
| Type | Select | Research, Draft, Spec, Analysis, Design, Other |
| Status | Select | Needs review, Reviewed, Final, Archived |
| Project | Relation | Projects |
| Description | Text | What it is and what feedback is needed |
| Final part | Text | Which part is final, when only part is |
| Created | Created time | |

Add a view called Final that shows Status Final, grouped by Project.

### 4. Decisions

What the person decided, so nobody asks twice.

| Field | Type | Options or notes |
| --- | --- | --- |
| Decision | Title | A few words |
| Details | Text | The decision with its context |
| Date | Date | |
| Project | Relation | Projects |

### 5. Call Notes

One row per call or chat. The notes themselves go in the page body.

| Field | Type | Options or notes |
| --- | --- | --- |
| Call | Title | Three to five words, or at least the date |
| Status | Select | Open, Wrapped up |
| Mode | Select | Voice, Chat |
| Date | Date | |
| Project | Relation | Projects |
| Wrap-up | Text | The full wrap-up detail |

## Pages

Create these after the databases, so their links resolve. Each one starts from a file in `templates/`.

| Page | Template | Notes |
| --- | --- | --- |
| Working Agreement | `templates/working-agreement.md` | The rulebook. Every role reads it first. |
| Project rules | `templates/project-rules.md` | Starts empty apart from its header. |
| System map | `templates/system-map.md` | Lists the worker and any module jobs. |
| Briefing | `templates/briefing.md` | The worker rewrites it each run. |
| Voice and copy pass | `templates/copy-pass.md` | The reviewer's first pass on any copy. |
| Inbox | none | A page of checkbox items: only what Claude needs the person to look at. Always its own page, kept apart from the person's own to-dos. |
| Setup | none | Holds the two blocks to paste: project instructions and the worker prompt. |
| Briefing archive | none | Older worker logs move here. |
