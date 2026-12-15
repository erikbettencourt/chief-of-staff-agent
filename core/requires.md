# What the core needs

Every rule in the Working Agreement assumes something exists. This is the full list, who sets each piece up, and the order.

## The person's part

Kept as small as possible. For the core alone it's four things.

| Step | Why only the person can do it |
| --- | --- |
| Have a paid Claude plan (Pro or above) with Claude Code | It's their account, and scheduled tasks need a paid plan |
| Connect Notion | Sign-in and page access are theirs to grant |
| Paste the project instructions into a Claude Project | Claude can't edit project settings |
| Approve the hourly worker task, or create it from the prompt | Scheduled tasks need the person's approval |

## Claude's part

Everything else.

| Piece | Needed by |
| --- | --- |
| Home page | Everything lives under it |
| Projects, Queue, Artifacts, Decisions, Call Notes | Every role and the loop |
| Working Agreement | Every role reads it first |
| Project rules | The reviewer and worker, per project |
| System map | Read second by every session |
| Briefing and Briefing archive | Check-ins read it; the worker writes it |
| Voice and copy pass | The reviewer's first pass on copy |
| To-do section | Review to-dos and the screen test |
| Setup page | The two blocks the person pastes |
| Dry run | Proves every piece can be read and written |

## Optional connectors

None are needed for the core.

| Connector | Used for |
| --- | --- |
| GitHub | Code projects, and jobs that keep their rules in a repo |
| Mail or calendar, read only | Logging contact in the Relationships module |

## Setup order

1. Person: open the repo in Claude Code and connect Notion.
2. Claude: ask the setup questions.
3. Claude: create the home page, then the databases in the order in `stores.md`, then the pages.
4. Claude: fill the rulebook, System map and Briefing with the person's answers and the real links just created.
5. Claude: install the chosen modules.
6. Claude: write the project instructions and the worker prompt into the Setup page.
7. Person: paste the instructions into a Claude Project and approve or create the worker task.
8. Claude: dry run. Read every store, write one test Queue item and remove it, write the first Briefing.
9. Person: first check-in.
