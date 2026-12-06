# Re-test before a switch

Date: 2026-12-06 · From radar: 2026-W49

- **Who has this problem:** anyone who changes a prompt, harness or model because an eval said it was better, including Persona's cheaper-model switches.
- **What they use now:** one eval run on the same tasks the change was picked on, then ship.
- **Why that's bad:** in [Agent Management Science](https://agent-sciences.org/blog/ams/), only 33 of 150 optimiser winners on τ²-Bench (22%) kept a one-standard-error lead on re-test. [Databricks](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard) showed a 10-point first-attempt lead turning into a 5-point deficit by attempt five. [Strands](https://strandsagents.com/blog/introducing-harness-optimization-strands-evals/) shows the fix: pick on validation, report a paired held-out difference with an interval, return a diff to approve.
- **Could I ship a proof in two weeks?** Yes. The checks runner already writes receipts. It needs a held-out split, a paired difference with an interval, and a rule that Persona only asks me to approve when the interval's lower bound is above zero.
- **Score:** pain [4] × reach [4] × fit [5] = 80. My estimate, not measured.
- **Change to the plan:** Persona's switch receipt shows the held-out paired gain with its interval, the token ratio and the diff. The German benchmark lists attempts and runs next to every score.
