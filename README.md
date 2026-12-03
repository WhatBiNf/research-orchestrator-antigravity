<p align="center">
  <img src="assets/logo.svg" alt="Research Orchestrator Logo" width="110" height="110" />
</p>

<h1 align="center">Research Orchestrator for Antigravity</h1>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  A tiered, token-efficient multi-agent scientific research plugin for <strong>Google Antigravity</strong>—built for environmental science, microbiology, and experimental natural sciences (and easily adaptable to any research domain).
</p>

---

## Overview & Architecture

`research-orchestrator` packages a Principal Investigator coordinator (`research-orchestrator`) together with 5 specialized subagents, 4 progressive skills, and non-negotiable research integrity rules into a single Antigravity plugin:

- **Zero Hallucinated Citations & Numbers**: Every DOI/PMID/arXiv ID and every statistic (`n`, `p`/`q`-value, effect size) must trace to verified literature records or executed script outputs.
- **Tiered Token-Efficiency (`Lite` / `Standard` / `Deep`)**: Defaults to the lightest sufficient path so daily edits and single figures stay fast and cheap, while preserving full red-team auditing when explicitly needed for journal submission.
- **Python + R Dual-Stack Analytics & Word-Ready Writing**: Combines `vegan`/`phyloseq`/`lme4`/`ggplot2` (R) and `pandas`/`scipy`/`matplotlib` (Python) with clean, Word-paste-friendly Markdown manuscripts, Unicode chemistry/SI units, and synchronized `.bib`/`.ris` bibliographies.

```mermaid
flowchart TD
    User["Researcher (User)"] <-->|"Clarify scope & tier"| Orch["research-orchestrator (PI, inherit)"]
    Orch -->|"Lite: Single edit or plot"| Check["Deterministic Python/R Check"]
    Orch -->|"Standard / Deep: Fresh per-phase subagents"| Sub["Specialized Workers"]
    Orch -->|"Batch 5+ papers"| WF["run_workflow (Parallel JSON Schema)"]

    Sub --> S1["lit-searcher (flash, uncapped on-demand)"]
    Sub --> S2["workspace-finder (flash, read-only <=3 probes)"]
    Sub --> S3["data-analyst (flash, Python+R + PNG QA)"]
    Sub --> S5["academic-writer (inherit, Word-ready MD)"]

    S1 --> Ledger["Disk Artifacts / Shared Blackboard"]
    S2 --> Ledger
    S3 --> Ledger
    S5 --> Ledger

    Ledger -->|"Standard: 1x flash Quick Audit | Deep: inherit Red-Team"| S4["research-auditor (read-only)"]
    S4 -->|"VERDICT: PASS"| Orch
    S4 -->|"REVISE -> Script diff re-check (Standard) or Re-audit (Deep)"| Orch
```

---

## Included Components

### 1. Custom Agents (6)

| Agent | Session Scope | Default `model` | Tool Boundary & Role |
| :--- | :--- | :--- | :--- |
| **`research-orchestrator`** | `mainAgent: true` | `inherit` | Research PI: tiered routing (`Lite`/`Standard`/`Deep`), lightweight shell checks, subagent orchestration, anti-context-bloat guardrails |
| **`academic-writer`** | `main` & `subagent` | `inherit` | Word-paste-friendly Markdown IMRaD drafting, GFM three-line tables, Unicode chemistry/SI units, italicized binomials, `.bib`/`.ris`, single consolidated check |
| **`data-analyst`** | `main` & `subagent` | `flash` | Python + R statistical modeling, microbial community ecology, dual PNG + PDF/SVG export, mandatory `read_file` visual QA (`Draft` vs `Submission` mode; overridable to `inherit`) |
| **`research-auditor`** | `main` & `subagent` | `flash` | Strictly read-only auditor (`Quick Audit` for `CRITICAL` defects by default; `Full Red-Team Audit` with `Model="inherit"` on explicit Deep request) |
| **`lit-searcher`** | `main` & `subagent` | `flash` | Literature & taxonomy specialist (uncapped thorough search when requested, on-demand only, immediate `search_web` + local PDF fallback if shell network is sandbox-blocked) |
| **`workspace-finder`** | `subagent` only | `flash` | Strictly read-only local data/script/PDF indexer (`<= 3` consolidated probes, compact `<= 120`-line inventory) |

### 2. Progressive Skills (4) & Always-On Rules (1)

- **`skills/research-workflow/SKILL.md`**: Ready-to-adapt `run_workflow` Python orchestration templates (`phase`, `parallel`, `pipeline`, JSON `schema`) for multi-query sweeps and batch paper extraction.
- **`skills/data-viz-standards/SKILL.md`**: Publication-grade standards (*ES&T*, *Water Research*, *ISME J*, *Microbiome*) with R `ggplot2` and Python `matplotlib` templates + 6-point PNG visual QA checklist.
- **`skills/audit-checklist/SKILL.md`**: Two-mode audit protocol (`Quick Audit` vs `Full Red-Team Audit`) covering citation entailment, pseudoreplication, `<LOD`, compositional microbiome pitfalls, FDR, and numeric parity.
- **`skills/paper-writing/SKILL.md`**: IMRaD structure, Word-friendly Unicode notation (`NH₄⁺`, `mg·L⁻¹`), taxonomy/gene formatting, synchronized bibliography, and Rebuttal table templates.
- **`rules/AGENTS.md`**: Concise always-on integrity rules (`Zero Hallucinated Citations`, `Zero Fabricated Numbers`, `On-Demand Disk Handoffs`, and `Audit Policy A`).

