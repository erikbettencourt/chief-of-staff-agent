---
name: setup
description: Sets up a Second Brain in the person's Notion, or adds a module to an existing one. Use when someone says "set up my Second Brain", "set up the chief of staff agent", or "add the Journal module" / "add the Relationships module".
---

# Set up the Second Brain

You build the whole system in the person's Notion through the Notion connector, then hand them two blocks to paste. Their part stays as small as possible: answering questions, pasting one block into a Claude Project, and approving the worker task.

Files you use, all relative to the repo root:

- `core/stores.md`: every core database and page, with fields and build order.
- `core/requires.md`: who does what, and the setup order.
- `templates/`: the pages you fill in.
- `modules/<name>/module.md`: each optional module.

## How to talk during setup

- Ask one question at a time, in plain words, and wait for the answer.
- Say how many questions there are before you start.
- Keep updates to a few words while you build. Report once at the end.
- Never put the person's answers into any file in this repo. They go only into their Notion.

## 0. Check the connection

Look for the Notion MCP tools (search, fetch, create pages, create database). If they're missing, give the person the command from the README, `claude mcp add --transport http --scope user notion https://mcp.notion.com/mcp`, tell them to type `/mcp` and sign in, and ask them to run setup again. Then stop.

Search Notion for an existing "Working Agreement" page whose changelog says it was created by the setup skill, with either "second-brain" or "chief-of-staff-agent" (the old name of this repo). If one exists, this is not a first setup: ask whether they want to add a module (go to "Adding a module") or start over under a new home page.

## 1. Ask the setup questions

There are eight. Ask them one at a time.

1. **Name.** "What should I call you?"
2. **Time zone.** "What time zone are you in?"
3. **Home.** "Where in Notion should I build this? I can make a new top-level page called Second Brain, or put it under a page you name." Default: a new page called Second Brain.
4. **Voice.** "Will you talk to me by voice, or mostly type?"
5. **Design.** "I can also design and build things for you, like screens, pages, prototypes and small sites. Will you use me for that? If so, I'll check visual work at phone and desktop sizes, in light and dark mode, and for contrast before you see it."
6. **Writing.** "Any rules for how I write for you? For example words or punctuation you never want, or how you like to sound." Also ask them to describe their voice in a sentence or two, for the copy pass. "None" is fine.
7. **Keep out.** "Is there any workspace, repo or system I should never touch, like an employer's?" "None" is fine.
8. **Features.** "There are two optional features. Journal saves journal entries and brain dumps. Relationships logs when you're in touch with people and nudges you every two weeks about anyone you've meant to reach out to. Want either, both, or neither for now?"

Also ask, only if it applies: "Do you have code repos you'd like me to work in?" Ask it when they mention code, GitHub or building things.

Then read back their answers in a few short lines and get one yes before building.

## 2. Build the core

Follow the order in `core/stores.md`.

1. Create the home page (or use the page they named).
2. Create the five databases at the top level of the home page, in order: Projects, Queue, Artifacts, Decisions, Call Notes. Use the exact fields and options in `stores.md`. Give each database a one-line description. Add the Final view to Artifacts.
3. Create the pages: Working Agreement, Project rules, System map, Briefing, Briefing archive, Inbox, Voice and copy pass, Setup. The Inbox is its own page under home, never a section of the person's own to-do list, so review items don't mix with their tasks.
4. Write the home page body at the top of the page, above the databases and pages Notion lists there: links to the Briefing first, then the Inbox, then everything else.

Record the URL of every store and page as you create it. You need them for the links.

## 3. Fill the templates

For each template in `templates/`:

1. Replace `{{NAME}}`, `{{TIMEZONE}}`, `{{TODAY}}` and `{{INBOX_PAGE}}` with their answers and the Inbox page's link.
2. Replace each `{{link:Name}}` with the URL of the store or page with that name.
3. `{{WRITING_RULES}}`: their writing rules as indented sub-bullets, or "  - None yet. Rules are added here with {{NAME}}'s yes." with the name filled in.
4. `{{VOICE_NOTES}}`: their description of their voice as bullets, or "Not described yet. Claude adds notes here as {{NAME}} gives feedback."
5. `{{SEPARATE_SYSTEMS}}`: their answer, or "None."
6. Markers: keep or delete the voice, design and code blocks per their answers, and replace each `module:<slot>` marker with the installed modules' rules for that slot (section 4). Delete every leftover marker and the template's header comment.
7. Write the result into the matching Notion page, converting to Notion's Markdown.

The project instructions and worker prompt go onto the Setup page as two separate code blocks, each with a one-line heading saying where to paste it.

## 4. Install the chosen modules

For each module they chose, read `modules/<name>/module.md` and:

1. Create its databases at the top level of the home page, with every field, in the order given.
2. Add any options it lists to core databases (for example, a Queue Source option).
3. Put each rule block into the Working Agreement at its slot, with links filled in.
4. Ask its "What the person does" questions now, and fill in the rows from the answers.
5. Add a dated line to the Working Agreement changelog: "Added the <name> module."

For the Relationships formula, Next due is Last reached out plus the cadence (7, 30, 91 or 365 days), and blank when Status isn't Active or Cadence is No cadence.

## 5. Hand over the two person steps

Tell the person, in two short lines, what to do now:

1. **Claude Project.** Create a Claude Project, paste the first block from the Setup page into its instructions, and connect Notion to it.
2. **Hourly worker.** The worker must be a cloud Claude Code scheduled task (claude.ai/code/routines, or `/schedule` in Claude Code) that runs hourly with the Notion connector. Never a session `/loop`, which stops when the session ends. If you can create a Claude Code scheduled task yourself and confirm that's what you're creating, offer to create it with the worker prompt and wait for their approval. If you can't confirm it, say so and point them to the second block on the Setup page to create the task themselves.

## 6. Dry run

Check that every piece works, and leave nothing behind.

1. Read every database and page you created.
2. Create a Queue item "Setup test", set it to Approved, then delete it.
3. Run each installed module's check.
4. Write the first Briefing: what was built, the two person steps if they're not done yet, and "Say I'm here in your Claude Project for your first check-in" under Talk through at the next check-in.

## 7. Report

One short message: what was built (counts, not a list), any check that failed in plain words with what you tried, and the one next step for them. If anything failed, add it to the Briefing too.

## Adding a module

When someone says "add the <name> module":

1. Find their Working Agreement and home page with Notion search, and read the Working Agreement.
2. If the module is already installed (its databases exist or its changelog line is there), say so and stop.
3. Ask for a yes, since this changes their rulebook.
4. Do section 4 for that module, then its check from section 6.
5. If the module adds a job, add a row to their System map.
6. Report in one line.

## If something fails

Retry a few times, and try another reasonable route (for example, creating a database empty and then adding fields). Only then tell the person what you tried, the exact error and your best guess why. Never leave half-built stores without saying which ones exist.
