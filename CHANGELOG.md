# Changelog

## [1.1.1] - 2026-12-03

- Added bilingual GitHub documentation (`README.md` in English and `README.zh-CN.md` in Simplified Chinese) with step-by-step Antigravity installation guides.
- Added MIT `LICENSE` and public manifest metadata (`author`, `homepage`, `repository`) in `plugin.json`.
- Removed local machine paths and internal session identifiers for clean public open-source distribution.

## [1.1.0] - 2026-12-03

Based on a full transcript and subagent token audit of real-world omics manuscript restructuring (337 model calls, 68.9M total input / 4.14M uncached input / 850k output tokens, 4 large cache misses, and quota 429 retries), refactored `research-orchestrator` for **65%–80% lower token & quota consumption** without compromising citation/numeric integrity.

### Changed
- **Tiered Task Routing (`Lite` / `Standard` / `Deep`)**: Replaced the mandatory one-size-fits-all 6-phase heavy pipeline in `rules/AGENTS.md` and `agents/research-orchestrator.md` with tiered routing defaulting to the lightest sufficient path (`Lite` and `Standard`).
- **Light Recommended Model Tiering**:
  - Kept `research-orchestrator` and `academic-writer` on `model: inherit`.
  - Moved `data-analyst` and `research-auditor` from `inherit` to `flash` (alongside `lit-searcher` and `workspace-finder`), while allowing per-call `Model="inherit"` overrides for complex statistical designs or explicit Deep audits.
- **Audit Policy A (`Quick Audit` + Script Diff Re-Check)**:
  - `Lite` tasks rely on deterministic Python/R verification scripts without spawning `research-auditor`.
  - `Standard` multi-stage tasks run at most 1 round of `flash` Quick Audit (`CRITICAL` defects only), with post-fix confirmation via deterministic script rather than launching a fresh from-scratch Cycle 2 full re-audit.
  - Full red-team `research-auditor` (`Model="inherit"`, up to 2 cycles) is reserved for explicit `Deep` / submission-grade requests.
- **Orchestrator Context Hygiene & Anti-Cache-Thrash**:
  - Prohibited the orchestrator from duplicating `workspace-finder` / `data-analyst` file/table reads while waiting for subagents.
  - Prohibited redundant re-reading of PNG figures already visually inspected by `data-analyst`.
  - Enforced per-phase fresh subagents (splitting table computation, plotting, and major revisions into separate clean contexts instead of ballooning a single subagent past 500k tokens via `send_message`).
  - Added compact disk-handoff discipline (<= 250-word subagent summaries) and a `429 RESOURCE_EXHAUSTED` / `404` retry circuit breaker.
- **Specialist Efficiency Upgrades**:
  - `lit-searcher`: Removed any paper-count or `search_web` cap (uncapped thorough search when requested), added on-demand launch gating and immediate sandbox outbound-network fallback (stop retrying failing `uv` network scripts).
  - `workspace-finder`: Consolidated workspace probes to <= 3 read-only commands and <= 120-line inventories.
  - `data-analyst`: Added `Draft Mode` (reuse upstream tables, skip unrequested giant workbooks) vs `Submission Mode` and single-phase scoping.
  - `academic-writer`: Consolidated formatting/citation parity checks into a single Python script pass and restricted output to requested deliverables.

## [1.0.0] - 2026-12-02

- Initial release of `research-orchestrator` global plugin for environmental science, microbiology, and natural science experiments:
  - 6 custom agents (`research-orchestrator`, `lit-searcher`, `workspace-finder`, `data-analyst`, `research-auditor`, `academic-writer`)
  - 4 progressive skills (`research-workflow`, `data-viz-standards`, `audit-checklist`, `paper-writing`)
  - Shared Research Blackboard rules (`rules/AGENTS.md`) and integration with official `scientific-literature` plugin.
