# The list

Every open piece of work is one item on one list. This page works the same wherever the list lives. {{NAME}} is the owner, and {{ASSISTANT}} is the assistant.

## Fields

| Field | What goes in it |
| --- | --- |
| ID | Three digits, never reused. The next one is the highest ever used plus one. |
| Task | One short phrase that says what to do. See Naming a task. |
| Status | Suggested, Discussing, Approved, In progress, Needs review, Done or Dropped |
| Project | The project's name |
| Waiting on | {{ASSISTANT}}, {{NAME}} on screen, {{NAME}} by voice, or Held |
| Waits for | What has to happen next, in a few words |
| Look again | The date to check it again |
| Handed over | The date and time it last started waiting on {{NAME}}. Set it every time that happens, and keep it when the item closes. |
| Open | A link to the thing itself, or its file path |
| Notes | The full request, in {{NAME}}'s words |
| Feedback | What {{NAME}} said later, newest first |
| Changed | Yes while a change is waiting to be dealt with, otherwise empty |
| Changes | One line for each change, saying what was done about it |
| Result | One line on what was made or how it ended |
| Added, Approved on | Dates |

Dates are written 2027-01-08. Times are {{TIMEZONE}}.

**On screen** means {{NAME}} has to look at something. Everything else is **by voice**, which includes typing in a chat. **Held** means you agreed to wait, or neither of you can do anything yet.

Things only {{NAME}} can do don't get their own status. If one is blocking work, put it in Waits for on that item. Their other errands stay on their own to-do list.

**Naming a task.** Say what to do, with just enough context to know the topic. That's usually the project, but it doesn't have to be its whole name. Use no prefix or colon, and never a meeting date or an internal name in place of the project. "Pick a look for the garden plan" works. "Garden plan: pick a look" and "Pick a look for the Friday meeting" don't.

**One piece of work per item.** Two unrelated asks are two items, even if they came up together.

## Views

- **Still open.** Any status except Done and Dropped.
- **Ready.** Approved, and Waiting on is {{ASSISTANT}}. Nothing else can be picked up.
- **Waiting on {{NAME}}.** Still open, and Waiting on is {{NAME}} on screen or by voice. Group it by project, in the order things need doing.
- **Held.** Still open, and Waiting on is Held.
- **Needs attention.** Any item where Changed is Yes, whatever its status. Also any item still open where one of these is true:
  - Waiting on or Look again is empty.
  - Look again is today or earlier.
  - Status is Discussing.
  - Status is In progress and Waiting on is {{ASSISTANT}}, in case a run stopped.
  - Status is Approved but Waiting on is still {{NAME}}.

## An item's life

1. **Raised.** Add it right away as Discussing, waiting on {{NAME}} by voice. Ideas from {{ASSISTANT}} go in as Suggested.
2. **Approved.** Only once the topic is finished, the full request is in Notes, and {{NAME}} has said yes. Set Approved on, set Waiting on to {{ASSISTANT}}, and set Look again to tomorrow. Approved means now, so don't add dates or phases {{NAME}} didn't ask for.
3. **In progress.** Set this the moment work starts. In Waits for, write your start time to the second, then when you were last at work: `Run 2027-01-08 14:00:07, last seen 14:00`. Read it back. If another run's start time is there, leave the item to it.
4. **Needs review.** Fill in Open and Result, set Waiting on to {{NAME}}, and set Handed over. Look again is three days out.
5. **Done or Dropped.** Clear Waiting on, Waits for and Look again. Keep Open and Result.

**A finished report or research** waits on {{NAME}} on screen, with its link in Open. Its questions and recommendations stay in the report. They don't become items or questions until {{NAME}} has read it and brings it up.

If {{NAME}} sends work back, their words go at the top of Feedback. It returns to Approved, waiting on {{ASSISTANT}}, once they've finished giving feedback. Until then it's Discussing.

If a conversation drops mid-topic, its items stay in Discussing. The next conversation finishes them. They're never approved automatically.

## Checking a question

A question for {{NAME}} is checked before it goes on the list, whoever writes it.

1. **Look in two places.** Read every decision on that project, whatever its date. Then search all decisions and notes for the topic's own words, because some aren't linked to the project. Never read the whole history.
2. **Sort what you find.**
   - **Answered.** Don't ask. Use the answer.
   - **Partly answered.** Ask only the part that's left, and say what's already decided.
   - **Nothing found.** It's a real question, so ask it.
   - **Unclear, or two answers disagree.** Ask once, and quote the earlier answer.
3. **Write a check note** at the end of the question, with the real time: `Checked 2027-01-08 14:10: garden plan decisions, and "raised beds" in decisions and notes. Nothing settles it.`

**Keep the question on its list item,** in Waits for, with its check note. The briefing is rewritten every run, so a question that's only there gets lost. If the item is being worked on or closed, give the question its own item, because Waits for gets overwritten or cleared.

**No check note?** Write `Not checked yet` on it. It stays on the list and still counts, but nobody asks it, in a chat or the inbox, until it's been checked. Never drop it for that.

**Check again only when something's new.** That's when the project has a decision or note newer than the check note, or a newer one anywhere uses the topic's words. Dates often have no time, so the same day counts as newer.

**An answer closes the question everywhere,** in the same conversation. Take it off the list item, the briefing, the inbox and the page it came from.

## Checking a recommendation

Whoever writes a recommendation checks it before {{NAME}} hears it, reports included.

1. **Open the real thing.** Look at the file, page or rule it would change. Don't go by a summary or by memory.
2. **Look for an earlier answer,** the same way as for a question.
3. **Drop it** if it's already covered, already settled with nothing new, or asks for nothing.
4. **Write it with three facts:** what exists today, what would change and what {{NAME}} would notice.
5. **Add a check note,** as for a question.

**No check note?** It's held, and nobody raises it until it's been checked.

## Changing something already approved

**Whoever hears the change** does this, in order:

1. Read the item. If it's been filed as done, move it back to the list.
2. Set Changed to Yes. If it's in Needs review, Done or Dropped, or they're still talking it through, set it to Discussing in the same write, before taking the details. A dropped call then can't approve half a change.
3. Add the change at the top of Feedback, numbered and dated: `CHANGE 2, 2027-01-08 14:10: make it one page`.
4. Read the item back, and go by its status now.
   - **It hadn't been handed over.** Say it'll be worked in.
   - **It had.** Say "That round had already finished, so your change is the next one."
5. Once they've finished giving the change, set it to Approved, waiting on {{ASSISTANT}}, unless it's still In progress.

**Whoever works on the item** does this before each main step and before handing over.

1. **Stop unless it's still yours.** It has to be In progress with your own start time in Waits for. Otherwise keep the draft and leave the item alone. It's been dropped, held, reopened or taken by another run.
2. Find every CHANGE in Feedback that has no line in Changes, or whose line still says "next round". If Changed is Yes and you find none, someone was cut off. Set it to Discussing, waiting on {{NAME}} by voice, and stop.
3. Work the change in, and add a line to Changes: `CHANGE 2, picked up 2027-01-08 15:05: worked in, cut to one page`.
4. Read Feedback again. Clear Changed only when every CHANGE has a line and none says "next round".

**Right after handing over, look for changes once more.** If one landed, write "next round" on its line and leave Changed at Yes. Set the item to Approved, waiting on {{ASSISTANT}}, and tell {{NAME}} the round had already finished. The next run works it in and updates the line.

## Writing safely

- **Change one item at a time.** Read it just before you write, and touch only its own fields.
- **Read it back** before saying it's done.
- **The list wins.** If an inbox, a briefing or a to-do app disagrees with it, fix the other one.
