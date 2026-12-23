# Everything on your computer

For someone who doesn't want Notion or Google at all. The list and the inbox are both files in one folder.

**What it costs.** You need a paid Claude or ChatGPT account, and nothing else.

**What you give up.** There's nothing to look at on your phone, and runs only happen while the computer is awake with the desktop app open. We recommend adding a to-do app (below).

1. Make a folder called Second Brain and give the desktop app access to it.
2. Build the files in [core/stores.md](../core/stores.md), including `inbox.md`. Their own rules go in `my-rules.md`, and the shared ones go in `rules/`.
3. Add the schedule as in [notion-inbox.md](notion-inbox.md), and pick the folder.
4. Run the write test there, answering in `inbox.md`.
5. Back the folder up. It's the only copy.

## The inbox file

Same fields and rules as [templates/inbox.md](../templates/inbox.md). Each thing is a heading with its fields below it. Type your answer after `Answer:` and save. A run always collects your answers before it rewrites the file, so there are no rows to reuse.

```
# Inbox

## run Last run 2027-01-08 14:00. 1 waiting.

## 014 Garden plan: check the welcome text
- Where: On screen
- Details: One version, 60 words. I'd keep the first line.
- Open: work/014 welcome text.md
- Handed over: 2027-01-08 13:40
- Answer:
- Comment:
```

**Rather use Google Sheets without Notion?** Set up Sheets as in [notion-inbox.md](notion-inbox.md) and add a tab called Inbox with the same fields. Their own rules go in the My rules tab. You answer in the sheet, and runs work with your computer off.

## Connect a to-do app

This is optional, and we highly recommend it if you don't use the Notion inbox. Your list stays the real one, and the app only gets a copy of what's waiting on you.

- **An app with a connector.** Connect it in your assistant's settings. Say "also put what's waiting on me in my to-do app, with the ID at the end of each one. When I tick one off, ask me what I decided." A tick alone never counts as a yes.
- **Reminders on an iPhone.** Anthropic says the Claude app on iPhone can add and edit reminders. A scheduled run doesn't have your phone, so ask for it in a chat there: "add what's waiting on me to Reminders".

**We haven't tested any to-do app yet.** Try it with one made-up item first.
