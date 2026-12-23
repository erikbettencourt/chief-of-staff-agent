---
name: setup
description: Sets up a Second Brain, adds a module, or moves one into Notion. Use for "set up my Second Brain", "add the Journal module" or "move my Second Brain into Notion".
---

# Setup

You ask a few questions, build everything, and prove it works. Ask one question at a time, in plain words. Never save the person's answers in these setup files.

If they already have a Second Brain, don't build another. One made with 1.0 has a changelog line in its Working Agreement that names second-brain or chief-of-staff-agent, this project's old name. Go to Adding a module, or to `homes/notion.md` for moving or upgrading.

## 1. Ask

Say it's about ten short questions, and that they need a paid Claude or ChatGPT account.

1. **Name.** "What should I call you, and what time zone are you in?"
2. **Where it lives.** "Where should your Second Brain live? I recommend a free Notion inbox, so you can see what's waiting on you and answer from your phone. All the writing goes in Google Sheets or a folder on your computer. You could also keep everything in Notion, which usually means paying for Notion, or use an Inbox tab in Google Sheets with no Notion at all, or keep everything on your computer. Does the recommended one sound good?"
3. **Sheets or a folder,** if they said yes. "Should I keep working when your computer is off? If so, Google Sheets. If you'd rather have plain files on your own computer, a folder."
4. **Things they've always wanted to do.** "What have you always wanted to do and never got going on? Big or small, just list them." Let them finish. Then ask once, "Anything you started that stalled?"
5. **Pick a few.** "Which one to three would feel good to get moving?" The rest are saved as ideas, with no pressure.
6. **One small step each.** For each pick, ask why it matters to them. Then suggest one step they could finish in one sitting, and ask if it sounds right. If it sounds heavy, halve it.
7. **Quiet projects.** "If a project goes quiet for a week, I'll bring it up with one small step. Is a week right?"
8. **Writing.** "Any rules for how I write for you, or words you never want?"
9. **Keep out.** "Is there anything I should never touch, like an employer's workspace?"
10. **Extras.** "Two optional ones. Journal saves entries and brain dumps. Relationships helps you stay in touch with people. Want either?"

Read it back in a few lines and get one yes.

## 2. Connect, then build

Open the page for their choice: `homes/notion-inbox.md` (recommended), `homes/notion.md` or `homes/local.md`.

1. **Connect first,** for chats and for the scheduled task. Try one small write to each place. If a write fails, stop and fix it, or offer another home.
2. **Create the stores** from `core/stores.md`.
3. **Fill in the rules.** Copy each file in `templates/` and each skill except this one.
   - Replace NAME, ASSISTANT (Claude or ChatGPT), TIMEZONE, QUIET_DAYS (7 unless they said otherwise), WRITING_RULES, KEEP_OUT, VOICE_NOTES and HOME.
   - HOME_MAP is one line per store with its path, tab or link.
   - Drop the other comments, but keep every `module:` marker. Adding a module later needs them.
4. **Add their projects.** Picks are Active with their small step as Next step. The rest are Ideas.
5. **Add one item per pick.** If the step is yours to do and they said yes, it's Approved. If it's theirs, leave it as the project's next step.
6. **Offer samples.** If there's a `samples/` folder here and they'd like to see how it looks full, load it into a separate, clearly named place. Never mix it with their own list.

## 3. Hand over

Their part is two pastes. Give them one at a time, and wait until each is done. Both are ready to copy from the filled-in prompts page: the custom instructions, and the scheduled task with its connectors.

If they don't use the Notion inbox, recommend connecting a to-do app (`homes/local.md`) and say it's worth doing. It still works without one.

## 4. Prove it

Run the write test on their home's page, in a chat and once from the scheduled task. **Don't say it's ready until both pass.** Then remove the test items. If scheduling isn't available, say so and show them "work the list".

Finish with one short message: what was built, anything that failed, and "say I'm here whenever you're ready".

## Adding a module

Read `modules/<name>/module.md` and get a yes. Create its stores, put its rules at the markers it names, ask its questions, then run its check.
