---
name: audit-checklist
description: >-
  Tiered scientific audit checklist for environmental, microbiology, and natural science
  research: Quick Audit (default for Standard tasks) and Full Red-Team Audit (Deep
  submission-grade). Covers citation verification, statistical rigor, and numeric parity.
---

# Tiered Scientific Audit Checklist

Choose the audit depth specified by the orchestrator or user (`Quick Audit` by default for Standard multi-stage tasks; `Full Red-Team Audit` only for explicit Deep/submission-grade requests).

## Severity Rubric
- **`CRITICAL` (Automatic `REVISE`)**:
  - Fabricated or wrong DOI/PMID/PMCID/arXiv ID, or claim contradicted/unsupported by the cited source.
  - Pseudoreplication (technical replicates treated as independent biological `n`).
  - Raw numerical mismatch between script output / upstream source tables, figure values, and manuscript text.
  - Fatal statistical invalidation (e.g., Pearson correlation on raw relative abundances without compositional handling, missing FDR on multi-taxon testing with unadjusted `p < 0.05` claims, data leakage in CV).
  - Unexplained `<LOD`/`<LOQ` coercion or missing abiotic/negative control comparison where required.
- **`MAJOR` (Flag in Full Audit; mention in Quick Audit only if it distorts conclusion)**:
  - Parametric test on severely skewed/heteroscedastic small-sample data without check or robust alternative.
  - PERMANOVA (`adonis2`) reported without `betadisper` dispersion check.
  - Missing error bar definition (`SD` vs `SE` vs `95% CI`) or `n` in caption; causal overclaiming from correlations.
  - Severe visual defect in PNG (overlapping labels, clipped axes, wrong panel badges).
- **`MINOR` (Full Audit only — skip in Quick Audit)**:
  - Binomial/gene italicization polish, significant figure rounding, SI spacing (`mg/L` vs `mg·L⁻¹`), minor GFM alignment.

---

## Mode 1: Quick Audit (Default for Standard Tasks)
Goal: Catch all `CRITICAL` numeric, taxonomic, citation, and statistical bugs in **minimal turns and tokens**.
1. **Run 1 Consolidated Deterministic Python Check** (via `run_command`):
   - Reconcile prose/table numbers against source CSV/TSV outputs.
   - Verify 1-to-1 citation key parity across prose, reference list, and `.bib`/`.ris` (plus PMID/DOI format checks).
   - Scan for leftover `TODO`, `[NEEDS VERIFICATION]`, stray backticks/`$` in plain-Word drafts, or stale temp files.
2. **Targeted Sanity & Statistical Check**:
   - Spot-check biological vs technical `n`, `<LOD`, compositional/FDR claims, and named taxon/gene attributions directly against upstream tables.
   - Verify unknown/new PMIDs/DOIs via `search_web` only if not already verified in `01_evidence_ledger.md`.
   - Call `read_file` on generated PNGs **at most once** per figure only when numeric/badge reconciliation requires visual verification.
3. **Output**: Compact `VERDICT: PASS | REVISE` listing `CRITICAL` items (plus conclusion-altering `MAJOR` items if any) with exact `file:line` and fix instructions.

---

## Mode 2: Full Red-Team Audit (Deep / Submission-Grade Only)
Execute all 4 dimensions thoroughly:
1. **Citation & Claim Integrity**:
   - Invoke `citation-checker` + `citation-check-viewer` (`load_audit`) when outbound shell network is available; if shell network is sandbox-blocked, verify via `search_web` + local full-text PDFs immediately without retrying failing shell network calls.
2. **Environmental, Microbiology & Experimental Rigor**:
   - Biological vs technical replicates, blanks/controls, `<LOD`/`<LOQ`, CLR/ALR + `adonis2` + `betadisper` + BH-FDR, RDA/CCA VIF & NMDS stress, kinetics `R²`/AIC/RMSE, exact `p`/`q` + effect sizes.
3. **End-to-End Numerical & Visual Reconciliation**:
   - Independently verify scripts, CSVs, PNG figures (`read_file`), and manuscript prose match end-to-end; verify random seeds and `sessionInfo()`/`pip` snapshots.
4. **Nomenclature & Word-Readiness**:
   - Italic Latin binomials, italic genes vs roman proteins, Unicode ions/SI units, GFM tables & captions.

---

## Incremental Re-Verification & Sandbox Fallback
- **Incremental Re-Check**: When re-checking fixes, inspect ONLY the modified files and prior defect IDs via script + targeted reads—never re-run full web searches on unchanged citations or re-read unchanged PNGs.
- **Sandbox Network Fallback**: If `curl`/`uv`/Python outbound network fails due to sandbox restrictions, switch immediately to `search_web` + local files.
