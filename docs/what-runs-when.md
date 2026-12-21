# What runs when

Everything in the system that runs without you, in plain words. Times are in your own time zone.

## Every hour

- **The worker.** A Claude Code scheduled task. It does every piece of work you've approved, oldest first, and saves each result for your review.
- **The reviewer.** Started by the worker for each finished piece, as a fresh agent that didn't do the work. It checks the piece against your rules and sends it back up to three times before you see it.
- **The project manager.** Started by the worker every run, as a fresh agent. It makes sure everything waiting on you has exactly one home: your Inbox if you need to look at a screen, the next check-in if it can be talked through, or held on its project until you can act on it. It closes anything already settled and writes one count line at the top of the Briefing's check-in topics, so you can see at a glance that it ran.
- **The Briefing.** Rewritten at the end of every worker run: what moved, what needs you and what to talk through next.

## Once a week

- **The project manager steps back,** on the first run after Monday 6 AM. It flags projects that have gone quiet for two weeks, looks for feedback you've had to give twice, and brings at most two suggestions to your next check-in.

## Once a month

- **The monthly review,** on the 1st. It looks at what finished, how long reviews waited and what got stuck, and suggests up to three improvements.

## Only when you're there

- **The chief of staff.** Your calls, chats and check-ins, in a Claude Project. At the start of every check-in it checks the project manager's work, says any gap in one sentence, then takes things one at a time. It never acts on its own between conversations.

## Your own jobs

Anything else you schedule, like a weekly email or a research job, is listed on your System map with when it runs, where its rules live and what it sends you.
