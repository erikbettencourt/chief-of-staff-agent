# Test it yourself

These are the parts we couldn't test. Each takes a few minutes with made-up items. If you use GitHub, [tell us what you find](https://github.com/erikbettencourt/chief-of-staff-agent/issues), and leave personal details out.

**The Notion loop on a free workspace**

1. Set up the recommended way, in a new free workspace with only you in it.
2. Write down the block count from Notion's Settings.
3. Do both halves of the write test.
4. Check the block count again. It should be the same, because rows are reused.
5. Check it again after a week and a month.

**Google Sheets on a schedule**

1. Add ten made-up items, with three waiting on you.
2. Ask "what's waiting on me?" and check it finds three. Note how long it took, and whether it read the whole sheet.
3. Ask it to change one item, then check that only that row changed.
4. Do the scheduled half of the write test with your computer off.

**ChatGPT**

1. Do both halves of the write test.
2. Note whether the scheduled run paused for approval, and which plan you're on.

**Reminders on an iPhone**

1. In a chat on your phone, say "add what's waiting on me to Reminders, with the ID at the end".
2. Open Reminders and check they're there.
3. Say it again. You shouldn't get duplicates.

**Changes that arrive at bad moments**

1. Approve a made-up item with three steps and press Run now.
2. While it runs, say in a chat, "change item 014, make it one page".
3. When it's finished, say "change item 014 again, add a title".
4. Both changes should have a line in Changes, and Changed should end up empty.
