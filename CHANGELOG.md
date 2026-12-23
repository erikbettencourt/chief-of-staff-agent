# Changelog

Releases are tagged `v` and three numbers, and titled Second Brain and the version. `v1.0.0` is Second Brain 1.0.

## Unreleased

- **The repo is now called Second Brain.** It was chief-of-staff-agent. The chief of staff is still the top role inside it, and old links redirect. Setup recognises a Second Brain made under either name.
- The worker never picks up half-discussed work. A new Queue status, Discussing, holds everything raised on a call until its topic is finished, and only then does it become Approved. A change to something already running goes at the top of its Feedback, marked CHANGE, and the worker rereads the item as it goes.

## v1.0.0, Second Brain 1.0

- Three reviewer checks. Every preview link is opened in a real browser before it reaches your Inbox. If you chose design work, contrast also covers illustrations people need to read, and sites are looked at with a dark mode browser extension on.
- Two gates so nothing slips. The main worker runs the review itself, even when a helper built the work, and nothing reaches Needs review until that review has passed or reached its limit. At the wrap-up, every change you asked for goes into that Queue item's Feedback and the item returns to Approved.
- Next steps stay current. At the wrap-up the chief of staff rewrites the Next step of every project the session touched, checks each topic against recent Decisions before asking, and opens each check-in with what moved. Each hour the project manager compares every Next step with the project's newest Decision, Call Notes and merge, and rewrites any that are stale before anything is asked from them.
- The project manager is now its own fresh agent, started by the worker every hour from a short skill (`.claude/skills/project-manager/SKILL.md`). Each hour it gives everything waiting on you exactly one home, closes what's settled and writes a Waiting count line in the Briefing that has to add up. Weekly duties moved to one pass on Monday mornings.
- The chief of staff has its own skill (`.claude/skills/chief-of-staff/SKILL.md`): a readiness check at the start of every check-in, an asked and answered list in Call Notes, one shorter retry for a cut-off question, and no new asks once you're wrapping up. Open questions carry over to the next check-in until answered.
- New: [docs/what-runs-when.md](docs/what-runs-when.md), every job that runs without you, in plain words.
- The Working Agreement, worker prompt, project instructions and System map templates point to the two skills. Your own specifics stay in your Working Agreement and Project rules, so the skills work as they are.
- Design checks are now optional. Setup asks whether you'll have Claude design or build things, which also tells you it can. The visual QA, accessibility and screenshot review rules are added only if you say yes.

## v0.1.0, Second Brain 0.1

First release.

- A setup skill that asks a few questions and builds the whole system in Notion.
- The core: Queue, Projects, Artifacts, Decisions, Call Notes and the Briefing, with the Working Agreement, Project rules, System map, copy pass and an Inbox: its own page holding only what Claude needs you to look at, kept apart from your own to-dos.
- Four roles in one rulebook: chief of staff, hourly worker, project manager and reviewer.
- Two optional modules: Journal and Relationships.
- No sample data. The setup questions fill everything in.
- Tested end to end on a scratch Notion workspace page, with both modules.
