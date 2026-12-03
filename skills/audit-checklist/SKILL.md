---
name: audit-checklist
description: >-
  Red-team scientific audit checklist for environmental, microbiology, and natural science
  research: citation verification, statistical/experimental rigor, numerical reconciliation,
  and Word-ready scientific formatting. Use during all research-auditor runs.
---

# Independent Scientific Audit Checklist

Use this checklist to structure every audit report and determine `VERDICT: PASS` vs `VERDICT: REVISE`.

## Severity Rubric
- **`CRITICAL` (Automatic `REVISE`)**:
  - Fabricated or unverified citation / wrong DOI / claim contradicted or unsupported by cited source.
  - Pseudoreplication (technical replicates analyzed as independent biological `n`).
  - Raw numerical mismatch between script output (`03_analysis/`), table, figure, and manuscript text.
  - Statistical invalidation (e.g., Pearson correlation on raw relative abundances without compositional handling, missing FDR on dozens of taxa tests with unadjusted `p < 0.05` claims, data leakage in cross-validation).
  - Unexplained `<LOD`/`<LOQ` coercion or missing abiotic/negative control comparison where required.
- **`MAJOR` (Requires Fix or Explicit Justification)**:
  - Parametric test applied to severely skewed/heteroscedastic small-sample data without check or robust alternative.
  - PERMANOVA (`adonis2`) reported without `betadisper` dispersion check.
  - Error bar type (`SD` vs `SE` vs `95% CI`) or `n` missing from figure/table caption.
  - Causal language ("causes", "proves") used for observational/correlational results.
  - Visual defect in figure PNG (overlapping labels, clipped axes, missing units).
- **`MINOR` (Polish)**:
  - Species binomial not italicized or abbreviated inconsistently; gene/protein case mismatch.
  - Inconsistent significant figures or SI unit spacing (`mg/L` mixed with `mg·L⁻¹`).
  - Awkward wording or minor GFM table alignment glitches.

---

## Audit Dimension 1: Citation & Claim Integrity
1. If auditing a manuscript or bibliography with attributed claims:
   - Run the **`citation-checker`** skill to verify metadata (CrossRef/OpenAlex/web) and full-text entailment.
   - Run **`citation-check-viewer`** (`load_audit`) as the mandatory final step of citation checking.
2. Verify every in-text citation maps 1-to-1 to `01_evidence_ledger.md` and `references.md` / `references.bib`.
3. Confirm no `[NEEDS VERIFICATION]` or `TODO` markers remain before final `PASS`.

## Audit Dimension 2: Environmental, Microbiology & Experimental Rigor
- [ ] **Replication**: Biological replicates (`n`) clearly separated from technical replicates (triplicate injections, duplicate qPCR wells, repeated plate readings).
- [ ] **Controls & Blanks**: Abiotic/sterile controls, reagent blanks, extraction/sequencing negative controls accounted for.
- [ ] **Censored Values (`<LOD` / `<LOQ`)**: Explicitly handled and documented (e.g., half-LOD substitution caveat, censored regression, or non-parametric rank methods), not silently dropped or parsed as `0`/NaN arbitrarily.
- [ ] **Compositional Microbiome Data**: Relative abundances or ASV counts handled with CLR/ALR, ecological dissimilarities, `adonis2` + `betadisper`, and BH-FDR (`q < 0.05`) for differential taxa/functions.
- [ ] **Environmental Ordination & Collinearity**: RDA/CCA checked for VIF / multicollinearity; NMDS reports `stress` (< 0.2 acceptable, < 0.1 good).
- [ ] **Kinetics & Isotherms**: Model choice justified (linearized vs nonlinear regression; `R²` + `AIC`/`RMSE` reported; parameter units physically valid).
- [ ] **Effect Sizes & Uncertainty**: Exact `p`-values, test statistics, degrees of freedom, and effect sizes reported (not `p < 0.05` alone).

## Audit Dimension 3: Numerical & Visual Reconciliation
- [ ] Re-run or inspect `03_analysis/` scripts and CSV summaries (read-only) to verify key numbers match prose and tables to the reported decimal place.
- [ ] Inspect every PNG figure via `read_file`: verify panel letters, axes units, error bars, significance letters, and legend labels match prose and tables.
- [ ] Confirm random seeds and software/package versions (`sessionInfo()` / `pip`) are recorded.

## Audit Dimension 4: Nomenclature & Word-Readiness
- [ ] Latin binomials italicized (*Pseudomonas aeruginosa* → *P. aeruginosa*; `sp.`/`spp.` roman).
- [ ] Genes italicized (*amoA*, *nirS*), proteins roman (AmoA, NirS).
- [ ] Chemical formulas/ions clean Unicode (`NH₄⁺`, `NO₃⁻`, `CO₂`), consistent SI units (`mg·L⁻¹`).
- [ ] GFM tables intact with caption above (`Table 1.`) and figure caption below (`Figure 1.`).

## Output Template
```markdown
## Audit Verdict: PASS | REVISE

### Summary
- Scope audited: ...
- Checks directly verified: ...
- Unverifiable items (if any): ...

### Findings
| Severity | Dimension | Location (`file:line` / Fig / Key) | Issue & Evidence | Required Fix |
| :--- | :--- | :--- | :--- | :--- |
```
