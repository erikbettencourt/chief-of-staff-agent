# Plans and limits

Checked on December 22, 2026. Plans change, so check again before you rely on this.

## The one thing you pay for

You need a paid Claude or ChatGPT account. A free Notion workspace and a free Google account are enough for the recommended setup.

| Account | Is it enough? | Source |
| --- | --- | --- |
| Claude Pro, Max, Ultra, Team or Enterprise | Yes. Scheduled tasks are on all paid plans, and hourly is one of the choices. | [Claude docs](https://claude.com/docs/cowork/scheduled-tasks), read in full |
| ChatGPT Plus or above | It should be. Tasks can run up to once an hour on an eligible paid plan, but a run may pause for your approval before changing anything. | [OpenAI help](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), search excerpt only |
| ChatGPT Go | Not confirmed for hourly runs | Same |
| Free plans | No | |

**Runs use your plan's allowance.** Claude counts them like any other chat. We haven't measured what a month of hourly runs uses on the smallest plan, so start hourly and slow down if you hit your limit.

## Notion's free plan

A one-person free workspace made on or after November 23, 2026 can create 5,000 blocks. With two or more members it's 1,000. Deleting blocks doesn't give any back, and blocks made through a connection count too. This comes from excerpts of Notion's [developer docs](https://developers.notion.com/reference/workspace-block-limits) and [help page](https://www.notion.com/help/understanding-block-usage), because we couldn't open the full pages.

**The sources disagree.** Other excerpts say a one-person free workspace has no block limit. We plan for 5,000, so the inbox works either way.

A block is a paragraph, a list line, a page or a database. We assume a table row is one block, since each row is a page, and that filling in its fields adds none.

**This is arithmetic, not a measured month.**

| Setup | Blocks to build | Blocks a month | How long 5,000 lasts |
| --- | --- | --- | --- |
| Notion inbox, rows reused | About 23 (a page, a database and 21 rows) | About 0 | It shouldn't run out |
| Notion inbox, a new row each time | About 23 | 300, at 10 a day | About 16 months |
| Everything in Notion | About 290 (mostly the rules) | About 6,000 | Under a month |

The everything in Notion row assumes 60 items a month, 60 finished pieces of 30 blocks, 30 conversations of 15 blocks, and a 5-block briefing rewritten 720 times. The briefing is more than half of that. Updating it in place could bring the total to about 2,400 a month, or roughly two months.

**Lookups have limits too.** Some kinds of Notion search are limited on lower plans, but reading a saved view has no plan limit of its own, according to the Notion connector's own notes. The inbox only ever reads one view.

You can check your real number in Notion under Settings, on the plan page.
