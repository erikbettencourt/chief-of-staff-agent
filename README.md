# Chief of staff agent

A small system where you and Claude share a Notion workspace. You talk. Claude captures what you said, queues the work, does it on an hourly schedule, checks it, and brings back only what needs your eyes.

Open this repo in Claude Code, say "set up my Second Brain", answer a few questions, and Claude builds the whole thing in your Notion for you.

## How it works

The system runs as one loop, and every part of it is a plain rule in a rulebook you own.

- **Capture.** Every call or chat gets a row in Call Notes. Claude collects loose notes and doesn't act mid-conversation, unless you say "do it now".
- **Wrap-up.** At the end, each note becomes a Queue item, a decision, an Inbox item, a project note or nothing. Claude reads the new Queue items back and you give one yes for the batch.
- **Queue.** Nothing becomes Approved work without your yes. Approved means "do it now", so there's no scheduling of phases on your behalf.
- **Hourly worker.** A Claude Code scheduled task works every Approved item, oldest first, and saves each result as an Artifact marked Needs review.
- **Project manager.** Runs inside the worker. It keeps every project's next step current, flags projects that stall, holds items you can't act on yet and sorts what reaches you, so your Inbox stays short.
- **Reviewer.** Also runs inside the worker. It checks each piece against your rules and past feedback before you see it, and sends it back for a fix up to three times on its own.
- **Design and builds.** Claude can also design and build things for you, like screens, pages, prototypes and small sites. Say so at setup and the reviewer checks visual work at phone and desktop sizes, in light and dark mode, before you see it.
- **Briefing.** The worker rewrites one page each run: what moved, what needs you and what to talk through next.
- **Check-ins.** Say "I'm here". Claude reads the Briefing and the latest notes first, says how many things there are, then takes them one at a time.
- **Review.** You clear Needs review in one sitting with three outcomes: approve, send back with notes, or drop.

## What setup builds

The core is seven pieces, and two optional modules add to it without changing it.

| Piece | Kind | What it holds |
| --- | --- | --- |
| Queue | Database | Work for Claude, from Suggested to Done |
| Projects | Database | One page per project, with its next step |
| Artifacts | Database | Everything Claude makes, marked for review |
| Decisions | Database | What you decided, so nobody asks twice |
| Call Notes | Database | One row per conversation, the scratchpad |
| Briefing | Page | What moved and what needs you |
| Inbox | Page | Only what Claude needs you to look at |
| Journal | Module | Brain dumps and journal entries, cleaned up |
| Relationships | Module | People you want to stay in touch with, and a light nudge every two weeks |

Setup also writes your Working Agreement (the rulebook), Project rules, a System map, a copy pass and a Setup page with two blocks to paste. The full list with every field is in [core/stores.md](core/stores.md).

## Quick start

Setup takes about fifteen minutes, most of it answering questions.

**You need:**
- A paid Claude plan (Pro or above), since the hourly worker runs as a scheduled task.
- Claude Code installed.
- A Notion account.

**Steps:**

1. Clone this repo and open it in Claude Code.
2. Connect Notion. In your terminal, run:

   ```
   claude mcp add --transport http --scope user notion https://mcp.notion.com/mcp
   ```

   Then type `/mcp` in Claude Code, pick notion and sign in. `--scope user` makes Notion available in every folder, not only this one.
3. Say "set up my Second Brain".
4. Answer the questions. Claude builds everything under one new Notion page and checks that it all works.
5. Create a Claude Project, paste in the project instructions from your new Setup page, and connect Notion to it.
6. Create the hourly worker as a cloud scheduled task, at [claude.ai/code/routines](https://claude.ai/code/routines) or with `/schedule` in Claude Code. Set it to run every hour, add the Notion connector, and paste the worker prompt from the Setup page. Claude offers to do this step for you when it can.
7. Open your Claude Project and say "I'm here" for your first check-in.

To add a module later, open the repo again and say "add the Relationships module" or "add the Journal module".

## What's in this repo

```
.claude/skills/setup/SKILL.md   the setup skill (first setup and adding a module)
core/stores.md                  every database and page, with fields and build order
core/requires.md                what each rule depends on, and who sets it up
templates/                      the rulebook and pages setup fills in
  working-agreement.md
  project-rules.md
  briefing.md
  system-map.md
  copy-pass.md
  project-instructions.md
  worker-prompt.md
modules/                        optional features, each with the same five headings
  README.md                     the module contract
  journal/module.md
  relationships/module.md
CHANGELOG.md
```

## Your data stays yours

Nothing about you lives in this repo. Your answers go only into your own Notion, and the rulebook Claude follows is the copy in your workspace, not the template here. Keep your filled-in pages out of any fork you share.

## Principles

- **You decide, Claude proposes.** Only you approve work or change the rulebook.
- **Capture first, act later.** Conversations stay conversations; the work happens after.
- **Always check the latest first.** Claude reads the newest notes and decisions before it says anything about a project.
- **Never on your behalf.** Claude never messages, publishes, shares or spends without your explicit yes.
- **Stay lean.** One rulebook, short names, no rule added without your yes.

## Today it runs on Claude and Notion

The rules are plain Markdown any assistant can read, so only the setup skill is tied to Claude Code and Notion. Other stores, such as Markdown files in a repo, could come later as modules.

## License

MIT. See [LICENSE](LICENSE).
