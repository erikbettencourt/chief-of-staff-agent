# Journal module

A place for journal entries and brain dumps. Claude listens without interrupting, then saves the raw words with a short cleaned-up version.

## What it needs from the core

- The chief of staff skill.
- The list, for the rare entry that asks for a task.

## What it creates

A Journal store beside the others. In files it's a `journal/` folder with one file per entry, and in Sheets it's a tab.

| Field | Type | Options or notes |
| --- | --- | --- |
| Title | Title | A few words, or the date |
| Date | Date | |
| Status | Select | New, Read |
| Capture type | Select | Voice, Chat, Written |

The page body holds two parts: the raw words, then a short cleaned-up entry.

## Rules it adds

Slot `module:calls`:

```
- **Journaling.** When {{NAME}} says it's a journal entry or starts a brain dump, listen without interrupting, then save it in the Journal: Status New, the date, the Capture type, the raw words and a short cleaned-up entry. No tasks come from it unless {{NAME}} says something in it should become a task.
```

Add the Journal to Where things are in the Working Agreement.

## What the person does

Nothing. Start a journal entry by saying "journal entry" or "brain dump".

## How Claude checks it works

Create one Journal page titled "Setup test", read it back, then delete it.
