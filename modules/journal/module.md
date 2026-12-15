# Journal module

A place for journal entries and brain dumps. Claude listens without interrupting, then saves the raw words with a short cleaned-up version.

## What it needs from the core

- Calls and chats (Working Agreement section 2).
- The Queue, for the rare entry that asks for a task.

## What it creates

A Journal database at the top level of the home page.

| Field | Type | Options or notes |
| --- | --- | --- |
| Title | Title | A few words, or the date |
| Date | Date | |
| Status | Select | New, Read |
| Capture type | Select | Voice, Chat, Written |

The page body holds two parts: the raw words, then a short cleaned-up entry.

Also add Journal as a Source option on the Queue.

## Rules it adds

Slot `module:journal` (Working Agreement section 2):

```
- **Journaling.** When {{NAME}} says it's a journal entry or starts a brain dump, listen without interrupting, then save it as a [Journal]({{link:Journal}}) page: Status New, the date, the Capture type, the raw words and a short cleaned-up entry. No tasks come from it unless {{NAME}} says something in it should become a task.
```

Slot `module:where` (Working Agreement section 12):

```
- [Journal]({{link:Journal}}): {{NAME}}'s entries.
```

## What the person does

Nothing. Start a journal entry by saying "journal entry" or "brain dump".

## How Claude checks it works

Create one Journal page titled "Setup test", read it back, then delete it. Confirm Journal shows up as a Queue Source option.
