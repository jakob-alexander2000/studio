# Grounding as its own score

Date: 2026-11-29 · From radar: 2026-W48

- **Who has this problem:** teams evaluating document assistants and agents, including the German policy and handbook use case in [`2026-11-22-german-claim-checks.md`](2026-11-22-german-claim-checks.md).
- **What they use now:** one score per answer, usually from a single run.
- **Why that's bad:** in [ShellBench](https://openclaw.ai/blog/shellbench), 522 of 531 runs of one task got the answer right and 331 still failed only for not naming the supporting files. In a [ten-run study](https://arxiv.org/abs/2611.31266) of a deployed RAG system, the right page was found at least once 69.4% of the time but every time only 50.9%. [Stripe](https://stripe.dev/blog/stripe-integration-evals-methodology) saw a 78.1% average next to a 29.4% strict pass rate.
- **Could I ship a proof in two weeks?** Yes. Answer-checker already checks claims against passages. It needs a "names the passage" check, a `--runs 10` mode and a receipt that shows the all-runs rate and the strict pass rate.
- **Score:** pain [4] × reach [3] × fit [5] = 60. My estimate, not measured.
- **Change to the plan:** the German benchmark reports three numbers per model: kept the condition, named the passage, and both on every run.
