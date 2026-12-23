---
name: setup
description: Sets up a Second Brain, updates one, adds a module, or moves one into Notion. Use for "set up my Second Brain", "update my Second Brain", "add the Journal module" or "move my Second Brain into Notion".
---

# Setup

You ask a few questions, build everything, and prove it works. Ask one question at a time, in plain words. Never save the person's answers in these setup files.

If they already have a Second Brain, don't build another. One made with 1.0 has a changelog line in its Working Agreement that names second-brain or chief-of-staff-agent, this project's old name. Go to Updating or Adding a module, or to `homes/notion.md` for moving or upgrading from 1.0.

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
3. **Fill in My rules** from `templates/my-rules.md`. Every answer about how they like things goes here, not in a shared page. Keep the samples as they are.
   - ASSISTANT is Claude or ChatGPT. QUIET_DAYS is 7 unless they said otherwise.
   - HOME_MAP is one line per store with its path, tab or link.
4. **Copy the shared rules.** That's every other file in `templates/` and each skill except this one.
   - Fill in names and links from My rules. VERSION is the first `##` heading in `CHANGELOG.md`.
   - Drop the other comments, but keep every `module:` marker. Adding a module later needs them.
5. **Add their projects.** Picks are Active with their small step as Next step. The rest are Ideas.
6. **Add one item per pick.** If the step is yours to do and they said yes, it's Approved. If it's theirs, leave it as the project's next step.
7. **Offer sample projects.** If there's a `samples/` folder here and they'd like to see how it looks full, load it into a separate, clearly named place. Never mix it with their own list.

## 3. Hand over

Their part is two pastes. Give them one at a time, and wait until each is done. Both are ready to copy from the filled-in prompts page: the custom instructions, and the scheduled task with its connectors.

If they don't use the Notion inbox, recommend connecting a to-do app (`homes/local.md`) and say it's worth doing. It still works without one.

## 4. Prove it

Run the write test on their home's page, in a chat and once from the scheduled task. **Don't say it's ready until both pass.** Then remove the test items. If scheduling isn't available, say so and show them "work the list".

Finish with one short message: that it's ready, anything that failed, that they can add a rule of their own just by saying it, and "say I'm here whenever you're ready".

## Updating

An update replaces the shared rules and nothing else. My rules, the list and everything they've made stay as they are.

1. **Check the version.** Compare "Shared rules from" in their Working Agreement with the first `##` heading in the new `CHANGELOG.md`. If it's the same release, say so and stop. No such line means 2.0. Unreleased files can always be compared.
2. **Make My rules if there isn't one.** Setups from 2.0 don't have it. Fill it in from their old pages: their answers, any rules they added, Where things are, Project rules, and the voice notes and lines in the copy pass. Read it back and get a yes.
3. **Compare before you write.** Read each shared page they have beside the new one, rule by rule.
4. **Show what would go first.** Quote every rule that's on their pages and not in the new ones, even small ones. Skip filled-in answers, because step 7 puts them back. Compare an installed module's rules with its new `module.md`. If one only moved, say where. If the changelog doesn't mention it, say they may have added it themselves. Then sum up what's changed and new, and name any new or changed rule that disagrees with one of theirs. Theirs still wins, safety rules included, with no extra check.
5. **Ask which they want to keep,** then whether to go ahead. Change nothing without a yes.
6. **Stop the schedule and save a dated copy** of My rules and the shared rules, outside the places a run reads.
7. **Add the rules they're keeping** to My rules, like any rule they state. Then replace the shared rules with the new ones, filled in from My rules. Put each installed module's rules back at its markers. Remove shared pages the release no longer has. Leave the briefing alone. In a folder, make `AGENTS.md` match `core/stores.md`. If the changelog adds a field to a store, add it empty.
8. **Check it.** My rules has to match its copy word for word, apart from rules they just chose to keep. No double braces are left.
9. **Hand over.** If the two pasted blocks changed, give them the new ones, one at a time. Turn the schedule back on, and say in a sentence that it's done.

## Adding a module

Read `modules/<name>/module.md` and get a yes. Create its stores, put its rules at the markers it names, add it to Modules and Where things are in My rules, ask its questions, then run its check.
