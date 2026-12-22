# Relationships module

A light touch for staying in touch with people. Claude logs contact on its own when it's clear, and every two weeks asks about a few people whose rhythm has come round. It's a nudge, not a system to run, and Claude never contacts anyone.

## What it needs from the core

- The chief of staff skill.
- Notes, read only, to spot contact that clearly happened.
- The Journal module, if installed, read only.

## What it creates

Two stores beside the others, Relationships first because Outreach links to it. In Sheets they're tabs, and in files they're `relationships.md` and `outreach.md`.

### Relationships

| Field | Type | Options or notes |
| --- | --- | --- |
| Name | Title | |
| Circle | Select | Family, Friends, Professional, Other (the person can rename these) |
| Cadence | Select | Weekly, Monthly, Quarterly, Yearly, No cadence |
| Status | Select | Active, On hold, Natural, No cadence |
| Last reached out | Date | |
| Next due | Formula | Last reached out plus the cadence; blank when Status isn't Active. In Sheets or files, work it out when asked. |
| Met at | Text | |
| Notes | Text | What the person has shared about them |

The cadence is how often the person wants to be in touch. Claude asks every two weeks, whatever the cadence. Status Natural marks people the person is in touch with anyway, who never come up in the ask.

### Outreach

| Field | Type | Options or notes |
| --- | --- | --- |
| Idea | Title | |
| Person | Relation | Relationships |
| Type | Select | Message, Call, Visit, Other |
| Status | Select | Idea, Planned, Done, Dropped |
| Due by | Date | |
| Done on | Date | |
| Source | Select | Check-in, Call, Journal, Logged |
| Why now | Text | |

## Rules it adds

Slot `module:wrap-up`:

```
- **Relationships.** Whenever {{NAME}} mentions they talked to, met, saw or plan to see someone, or Claude drafts a message for them, update that person's row without asking: Last reached out for contact that happened, a dated note for plans, and notes on what {{NAME}} learned about them.
```

Slot `module:check-in`:

```
- **Outreach, light touch.** Contact is logged automatically where it's clear: when {{NAME}} mentions talking to, seeing or texting someone, when Claude drafts a message for a named person, and from new notes and Journal entries (read only). Log it in Outreach and set Last reached out. Every two weeks, at the end of a check-in, ask "Have you reached out to [name]?" about up to three people whose cadence has come round with nothing logged, one at a time, and wait for the answer. Yes: ask a couple of questions about how it went or what's planned, then update their row. No: ask whether they'd like a reminder, and offer to add it to their to-do app. Between asks, say nothing about outreach. {{NAME}} can skip, hold, move or drop anyone with a word. Skip anyone with Status Natural, No cadence or On hold. Never message anyone.
```

Add both to Where things are in the Working Agreement.

## What the person does

Names a few people and how often they want to be in touch, by voice or as a pasted list, and says who they're naturally in touch with already. Claude fills the rows. Names stay in the person's own Second Brain, never in this repo.

## How Claude checks it works

Create one Relationships row named "Setup test" with Cadence Monthly and Status Active, check that Next due fills in, link one Outreach row to it, then delete both.
