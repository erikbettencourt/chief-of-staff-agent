# What gets built

The list is the heart of it. Everything else is a light store beside it. Fields and choices are the same in every home, so moving from one to another is a copy, not a redesign.

| Store | Fields | Notes |
| --- | --- | --- |
| List | See [templates/list.md](../templates/list.md) | One item per piece of work |
| Projects | Name, Status, Why it matters, Next step, Last worked on, Quiet after, Resume when | Status is Idea, Active, Paused or Done. Quiet after is empty unless this project has its own number. |
| Decisions | Decision, Date, Project, Item | Item is the ID it changed, or "none" |
| Notes | Name, Date, Status, Project, then the notes | One entry per conversation. Status is Open or Wrapped up. |
| Finished work | Name, Type, Project, Item, Link | The work itself. Review status lives on the list only. |
| Briefing | A few lines, rewritten each run | From [templates/briefing.md](../templates/briefing.md) |
| Inbox | See [templates/inbox.md](../templates/inbox.md) | A Notion table, an Inbox tab in Google Sheets, `inbox.md`, or a view when the list is in Notion |
| My rules | From [templates/my-rules.md](../templates/my-rules.md) | The person's own rules and setup answers. Kept apart from Rules, so an update can't touch it. |
| Rules | The other files in `templates/`, except the briefing, and everything in `skills/`, except setup | Shared by everyone, and replaced by an update |

## The shape in files

```
Second Brain/
  AGENTS.md         "Read rules/working-agreement.md first, then my-rules.md."
  CLAUDE.md         "@AGENTS.md"
  my-rules.md       their own rules, never replaced
  list.md           open items
  done.md           closed items, moved here after a week
  projects.md
  decisions.md
  briefing.md
  inbox.md          only if you don't use Notion for the inbox
  notes/            2027-01-08 garden plan.md
  work/             finished work, one file or folder each
  rules/            the shared rules: working-agreement.md, list.md, worker.md and the rest
```

Every item and project is a heading with one line per field, always in the same order, with empty fields left in. That's what makes moving to Notion clean.

```
## 014 Draft the welcome text
- Task: Draft the welcome text
- Status: Approved
- Project: Garden plan
- Waiting on: Claude
- Waits for: The next run
- Look again: 2027-01-09
- Handed over:
- Open:
- Notes: Two short versions, plain words.
- Feedback:
  - CHANGE 1, 2027-01-08 14:10: one version is enough
- Changed: Yes
- Changes:
- Result:
- Added: 2027-01-07
- Approved on: 2027-01-08
```

## The shape in Google Sheets

One sheet called Second Brain, with a tab for List, Done, Projects, Decisions, Notes, Finished work, Briefing, My rules and Rules. Add one called Inbox if you don't use Notion. The first row of each tab holds the field names. ID is a column of plain text, so 014 keeps its zero.

- **Find a row by its ID,** never by its row number, because rows move.
- **Change only the cells you mean to,** never the whole tab.
- **Rules has two columns,** Page and Rule, with one rule per row. A run reads only the pages it needs.
- **My rules has three columns,** Section, Rule and Added, with every line of the page in its own row. Read the whole tab each time.
- **Long finished work** is a Google Doc in a Drive folder called Second Brain, linked from the Finished work tab.

## The shape in Notion

One database each for the List, Projects, Decisions, Notes and Finished work, at the top level of one page called Second Brain. The briefing, My rules and each shared rule are pages of their own.

| Field | Notion type |
| --- | --- |
| Status, Waiting on | Select |
| Look again, Added, Approved on, Last worked on, Date | Date |
| Changed | Checkbox. Ticked means Yes. |
| Open, Link | URL |
| Project, Item | Relation |
| ID, and everything else | Text |

Make a saved view for each one in the list rules: Waiting on you on screen, Waiting on you by voice, Held, With the assistant, and Needs attention.