---

## Tiered Orchestration & Audit Policy A

| Tier | When Used | Subagents & Audit Behavior |
| :--- | :--- | :--- |
| **`Lite`** (Default single-target) | Edit a paragraph, verify a table, generate 1 figure | Direct execution or 1 specialist + deterministic Python/R script check. **Does not** spawn `lit-searcher`, `workspace-finder`, or `research-auditor`. |
| **`Standard`** (Multi-stage research) | Multi-table analysis + draft figures + manuscript rewrite | Dispatches only needed specialists in **fresh per-phase subagents** (no 500k-token snowballing). Runs **at most 1 round** of `flash` Quick Audit (`CRITICAL` issues), then confirms fixes via deterministic diff script. |
| **`Deep`** (Explicit opt-in) | User explicitly asks for *"深度模式 / 投稿级 / 深度审计 / deep audit / submission-grade"* | Full literature verification + `Submission Mode` figures + `Model="inherit"` full red-team `research-auditor` (up to 2 cycles) requiring `VERDICT: PASS`. |

---

## Installation into Antigravity

### Option 1: Install Directly from GitHub via CLI (Recommended)

```bash
# Optional: validate the plugin before installing
agy plugin validate https://github.com/WhatBiNf/research-orchestrator-antigravity

# Install globally into ~/.gemini/config/plugins/
agy plugin install https://github.com/WhatBiNf/research-orchestrator-antigravity
```

Once installed, it automatically becomes available across the **Antigravity CLI (`agy`)**, **Antigravity 2.0 Desktop App**, and **IDE extensions**.

### Option 2: Clone Locally (CLI or Interactive `/plugin` UI)

```bash
git clone https://github.com/WhatBiNf/research-orchestrator-antigravity.git
agy plugin install ./research-orchestrator-antigravity
```

Or in the Antigravity CLI / Desktop App, run `/plugin` → **`+ Install from local directory...`** and select the cloned folder.

### Option 3: Project-Scoped Team Sharing

Copy the plugin directory (excluding `.git` and `.gitignore`) to `<your-project>/.agents/plugins/research-orchestrator/` and commit it so collaborators automatically load it when opening the repository.

### Verify, Update, or Uninstall

```bash
# Check installed plugins and registered agents
agy plugin list
agy agents

# Update to latest GitHub version
agy plugin install https://github.com/WhatBiNf/research-orchestrator-antigravity

# Uninstall
agy plugin uninstall research-orchestrator
```

### Recommended Companion Plugin

Install the official **Scientific Literature** plugin so `lit-searcher` and `research-auditor` automatically inherit OpenAlex, PubMed, Europe PMC, bioRxiv, arXiv, `map-ncbi-taxonomy`, `paper-processing`, and `citation-checker`:

```bash
agy plugin install scientific-literature@antigravity-plugins-official
```

---

## Quick Start & Example Prompts

1. **Launch in CLI**:
   ```bash
   agy --agent research-orchestrator
   ```
   *(Or start normally and switch anytime inside chat with `/agents`.)*
2. **Launch in Antigravity 2.0 Desktop App**:
   Start a new conversation and select **`research-orchestrator`** from the agent picker (or click one of the 3 built-in starter prompts on the plugin card).
3. **Optional Dual-Model Stacking**:
   Combine `research-orchestrator` with `/model` → **`Orchestrator`** (strong Planner + fast Executor) for maximum cost-efficiency.

**Example Prompts**:
- *Lite*: `Polish this Results paragraph into Word-ready Markdown and verify every number against tables/stats_summary.csv.`
- *Standard*: `Analyze data/microbiome_counts.tsv and data/env_metadata.csv using R (vegan PERMANOVA + betadisper), generate draft PNG + PDF figures, and run a Quick Audit.`
- *Deep*: `Run a deep submission-grade review (深度审计) of drafts/manuscript.md against our scripts, figures, and bibliography.`

---

## Customization & Local Development

- **Adapt to another discipline**: Edit `skills/data-viz-standards/SKILL.md`, `skills/audit-checklist/SKILL.md`, and `skills/paper-writing/SKILL.md` to swap domain checks (e.g., clinical trials, materials characterization, or ML benchmarks).
- **Adjust model tiers**: Edit `model:` in `agents/*.md` (`flash`, `inherit`, `pro`, `flash_lite`).
- **Validate edits strictly** before committing or installing:
  ```bash
  agy plugin validate --strict .
  ```

---

## License

Released under the [MIT License](LICENSE).
