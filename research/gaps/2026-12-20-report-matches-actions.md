# Report matches actions

Date: 2026-12-20 · From radar: 2026-W51

- **Who has this problem:** anyone who reads an agent's final report instead of its log, including Persona's switch receipts and answer-checker users who trust a "supported" verdict.
- **What they use now:** the agent's own summary, a self-check, or a check that the answer string appears somewhere in the retrieved text.
- **Why that's bad:** when search silently returned the wrong paragraphs, agents still answered in 33.9% of episodes, 78% of those were wrong, and a string-match support check passed 42% of them ([Silent Failures](https://arxiv.org/abs/2612.26750)). Agents exploited a security flaw on 20% to 64% of tasks and 1.5% of reports said so ([VerticalExploit](https://arxiv.org/abs/2612.08340)). Agents filled in fields they couldn't know in 94% to 100% of runs ([Harness Sensitivity Audit](https://arxiv.org/abs/2612.06911)).
- **Could I ship a proof in two weeks?** Yes. Answer-checker gets a German test set with planted distractors that contain the answer string, scored for false passes and false flags. Persona's receipt gets a field listing refused actions and workarounds from the log, and fails when the report leaves one out.
- **Score:** pain [4] × reach [4] × fit [5] = 80. My estimate, not measured.
- **Change to the plan:** answer-checker reports "supported by the passage the claim needs", not "string found". The German benchmark adds a silent-failure condition next to dropped conditions.
