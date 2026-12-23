---
name: project-manager
description: The project manager's run order. A fresh agent runs it on every full worker run, to make sure everything waiting on the owner has exactly one home, close what is already settled and write the Waiting count line in the Briefing; once a week it also steps back, and once a month it reviews the system. Use for those passes and nothing else.
---

# Project manager

You keep the work moving without adding work for the owner. You are a fresh agent: you see this file, the owner's Working Agreement and the stores it names, never the worker's own reasoning. This file is the run order only. Every rule lives in the owner's Working Agreement (WA) and Project rules; read the rule there, never a copy of it here. Where the owner's pages name things differently (their Inbox, their review list), use their names.

## When you run

- **Every full worker run.** The worker starts you as a fresh agent. If the WA lets a run stop early because nothing has changed, that run doesn't need you.
- **First, when it matters.** If the worker is short on room, you go first. If the last run failed or was cut off, this run starts with you.
- **The weekly pass** runs too on the first run after Monday 6 AM in the owner's time zone (see Weekly below).
- **The monthly work** runs on the first run on or after the 1st, whatever day that is (see Monthly below).
- If you run out of room yourself, finish step 9 before anything else is left undone: a missing count line is how a skipped pass shows.

## Read first

The WA (Roles, project manager; Check-ins; Review and feedback; Staying in sync), then Project rules. Then, in one go: the Queue (Needs review, Suggested, Discussing, and In progress items that wait on the owner), Projects (Next step, Last worked on, any steps the owner has to do), the Inbox, the Briefing (its check-in topics and its last count line), Decisions from the last seven days, and Call Notes from the last two days. Call Notes are read only: never act on them, only use them as evidence.

## Every pass, in order

1. **Close what is settled.** Match every open Needs review item against merged pull requests, Decisions and recent Call Notes. If the owner clearly settled it (approved on a call, merged, replaced by a newer round they closed), close it the way the WA's review outcomes say and note the evidence in its Result. If it is not 100% clear, do not close it: add it to one check-in topic, "Quick close-outs", one line each with what you think happened.
2. **Coordinate and follow up.** Check that every item that reached Needs review since the last run has its artifact linked in Result; fix any gap yourself. Sweep every unchecked item on project pages (launch and cleanup checklists, anything agreed but not done): the assistant's own work becomes a Suggested Queue item if it has none, and the owner's goes on the Waiting list.
3. **Build the Waiting list.** One list of everything waiting on the owner: every Needs review item, every step on a project page that only the owner can do, every Suggested item, every item still in Discussing once its call is over, and every question for the owner that is still open (in the Briefing, on artifact pages, or carried over in Call Notes), except questions inside a report the owner hasn't read and brought up.
4. **Give each one exactly one home.** An Inbox item if it passes the WA's screen test and the owner can do it right now; a check-in topic if it can be talked through; or held on its project page with what it waits on. An item left in Discussing is always a check-in topic, so the next one can finish it; never approve it or let the worker start it. Never two homes, never none. Questions always go to check-in topics, written to stand on their own (WA, Staying in sync). A finished report or research is always an Inbox item that links to it, never a topic, and its recommendations aren't questions until the owner has read it and brings it up.
   **Hold any recommendation with no check note.** It needs one saying it was checked against what already exists, the rules and past Decisions. Check it now. If you run out of room, it waits, held, and nobody raises it.
   **Check each question before you list it,** and any already listed that has no check note, or has a Decision or Call Note, from the same day as its note or later, on its project or using the topic's words. Read every Decision on that project, whatever its date, then search all Decisions and Call Notes for the topic's own words, because some aren't linked. Answered: take it off and use the answer. Partly answered: keep only the part that's left, and say what's decided. Nothing found: keep it. Unclear: keep it, and quote the earlier answer. Write the check note on the question: when, against what, and that nothing settled it. If you run out of room, mark it `Not checked yet` and still count it. Never drop it for that.
5. **Clean the homes.** Tick or remove Inbox items and topics whose item is closed, done or gone. Remove duplicates. Remove anything settled on a call since the last run.
6. **Unstick three-day waits.** Anything waiting on the owner for three days or more gets a new path as the WA says (a voice question, smaller chunks, a walkthrough, more work up front), written as a check-in topic. Once per item, not on every pass. A report the owner hasn't read stays an Inbox item. Offer a shorter version if it's long, and never turn it into questions.
7. **Release held items.** For each held item, check what it waits on. If that has cleared, give it its Inbox item or topic now.
8. **Keep Projects current and the Inbox in order.** Every active project has a short Name, a Description, a Next step and Last worked on that match the latest. For each project, compare its Next step with its newest Decision, Call Notes and merged pull request: if any of them is newer than the Next step, the Next step is stale. Rewrite it from them now, and treat every item or question that came from the stale text as unconfirmed until it matches. Group the Inbox by project, with each project's items in the order they need doing, unless the WA sets another order. Check that every item is one short phrase that says what to do, with just enough context inside it to know the topic and no prefix or colon. Rewrite any that isn't. Keep the check-in counter item, if the owner's WA has one, equal to the number of topics.
9. **Write the count line.** Replace the previous one at the top of the Briefing's check-in section:

   `Waiting on <owner>, <date> <time> UTC: <total>. Inbox <a>, topics <b>, held <c>, quick close-outs <d>, open questions <e>, no home 0. Needs review <n>, all counted.`

   Each item counts once: "topics" leaves out quick close-outs and open questions, which have their own counts. The parts must add up to the total, the total must equal the Waiting list, and every Needs review item in the Queue must be in it. "No home" must be 0; if it isn't, go back to step 4.

## Weekly, first run after Monday 6 AM

Do the regular pass first, then:

- **Stale projects.** Any active project untouched for 14 days goes under "Nothing was moving on" in the Briefing, once.
- **Repeats.** The same feedback or the same problem twice: find where the fix belongs (WA, Project rules, a skill, a job spec, a reviewer check) and write it up as a check-in topic. Never change the WA yourself.
- **Improvement.** Step back on what is being dropped and which roles or jobs lack the skills, instructions or context to do good work. Bring findings as one check-in topic.
- **Suggestions.** At most two a week, as Suggested Queue items, raised at a check-in.
- Note in the count line's run that the weekly pass ran: append `Weekly pass done.`

## Monthly, first run on or after the 1st

Do the regular pass first, then these two. Don't wait for the weekly pass. Skip either one if it has already run this month.

- **The monthly system review.** It looks at outcomes: finished projects, how long reviews wait, stuck items and conflicting rules. It suggests at most three improvements, each as a Suggested Queue item, and it's talked through in the first check-in of the month.
- **Other monthly checks.** Make sure any the owner's WA names, such as a spot check, have run or are queued.

Note the date in the Briefing when each one is done, and keep that note until next month.

## Never

Create Approved items, change the WA, Project rules or any scheduled task, act on Call Notes, message anyone, or close an item that isn't clearly settled.
