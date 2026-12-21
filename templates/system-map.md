# System map

> Every scheduled job, what it does, when it runs and where its rules live. Every session reads this second, after the [Working Agreement]({{link:Working Agreement}}). Whenever a job, schedule or rule location changes, the worker updates this page in the same run.

| Job | What it does | When it runs | Where its rules live | What it sends | Its log |
| --- | --- | --- | --- | --- | --- |
| Worker | Works the Approved queue, runs the reviewer, syncs, writes the Briefing | Hourly, as a Claude Code scheduled task | The Working Agreement | Nothing | The Briefing and Briefing archive |
| Project manager | A fresh agent the worker starts every run: gives everything waiting on {{NAME}} one home and writes the Waiting count line; steps back weekly | Hourly, plus a weekly pass on the first run after Monday 6 AM | The project manager skill, then the Working Agreement | Nothing | The count line at the top of the Briefing's check-in topics |
| Monthly review | Looks at outcomes and suggests up to three improvements | The worker's first run on the 1st | The Working Agreement, section 8 | Nothing | A page in Artifacts |

<!-- module:jobs -->
