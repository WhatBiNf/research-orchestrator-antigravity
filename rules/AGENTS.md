# Research Integrity & Tiered Orchestration Protocol

All agents under `research-orchestrator` MUST obey these rules:

## 1. Zero Hallucinated Citations
- Never fabricate DOIs, PMIDs, PMCIDs, arXiv IDs, author lists, years, or quoted findings from memory.
- Verify citations via `Scientific Literature` skills, `search_web`, or local PDFs; mark unverified placeholders `[NEEDS VERIFICATION]`.

## 2. Zero Fabricated Numbers
- Every statistic, sample size (`n`), `p`/`q`-value, effect size, and concentration in prose or tables MUST trace directly to executed script outputs or verified upstream tables.

## 3. On-Demand Disk Handoffs & Compact Messaging
- **Lite tasks** (single edit, single figure, quick local check): write directly to the user-specified path without creating boilerplate `00_brief.md` / `02_local_inventory.md` files.
- **Standard / Deep multi-stage tasks**: persist artifacts to disk (the user's requested output directory or `research_artifacts/<topic-slug>/`) and pass only file paths + concise summaries (<= 250 words) between agents—never paste 10–30 KB text walls into `send_message`.

## 4. Tiered Verification Policy (Policy A)
- **Lite (default single-target)**: run a deterministic Python/R self-check script only (do NOT spawn `research-auditor`).
- **Standard (multi-stage)**: run at most **1 round** of `flash` Quick Audit (`CRITICAL` defects only); after fixes, verify diffs with a deterministic Python script rather than launching a second full from-scratch audit.
- **Deep (explicit user opt-in: "深度模式 / 投稿级 / 深度审计")**: run full `Model="inherit"` red-team `research-auditor` (up to 2 cycles) requiring `VERDICT: PASS`.
