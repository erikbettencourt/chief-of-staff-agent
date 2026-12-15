# System map

> Every scheduled job, what it does, when it runs and where its rules live. Every session reads this second, after the [Working Agreement]({{link:Working Agreement}}). Whenever a job, schedule or rule location changes, the worker updates this page in the same run.

| Job | What it does | When it runs | Where its rules live | What it sends | Its log |
| --- | --- | --- | --- | --- | --- |
| Worker | Works the Approved queue, runs the project manager and reviewer, syncs, writes the Briefing | Hourly, as a Claude Code scheduled task | The Working Agreement | Nothing | The Briefing and Briefing archive |

<!-- module:jobs -->
