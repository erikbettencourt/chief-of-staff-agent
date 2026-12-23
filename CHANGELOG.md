# Changelog

Releases are titled Second Brain, then `v` and two numbers. Tags are `v` and three numbers. Second Brain v2.0 is tagged `v2.0.0`.

## Unreleased

- **Settled questions don't come back.** Every question for you is checked against the project's past decisions before it's asked, and again before a check-in. The question carries a note saying what it was checked against. If nobody has checked one yet, it waits on the list instead of being asked or dropped.
- **Shorter confirmations.** When something's done, you hear one sentence, wrap-ups included. It doesn't list the changes or repeat what you just talked about.
- **Reports wait for you to read them.** When a report is ready, you hear so in one line and it goes on your to-do list with a link. Nobody goes through it with you or asks about its recommendations until you've read it and bring it up.
- **Recommendations are vetted first.** Before you hear one, it's checked against what you already have, your rules and past decisions. It says what exists, what would change and what you'd notice. One that's already covered, already settled or asks for nothing is dropped. This one hasn't been tried in a real chat or run.
- **If you're on 1.0,** the question check and the report rule are in both skills in `.claude/skills/`, so you get them too. The project manager there also holds any recommendation nobody has checked. Your own rulebook still decides how confirmations sound.

## v2.1.0, Second Brain v2.1

Your own rules now have their own page, so you can take a later release without losing them.

**Not tested from start to finish yet.** Making the files, adding a rule and taking a pretend update were tried on made-up files in a folder. A fresh Claude session read a filled-in example and followed the right rules, but it didn't run setup or an update. None of it has been tried in Notion or Google Sheets, and nobody has done a full setup on a real, empty workspace. The wording for to-dos, the reviewer and the 1.0 skills was added after those tests.

**Your own rules**

- **A My rules page for everyone.** Setup puts your answers there, and any rule you state later goes there too. It has short instructions and a few made-up samples, marked so they're never followed.
- **Your rules win.** When one disagrees with a shared rule, yours is the one that's followed. That includes the safety rules, because your copy is yours.
- **"Update my Second Brain."** It takes the latest release and replaces only the shared rules. Anything the new release drops is listed first, and you can keep it as your own rule.
- **Moved.** Project rules, Where things are, and your writing voice and approved lines are now part of My rules. The separate Project rules page is gone.
- **Downloads come from the latest release,** not from work in progress, for setup and for updates.

**The shared rules**

- **Safety rules are protected here.** A pull request that loosens one is flagged to the repo's owner and merged only with their yes. The README lists them.
- **To-dos are short.** Each one is a short phrase that says what to do, with just enough context to know the topic. They're grouped by project, in the order they need doing.
- **Each project is checked against its own design system,** the one named on its project or in its rules.
- **The reviewer never asks whether you want more versions.** If more would help, it sends the work back for them first.

**If you're on 2.0,** the first update makes your My rules page from your old pages and checks it with you. You'll have two new blocks to paste.

**If you're on 1.0,** your rulebook opens two skills in `.claude/skills/`. They haven't moved, and they still work with your rulebook. This is what changed in them:

- **When the project manager runs.** It runs on every full worker run. If your rules let a quiet run stop early, that run skips it.
- **How fresh the count line is.** Under about two hours is still fresh. If your rules let quiet runs stop early, a line from the last full run counts too.
- **The order of your Inbox.** It's grouped by project, in the order things need doing. An order in your own rules still wins.
- **Short Inbox items.** The project manager checks each one is a short phrase, and rewrites any that isn't.
- **The monthly system review** is written into the project manager's skill, with at most three suggestions. It runs on the first run on or after the 1st, apart from the weekly pass.
- **Gone.** The weekly check for bloated skills.

## v2.0.0, Second Brain v2.0

A lighter version that works on Claude or ChatGPT and doesn't need GitHub. You need a paid Claude or ChatGPT account.

**Not tested from start to finish yet.** The rules were tested on made-up files, but nobody has done a full setup on a real, empty workspace. The README lists what was and wasn't tested. [Second Brain v1.0](https://github.com/erikbettencourt/second-brain/tree/a535065f359ea7cd5fc44c9c02a4084094633108) is still there if you'd rather start with that.

