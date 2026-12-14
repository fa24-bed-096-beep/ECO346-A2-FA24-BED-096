# ECO346 Assignment 2 — Comparative Development & Growth Analysis (`PAN`)

- **Course:** ECO346 (Section B)
- **Student ID:** `FA24-BED-096`
- **Focus Country:** Panama (`PAN`)
- **Comparison Group:** Poland (`POL`), Jordan (`JOR`), Ireland (`IRL`), Republic of the Congo (`COG`), Pakistan (`PAK`)

---

## 1. Repository Structure

```text
ECO346-A2-FA24-BED-096/
├── README.md
├── code/
│   ├── 01_indices_ranks.py       # I1, I2, I3 computation & rank shifts
│   ├── 02_correlations_fig2b.py  # Spearman correlations & Figure 2b
│   ├── 03_growth_trends.py       # 1950–2022 growth, base 1971 index, MA vs. HP
│   └── 04_convergence.py         # Sigma dispersion (1950 vs. 2022) & event time
├── data/                         # Source datasets / intermediate tables
└── figures/
    ├── fig1.svg
    ├── fig2a.svg

Summary of Key Results & Figures

1. Composite Development Indices (fig1_ranks_slopegraph.svg)

Panama (PAN) World Ranks (1 = highest):

I1 (Arithmetic Mean): 69

I2 (Geometric Mean): 68

I3 (Including Female Labor Force Participation): 66

Key Insight: Across the six assigned countries, switching from an arithmetic to a geometric aggregation formula produces a mean absolute rank shift of 1.67 places, whereas adding female labor force participation (lfp_female) produces a larger mean shift of 5.17 places (notably lowering PAK by 12 ranks and JOR by 10 ranks while lifting COG by 5 ranks).
    ├── fig2b.svg
    ├── fig3.svg
    ├── fig4a.svg
    ├── fig4b.svg
    └── fig4c.svg
