---
name: data-viz-standards
description: >-
  Publication-grade visualization standards for environmental science, microbiology,
  and experimental natural sciences in Python and R, plus mandatory visual QA checklist.
  Use before generating or refining any scientific figure.
---

# Scientific Data Visualization Standards (Python & R)

Designed for leading environmental & microbiology journals (*Environmental Science & Technology*, *Water Research*, *The ISME Journal*, *Microbiome*, *Science of the Total Environment*) AND clean insertion into Microsoft Word.

## 1. Dimensions, Resolution & Export
- **Journal Widths**:
  - Single-column: `85 mm` (`3.35 in`)
  - 1.5-column: `114 mm` (`4.5 in`)
  - Double-column / multi-panel: `175 mm` (`6.89 in`), max height `220 mm` (`8.66 in`)
- **Dual Format Export (Mandatory)**:
  - **Word-ready PNG**: `300–600 dpi` (`dpi = 300` for heatmaps/photos, `600` for crisp line/bar/scatter charts)
  - **Vector Backup**: `.pdf` or `.svg` (editable text, never rasterize text)

## 2. Typography & Colorblind-Safe Palettes
- **Fonts**: Sans-serif (`Arial` or `Helvetica`, fallback `DejaVu Sans`), consistent across all panels:
  - Panel labels (`a`, `b`, `c` or `A`, `B`, `C`): `10–12 pt` bold, upper-left corner
  - Axis titles: `8–9 pt` (with explicit SI units in parentheses or brackets, e.g., `Concentration (mg·L⁻¹)`)
  - Tick & legend labels: `7–8 pt`
- **Palettes (Colorblind-Safe, Print-Legible)**:
  - Categorical (≤ 8 groups): **Okabe-Ito** (`#E69F00`, `#56B4E9`, `#009E73`, `#F0E442`, `#0072B2`, `#D55E00`, `#CC79A7`, `#000000`) or `RColorBrewer::Set2` / `Dark2`.
  - Sequential / Heatmaps: `viridis` / `cividis` / `mako` (avoid `jet` / rainbow!).
  - Diverging (log2FC, correlations, z-scores): `RdBu` / `BrBG` / `coolwarm` centered at `0`.

## 3. Clean Layout & Statistical Honesty
- Remove chartjunk: no heavy top/right spines (`theme_classic()` or light `theme_bw()` without dark gridlines), no 3D bars, no redundant legends for single-series plots.
- Show individual data points (`geom_jitter` / `sns.stripplot`) over boxplots/barplots whenever `n ≤ 30` per group so readers see actual spread.
- Always specify what error bars represent (`mean ± SD`, `mean ± SE`, or `95% CI`) and `n` in the caption.
- Place compact significance letters (`a, b, c`) or pairwise brackets cleanly above max `value + error + offset` so they never collide with error bars or top frame.

## 4. Starter Templates

### R (`ggplot2` + `patchwork`)
```r
library(ggplot2)
library(patchwork)

theme_pub <- function(base_size = 8) {
  theme_classic(base_size = base_size, base_family = "sans") +
    theme(
      axis.title = element_text(size = base_size + 1, colour = "black"),
      axis.text = element_text(size = base_size, colour = "black"),
      axis.line = element_line(linewidth = 0.4, colour = "black"),
      axis.ticks = element_line(linewidth = 0.4, colour = "black"),
      legend.title = element_text(size = base_size, face = "bold"),
      legend.text = element_text(size = base_size),
      legend.key.size = unit(3.5, "mm"),
      strip.background = element_blank(),
      strip.text = element_text(size = base_size + 1, face = "bold"),
      plot.tag = element_text(size = base_size + 3, face = "bold")
    )
}

okabe_ito <- c("#0072B2", "#D55E00", "#009E73", "#E69F00", "#CC79A7", "#56B4E9", "#000000")

# Export both PNG (for Word) and PDF (vector backup)
# ggsave("03_analysis/fig1.png", p, width = 175, height = 110, units = "mm", dpi = 300, bg = "white")
# ggsave("03_analysis/fig1.pdf", p, width = 175, height = 110, units = "mm", device = cairo_pdf)
```

### Python (`matplotlib` + `seaborn`)
```python
import matplotlib.pyplot as plt

plt.rcParams.update({
    "font.family": "sans-serif",
    "font.sans-serif": ["Arial", "Helvetica", "DejaVu Sans"],
    "font.size": 8,
    "axes.titlesize": 9,
    "axes.labelsize": 9,
    "xtick.labelsize": 7.5,
    "ytick.labelsize": 7.5,
    "legend.fontsize": 7.5,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "axes.linewidth": 0.8,
    "pdf.fonttype": 42,   # TrueType editable text in PDF
    "ps.fonttype": 42,
    "savefig.bbox": "tight",
    "savefig.dpi": 300,
})
OKABE_ITO = ["#0072B2", "#D55E00", "#009E73", "#E69F00", "#CC79A7", "#56B4E9", "#000000"]
```

## 5. Mandatory 6-Point Visual QA (`read_file` on every PNG)
Before returning any figure to the orchestrator or user, inspect the saved PNG with `read_file`:
1. **No Text Collisions**: Axis labels, tick labels, panel tags, and significance letters never overlap.
2. **No Clipping**: Axis titles, legends, and rotated x-tick labels fit cleanly inside margins.
3. **Readable Scale**: Fonts remain sharp and proportional to panel size (`85 mm` vs `175 mm`).
4. **Explicit Units & Labels**: Every axis has variable name + SI unit; ordination plots (`PCoA`/`NMDS`) show `% variance explained` or `stress` value.
5. **Legend & Color Clarity**: Legend never covers data points; colors stay distinguishable in grayscale/colorblind view.
6. **Data Fidelity**: Error bars, sample counts, and annotations visibly match the statistical summary table.
