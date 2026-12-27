# Approval with understanding

Date: 2026-12-27 · From radar: 2026-W52

- **Who has this problem:** anyone who signs off on an agent's work after reading its summary. In Persona, that's the person approving a switch to a cheaper model.
- **What they use now:** the agent's final answer and an approve button, or a second model that approves for them.
- **Why that's bad:** Codex disclosed just under half of its design decisions in its final answer and 60% of the most important ones. Researchers who attempted a question about those picked the right answer 51% of the time, against 33% for guessing ([OpenAI](https://openai.com/index/human-oversight-of-ai-research)). Handing the job to a model has its own holes: 85% of 861 planted attacks got past both blocking classifiers ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)), and checking only the highest-risk scores can miss a whole type of violation ([Audit Starvation](https://arxiv.org/abs/2612.41276)).
- **Could I ship a proof in two weeks?** Yes. Persona's receipt lists each decision from the actions log, marked "in the report" or "left out". Before approving, the person answers one question generated from the log, such as which check the cheaper model failed. A wrong answer opens that log entry instead of recording the approval.
- **Score:** pain [4] × reach [4] × fit [5] = 80. My estimate, not measured.
- **Builds on:** [`2026-12-20-report-matches-actions.md`](2026-12-20-report-matches-actions.md), which compares the report with the log. This one checks that the person took it in.
- **What would prove me wrong:** people answer the question correctly just as often without the decision list.
