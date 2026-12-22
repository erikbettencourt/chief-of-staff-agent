# The list

Every open piece of work is one item on one list. This page works the same wherever the list lives. {{NAME}} is the owner, and {{ASSISTANT}} is the assistant.

## Fields

| Field | What goes in it |
| --- | --- |
| ID | Three digits, never reused. The next one is the highest ever used plus one. |
| Task | A short name |
| Status | Suggested, Discussing, Approved, In progress, Needs review, Done or Dropped |
| Project | The project's name |
| Waiting on | {{ASSISTANT}}, {{NAME}} on screen, {{NAME}} by voice, or Held |
| Waits for | What has to happen next, in a few words |
| Look again | The date to check it again |
| Open | A link to the thing itself, or its file path |
| Notes | The full request, in {{NAME}}'s words |
| Feedback | What {{NAME}} said later, newest first |
| Changed | Yes while a change is waiting to be dealt with, otherwise empty |
| Changes | One line for each change, saying what was done about it |
| Result | One line on what was made or how it ended |
| Added, Approved on | Dates |

Dates are written 2027-01-08. Times are {{TIMEZONE}}.

**On screen** means {{NAME}} has to look at something. Everything else is **by voice**, which includes typing in a chat. **Held** means you agreed to wait.

Things only {{NAME}} can do don't get their own status. If one is blocking work, put it in Waits for on that item. Their other errands stay on their own to-do list.

## Views

- **Still open.** Any status except Done and Dropped.
- **Ready.** Approved, and Waiting on is {{ASSISTANT}}. Nothing else can be picked up.
- **Waiting on {{NAME}}.** Still open, and Waiting on is {{NAME}} on screen or by voice.
- **Held.** Still open, and Waiting on is Held.
- **Needs attention.** Any item where Changed is Yes, whatever its status. Also any item still open where one of these is true:
  - Waiting on or Look again is empty.
  - Look again is today or earlier.
  - Status is Discussing.
  - Status is In progress and Waiting on is {{ASSISTANT}}, in case a run stopped.
  - Status is Approved but Waiting on is still {{NAME}}.

## An item's life

1. **Raised.** Add it right away as Discussing, waiting on {{NAME}} by voice. Ideas from {{ASSISTANT}} go in as Suggested.
2. **Approved.** Only once the topic is finished, the full request is in Notes, and {{NAME}} has said yes. Set Approved on, set Waiting on to {{ASSISTANT}}, and set Look again to tomorrow.
3. **In progress.** Read the item again, then set this the moment work starts. Write "Run started" with the date and time in Waits for.
4. **Needs review.** Fill in Open and Result, and set Waiting on to {{NAME}}. Look again is three days out.
5. **Done or Dropped.** Clear Waiting on, Waits for and Look again. Keep Open and Result.

If {{NAME}} sends work back, their words go at the top of Feedback. It returns to Approved, waiting on {{ASSISTANT}}, once they've finished giving feedback. Until then it's Discussing.

If a conversation drops mid-topic, its items stay in Discussing. The next conversation finishes them. They're never approved automatically.

## Changing something already approved

**Whoever hears the change** does this, in order:

1. Add it at the top of Feedback, numbered and dated: `CHANGE 2, 2027-01-08 14:10: make it one page`.
2. Set Changed to Yes. If they haven't finished giving the change, also set Status to Discussing, so a dropped call can't approve half of it.
3. Read the item back. Look at its status now, not the one you remember.
   - **Approved or In progress.** Say it'll be worked in.
   - **Needs review or Done.** Say "That round had already finished, so your change is the next one." Set it to Approved, waiting on {{ASSISTANT}}, once they've finished giving the change.

**Whoever works on the item** checks for changes before each main step, and before and after handing over.

1. Find every CHANGE in Feedback that has no line in Changes, or whose line still says "next round".
2. If the status is Discussing, stop. Keep what you have, and leave Changed at Yes.
3. Otherwise work the change in.
4. Add a line to Changes: `CHANGE 2, picked up 2027-01-08 15:05: worked in, cut to one page`.
5. Read Feedback again. Clear Changed only when every CHANGE has a line and none says "next round".

**If a change lands as you hand over,** write "next round" on its line and leave Changed at Yes. Set the item to Approved, waiting on {{ASSISTANT}}, and tell {{NAME}} the round had already finished. The next run works it in and updates the line.

## Writing safely

- **Change one item at a time.** Read it just before you write, and touch only its own fields.
- **Read it back** before saying it's done.
- **The list wins.** If an inbox, a briefing or a to-do app disagrees with it, fix the other one.
