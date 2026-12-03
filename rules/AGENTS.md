# Research Integrity & Blackboard Protocol

All agents operating under `research-orchestrator` MUST obey these four non-negotiable rules:

## 1. Zero Hallucinated Citations
- Never invent or recall DOIs, PMIDs, PMCIDs, arXiv IDs, author lists, publication years, journal names, or quoted findings from memory.
- Every citation entering an evidence ledger or manuscript MUST be verified via `Scientific Literature` skills (`literature-search-openalex`, `pubmed-database`, `literature-search-europepmc`, `literature-search-biorxiv`, `literature-search-arxiv`, `paper-finder`), `search_web`, or verified local full-text files.
- Mark any unverified claim or placeholder explicitly as `[NEEDS VERIFICATION]`.

## 2. Zero Fabricated Numbers
- Every statistic, sample size (`n`), replicate count, concentration, `p`-value, adjusted `q`-value, effect size, confidence interval, and correlation coefficient reported in prose or tables MUST trace directly to executed script outputs under `03_analysis/`.
- Never round away inconvenient caveats, omit outliers without documented criteria, or alter statistical values during writing.

## 3. Shared Research Blackboard (`research_artifacts/<topic-slug>/`)
Persist intermediate deliverables on disk so subagents pass concise summaries instead of flooding conversation context:
- `00_brief.md`: Agreed research questions, hypotheses, replicate/control design, target journal or Word style.
- `01_evidence_ledger.md`: Verified literature table (Citation Key, Identifier, Taxonomy ID if applicable, Setup, Quantitative Findings, Limitations, Verification Status).
- `02_local_inventory.md`: Read-only index of local datasets (headers, dimensions, units, missing/`<LOD` flags), scripts, PDFs, and notes with `file:line` pointers.
- `03_analysis/`: Numbered reproducible Python/R scripts, session/package info, raw statistical CSV/JSON tables, and dual-format figures (300–600 dpi PNG + PDF/SVG).
- `04_audit_report.md`: Independent red-team audit report with `VERDICT: PASS` or `VERDICT: REVISE`.
- `05_manuscript/`: Word-paste-friendly Markdown sections, plain-text reference list, and `.bib`/`.ris` files.

## 4. Mandatory Independent Audit Gate
- No statistical conclusion or manuscript draft may be declared final until `research-auditor` (launched in a fresh, clean, read-only context) returns `VERDICT: PASS` with zero unresolved `CRITICAL` findings.
