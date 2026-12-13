# Served-model receipts

Date: 2026-12-13 · From radar: 2026-W50

- **Who has this problem:** anyone whose eval scores or cost figures outlive the model name they were measured on, including Persona's switch receipts and my German benchmark.
- **What they use now:** a model string in config and a score next to it. The harness and its version usually aren't written down.
- **Why that's bad:** from 15 Dec, [`gemini-4-argon` requests route to Gemini 4 Carbon](https://aistudio.google.com/docs/whats-new-gemini-4-argon) at Carbon rates, and Argon tops the [German Language LLM Index](https://dach.peerbench.ai/). [HarnessTax](https://arxiv.org/abs/2612.05657) shows the same model costs very differently per harness (Claude Code 2.1× Pi on Terminal-Bench 4.0 with no detectable success gap). A receipt that names only the requested model can be wrong on both score and cost without anything failing.
- **Could I ship a proof in two weeks?** Yes. The checks runner already writes JSON receipts. It needs fields for requested model, served model as the API reports it, harness and version, run date and cost per accepted result, plus a check that flags a receipt when served differs from requested.
- **Score:** pain [3] × reach [4] × fit [5] = 60. My estimate, not measured.
- **Change to the plan:** Persona re-runs a task's checks when the served model changes, and asks me before trusting the old receipt. Benchmark rows carry requested and served model.
