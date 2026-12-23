# The inbox

The inbox shows what's waiting on {{NAME}} and nothing else. The [list](list.md) is always the real record. Asking "what's waiting on me?" in a chat is answered from the list, so it gives the same answer.

If the list itself lives in Notion, skip this page. The Waiting on {{NAME}} view is the inbox.

## Fields

| Field | What goes in it |
| --- | --- |
| What I need | One short phrase, named the way the list names a task |
| Ref | The item's ID. Empty means the row is free. |
| Where | On screen or By voice |
| Details | Enough to answer without looking anything up: the options, why it matters, a suggestion. For a report, just say it's ready to read. |
| Open | The link to look at |
| Handed over | Copied from the item, so an answer can't be taken for a newer version |
| Answer | {{NAME}} picks one: Approve, Send back, Answered, Not now or Drop |
| Comment | {{NAME}}'s words |

One extra row has the Ref "run". Its What I need field says when {{ASSISTANT}} last ran and how many things are waiting. An old time there means the schedule has stopped.

## Every run, first thing: collect answers

For each row with an Answer:

1. **Find the item with the same ID and compare Handed over.** If they differ, the answer was for an earlier version. Save it in Feedback, don't act on it, clear the row and raise it at the next chat.
2. **Look for this answer in the item's Feedback.**
   - **Already there, word for word.** If the item is still waiting on {{NAME}}, the last run died before acting on it, so act now. Then clear the row.
   - **A different answer to the same handover is there.** If the item is Approved, In progress or Done, add the new one as a numbered CHANGE and set Changed to Yes. Then:
     - **Send back with a comment, or Answered,** goes on as a change to work in.
     - **Anything else** is settled now. Put the item back to the status in its Inbox line, then apply the table to the new answer: Approve is Done or Approved, Drop is Dropped, Not now is Held, Send back with no comment is Discussing. Add a line in Changes, and clear Changed if no other change is left.

     Clear the row. If the item is Dropped, first put it back to the status in its Inbox line, waiting on {{NAME}}. Then, as with any other status, treat the answer as new.
   - **Nothing there.** It's new.
3. **For a new one,** save it at the top of Feedback, then act on it: `Inbox 2027-01-08 14:10, was Needs review, Send back: make it shorter`. The time is the row's Handed over, and the status is the item's before you act.
4. **Read the item and the row again.** If the row hasn't changed, clear it by emptying every field. If it has, go back to step 2.

| Answer | On the list |
| --- | --- |
| Approve, on a Suggested item | Approved, waiting on {{ASSISTANT}} |
| Approve, on Needs review | Done |
| Send back, with a comment | Approved, waiting on {{ASSISTANT}}. |
| Send back, no comment | Discussing. Ask at the next chat what should change. |
| Answered, or Approve on anything else | If it settles what the item was waiting for, set it to Approved, waiting on {{ASSISTANT}}. |
| Not now | Status stays. Waiting on is Held. Look again in a week, or on the date in the comment. |
| Drop | Dropped |

- **Only Answer and Comment count,** and only {{NAME}} fills them in. That's their yes.
- **A comment with no Answer isn't finished.** Leave the row alone and raise it at the next chat.
- **A Discussing item can't be approved here.** Leave it Discussing and finish it in a chat. Only Drop applies.
- **An answer on a row with no Ref** came too late to match. Clear it and mention it at the next chat.

**When a chat changes an item that has a row,** collect any answer in it, then clear the row right away.

## Every run, last thing: fill the inbox

1. Clear rows whose item no longer waits on them or has been handed over again, unless the row has an answer or a comment.
2. Work out what's waiting on {{NAME}} from the list. Skip anything already there with the same Handed over.
3. Write each new thing into a completely empty row. Never reuse a row cleared in this same run, because {{NAME}} may still have it open on their phone. Add a row only if none are free. Go one project at a time, in the order things need doing.
4. Update the "run" row.

**Reuse rows, never delete and re-add them.** A free Notion workspace may cap how many blocks you can ever make, and deleting doesn't give any back. Never write in a row's page body, for the same reason.
