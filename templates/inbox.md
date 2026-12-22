# The inbox

The inbox shows what's waiting on {{NAME}} and nothing else. The [list](list.md) is always the real record. Asking "what's waiting on me?" in a chat is answered from the list, so it gives the same answer.

If the list itself lives in Notion, skip this page. The Waiting on {{NAME}} view is the inbox.

## Fields

| Field | What goes in it |
| --- | --- |
| What I need | One short line naming the project and what's needed |
| Ref | The item's ID. Empty means the row is free. |
| Where | On screen or By voice |
| Details | Enough to answer without looking anything up: the options, why it matters, a suggestion |
| Open | The link to look at |
| Since | The date it started waiting |
| Answer | {{NAME}} picks one: Approve, Send back, Answered, Not now or Drop |
| Comment | {{NAME}}'s words |

One extra row has the Ref "run". Its first line says when {{ASSISTANT}} last ran and how many things are waiting. An old time there means the schedule has stopped.

## Every run, first thing: collect answers

For each row with an Answer, find the list item with the same ID. Save their words on it first, then change it.

| Answer | On the list |
| --- | --- |
| Approve, on a Suggested item | Approved, waiting on {{ASSISTANT}} |
| Approve, on Needs review | Done |
| Send back, with a comment | The comment goes at the top of Feedback, dated. Approved, waiting on {{ASSISTANT}}. |
| Send back, no comment | Discussing. Ask at the next chat what should change. |
| Answered, or Approve on anything else | The comment goes in Feedback. If it settles what the item was waiting for, set it to Approved, waiting on {{ASSISTANT}}. |
| Not now | Status stays. Waiting on is Held. Look again in a week, or on the date in the comment. |
| Drop | Dropped |

- **Only Answer and Comment count,** and only {{NAME}} fills them in. That's their yes.
- **A comment with no Answer isn't finished.** Leave the row alone and raise it at the next chat.
- **A Discussing item can't be approved here.** Save the answer and comment to its Notes, leave it Discussing and finish it in a chat. Only Drop applies.
- **If the item is no longer waiting on {{NAME}},** don't apply the answer. Add it to Feedback and raise it at the next chat.

Read the list item back. Then read the row once more, and if it hasn't changed, clear it by emptying every field. If it has changed, collect it again.

## Every run, last thing: fill the inbox

1. Work out what's waiting on {{NAME}} from the list. Skip anything in the inbox already.
2. Clear rows whose item no longer waits on them, unless the row has an answer or a comment. Rewrite any row whose question has changed.
3. Write each new thing into a free row. Never reuse a row cleared in this same run, because {{NAME}} may still have it open on their phone. Add a row only if none are free.
4. Update the "run" row.

**Reuse rows, never delete and re-add them.** A free Notion workspace counts every block ever made, and deleting doesn't give any back. Never write in a row's page body, for the same reason.
