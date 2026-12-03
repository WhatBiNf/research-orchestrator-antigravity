---
name: paper-writing
description: >-
  Word-paste-friendly Markdown academic writing standards for environmental science,
  microbiology, and natural science experiments: IMRaD structure, Claim-Evidence grounding,
  three-line GFM tables, Unicode chemistry/units, taxonomy italics, and Rebuttal templates.
---

# Word-Ready Academic Writing Standards (Markdown → Word)

Designed so the user can directly copy/paste formatted sections or convert via Pandoc into Microsoft Word without fighting broken LaTeX syntax.

## 1. Word-Paste-Friendly Markdown Formatting Rules
- **Headings**: Clean ATX hierarchy (`# Title`, `## 1. Introduction`, `### 2.1. Batch Adsorption Experiments`).
- **Tables (Word Three-Line Style Ready)**:
  - Place caption **above** the table: `**Table 1.** Kinetic parameters for NH₄⁺ removal across treatments (mean ± SD, n = 3 biological replicates).`
  - Use standard GitHub-Flavored Markdown tables with aligned columns and explicit units in column headers (e.g., `k₁ (min⁻¹)`, `qₑ (mg·g⁻¹)`).
- **Figures & Captions**:
  - Link figure path and place caption **below**:
    ```markdown
    ![Figure 1](../03_analysis/fig1_community_shift.png)

    **Figure 1.** Shifts in microbial community composition across treatments. **(a)** Alpha diversity (Shannon index; n = 4 biological replicates per group; error bars show SD; different lowercase letters indicate p < 0.05 by Tukey HSD). **(b)** PCoA based on Bray-Curtis dissimilarity (PERMANOVA, R² = 0.42, p = 0.002; betadisper p = 0.61).
    ```
- **Unicode Scientific Notation (Clean Paste into Word)**:
  - Chemical species & ions: `NH₄⁺`, `NO₃⁻`, `NO₂⁻`, `PO₄³⁻`, `SO₄²⁻`, `CO₂`, `CH₄`, `N₂O`, `O₂`, `H₂O₂`, `Fe²⁺`, `Fe³⁺`, `Cr(VI)`
  - SI units (use middle dot with negative exponents): `mg·L⁻¹`, `μg·kg⁻¹`, `mmol·L⁻¹·h⁻¹`, `g·m⁻²·d⁻¹`, `× 10⁶ CFU·mL⁻¹`, `°C`, `μm`, `nm`
  - Statistics & symbols: `±`, `×`, `≤`, `≥`, `≈`, `Δ`, `α`, `β`, `μ`, `R²`, `η²`, `p < 0.001`, `q = 0.014`
  - Avoid inline `$...$` LaTeX wrapping simple units/ions; use fenced math blocks ONLY for multi-term model equations.
- **Microbiology & Molecular Conventions**:
  - Italicize genus and species: *Pseudomonas aeruginosa* (full on first mention in Abstract and Main Text; *P. aeruginosa* thereafter). Keep `sp.`, `spp.`, `cf.`, and higher ranks (family/phylum, e.g., Proteobacteria) roman.
  - Italicize genes/operons (*narG*, *nirS*, *nosZ*, *amoA*); keep gene products/enzymes roman (NarG, NirS, NosZ, AmoA). Note `16S rRNA gene` (or italicized *16S rRNA* per target journal).

## 2. IMRaD Section Blueprint (Environment / Microbiology / Experiments)
- **Title & Highlights**: Specific, mechanism-focused title; 3–5 bullet Highlights (≤ 85 characters each when targeting Elsevier journals).
- **Abstract**: Structured flow (Context & Gap → Experimental Approach → Key Quantitative Results with %/metrics/p-values → Mechanistic Insight & Environmental Significance).
- **Introduction (3–4 Paragraphs Funnel)**:
  1. Broad environmental/microbiological significance + quantitative context.
  2. Specific bottleneck or unresolved mechanism in prior studies (citing verified ledger entries).
  3. Research gap + explicit hypotheses / objectives of this study.
- **Materials and Methods**:
  - Reagents/strains (purity, source, strain ID / NCBI TaxID), reactor/incubation conditions, sampling schedule, **exact biological vs technical replicate counts (`n`)**, blanks/controls, instrument parameters + **LOD/LOQ**, bioinformatics pipeline/database versions, and statistical tests + software versions (`R v...`, `vegan v...`, `Python v...`).
- **Results**:
  - Lead each subsection with the biological/chemical finding, NOT "Figure 1 shows...".
  - Report exact values, directions, effect sizes, and `p`/`q` values from `03_analysis/`. Keep mechanistic speculation for Discussion.
- **Discussion**:
  - Paragraph 1: Direct answer to hypotheses & core mechanism.
  - Middle paragraphs: Compare quantitatively against literature in `01_evidence_ledger.md` (explain agreements and discrepancies via matrix, pH, redox, C/N ratio, microbial guild differences).
  - Limitations & Environmental/Engineering Implications + Conclusion.

## 3. Synchronized Bibliography Outputs (`05_manuscript/`)
Always keep three artifacts synchronized:
1. Manuscript Markdown (`05_manuscript/manuscript_draft.md`) with consistent in-text keys or numbered citations `[1]`.
2. Plain-text reference list (`05_manuscript/references.md`) formatted cleanly in target journal style (ready to copy-paste straight into Word).
3. Verified `05_manuscript/references.bib` (and optional `.ris`) for Zotero/EndNote import — containing ONLY verified metadata from `01_evidence_ledger.md`.

## 4. Point-by-Point Rebuttal Table Template
```markdown
| # | Reviewer / Auditor Comment | Author Response | Exact Manuscript Change (`file` / Section) |
| :--- | :--- | :--- | :--- |
| R1-1 | ... | ... | Added control comparison in Section 2.3 and Table 1 |
```