- **One list.** Every open item says who it's waiting on, what it waits for, when to look again and where to open it. To-dos, topics and counts are views of it.
- **Choose where it lives.** We recommend a free Notion inbox with the writing in Google Sheets or a folder. Everything in Notion and everything on your computer also work, and files can move into Notion later.
- **Changes don't get lost.** A change to approved work sets Changed, which stays until someone writes down what was done about it. If it came too late, you're told and it becomes the next round.
- **Help starting and unsticking projects.** Setup asks what you've always wanted to do. A project that's quiet for a week comes up with one small step, and you can change the number.
- **A one-page Working Agreement.** Everything else opens only when it's needed. The project manager works through Needs attention instead of comparing lists.
- **It tells you what it thinks.** It doesn't praise or agree just to please. It says what works, what doesn't and why.
- **Short when it's done, slow when you're following along.** Finished work gets one sentence. Instructions come one step at a time, and it waits for you between them.
- **A few habits from 1.0 are back.** One piece of work per item, earlier versions stay viewable, and a project's requirements page stays current.
- **Private details stay private.** They're kept out of anything public.
- **The repo is now called Second Brain.** It was chief-of-staff-agent. The chief of staff is still the top role inside it, and old links redirect.
- **Connectors are part of setup,** for chats and for the scheduled task, and setup ends with a test of both.
- **Only finished topics get picked up.** Anything still being talked through is Discussing, and the worker never takes it.
- **Gone.** The count line, the check-in counter, review status in two places and the System map.
- **If you're on 1.0,** you can stay on it. Your rulebook links to two skills in `.claude/skills/`, and those files haven't moved. Since 1.0 they've gained rules for unfinished topics and for changes to work that's already running. To upgrade, see [homes/notion.md](homes/notion.md).

## v1.0.0, Second Brain v1.0

- Three reviewer checks. Every preview link is opened in a real browser before it reaches your Inbox. If you chose design work, contrast also covers illustrations people need to read, and sites are looked at with a dark mode browser extension on.
- Two gates so nothing slips. The main worker runs the review itself, even when a helper built the work, and nothing reaches Needs review until that review has passed or reached its limit. At the wrap-up, every change you asked for goes into that Queue item's Feedback and the item returns to Approved.
- Next steps stay current. At the wrap-up the chief of staff rewrites the Next step of every project the session touched, checks each topic against recent Decisions before asking, and opens each check-in with what moved. Each hour the project manager compares every Next step with the project's newest Decision, Call Notes and merge, and rewrites any that are stale before anything is asked from them.
- The project manager is now its own fresh agent, started by the worker every hour from a short skill (`.claude/skills/project-manager/SKILL.md`). Each hour it gives everything waiting on you exactly one home, closes what's settled and writes a Waiting count line in the Briefing that has to add up. Weekly duties moved to one pass on Monday mornings.
- The chief of staff has its own skill (`.claude/skills/chief-of-staff/SKILL.md`): a readiness check at the start of every check-in, an asked and answered list in Call Notes, one shorter retry for a cut-off question, and no new asks once you're wrapping up. Open questions carry over to the next check-in until answered.
- New: [docs/what-runs-when.md](docs/what-runs-when.md), every job that runs without you, in plain words.
- The Working Agreement, worker prompt, project instructions and System map templates point to the two skills. Your own specifics stay in your Working Agreement and Project rules, so the skills work as they are.
- Design checks are now optional. Setup asks whether you'll have Claude design or build things, which also tells you it can. The visual QA, accessibility and screenshot review rules are added only if you say yes.

## v0.1.0, Second Brain v0.1

First release.

- A setup skill that asks a few questions and builds the whole system in Notion.
- The core: Queue, Projects, Artifacts, Decisions, Call Notes and the Briefing, with the Working Agreement, Project rules, System map, copy pass and an Inbox: its own page holding only what Claude needs you to look at, kept apart from your own to-dos.
- Four roles in one rulebook: chief of staff, hourly worker, project manager and reviewer.
- Two optional modules: Journal and Relationships.
- No sample data. The setup questions fill everything in.
- Tested end to end on a scratch Notion workspace page, with both modules.
