# Free Notion inbox, writing somewhere else

This is the recommended setup. You see what's waiting on you in Notion, on your phone or computer, and answer there. All the writing stays in Google Sheets or in a folder on your computer.

**What it costs.** You need a paid Claude or ChatGPT account. The Notion workspace and the Google account can both be free.

## Sheets or a folder?

| | Google Sheets | A folder on your computer |
| --- | --- | --- |
| Runs on a schedule | With your computer off | Only while it's awake and the desktop app is open |
| Chats from your phone | Yes | No, but you can still answer in the inbox |
| Finished work | Links that open anywhere | Files on that computer |

Pick Sheets if you want it working while you're away. Pick a folder if you want plain files you own and mostly work at one computer.

## Connect everything

Do this before building, because each scheduled run needs the same connections as your chats.

1. **Notion.** Make a free workspace with only you in it. A second member lowers how much you can add.
2. **Connect Notion.** In Claude, go to [Connectors](https://claude.ai/customize/connectors). In ChatGPT, look for connected apps in Settings. Choose Notion, pick your new workspace and approve access.
3. **Connect the writing.**
   - **Sheets.** Connect Google Sheets and Google Drive the same way. In Claude these are two separate connectors, and Drive alone can't change a sheet.
   - **A folder.** Open the desktop app and give your assistant the Second Brain folder.
4. **Let it write without asking.** For each connector, look at its tool permissions. A tool set to always ask will stall a run when you're away.

## Build

1. Create the stores in your Sheet or folder ([core/stores.md](../core/stores.md)). Your own rules go there too, in a My rules tab or `my-rules.md`, not in Notion.
2. In Notion, make one page called Second Brain inbox. In it, make one database called Inbox with the fields in [templates/inbox.md](../templates/inbox.md). Where and Answer are selects, Open is a URL, and the rest is text.
3. Add 20 empty rows, plus the "run" row. Leave every row's page body empty.
4. Make a view called Waiting on me that hides rows with an empty Ref, sorted by Handed over.

## Add the schedule

- **Claude.** Go to [claude.ai/scheduled-task](https://claude.ai/scheduled-task), choose New task, then Set up manually. Paste the second prompt, set it to hourly, and choose Auto for approvals. For Sheets, leave the folder empty. For a folder, pick it, and keep the computer awake with the app open. Then check that the task can use Notion, and Google Sheets and Drive if you use them.
- **ChatGPT.** Ask it to schedule the second prompt every hour, with the same apps. It may pause a run and wait for your approval before it changes anything.

Each run uses some of your plan. If you hit your limit, run it a few times a day instead.

## The write test

Setup isn't finished until both halves pass.

**In a chat.** Add an item called Connection test, with Status Needs review, waiting on you on screen. Put it in the inbox. Open Notion on your phone, find it, pick Approve, and ask the assistant to collect answers. The item should be Done and the row empty.

**From the schedule.** Add another Connection test, set it to Approved with the note "write the time in Result, then send it to me for review", then press Run now. It should come back to your inbox. Approve it on your phone and press Run now again. The item should be Done and the row empty.

If the second half fails, the scheduled task is missing a connector or is waiting for permission.

## How an answer gets back

You pick an answer in Notion. The next run or chat reads it, changes the item on the list, reads the list back, then empties the row. The list is always the record, so nothing depends on Notion remembering it. With a folder, an answer waits until your computer is on.

## Why the rows are reused

Notion's free plan may cap how many blocks you can ever make, and deleting one doesn't give it back. So the inbox keeps its rows and refills them. See [docs/plans-and-limits.md](../docs/plans-and-limits.md).
