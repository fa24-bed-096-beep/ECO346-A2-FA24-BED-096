# ECO346 — Assignment 2: Measuring Development & Growth

* **Student Registration:** `FA24-BED-096`
* **Section:** `B`
* **Focus Country:** Panama (`PAN`)
* **Comparison Countries:** Poland (`POL`), Jordan (`JOR`), Ireland (`IRL`), Republic of the Congo (`COG`), Pakistan (`PAK`)
* **Repository:** [ECO346-A2-FA24-BED-096](https://github.com/fa24-bed-096-beep/ECO346-A2-FA24-BED-096)

---

## Repository Structure

```text
ECO346-A2-FA24-BED-096/
├── README.md
├── code/
│   └── ...                        # Analysis and figure generation scripts
└── figures/
    ├── fig1_ranks_slopegraph.svg
    ├── fig2a_spearman_heatmap.svg
    ├── fig2b_country_profiles.svg
    ├── fig3_pan_four_views.svg
    ├── fig4a_all141_log_gdppc.svg
    ├── fig4b_event_time_doubling.svg
    └── fig4c_sigma_convergence.svg
```

---

## Summary of Key Results & Figures

### 1. Composite Development Indices

* **Panama (`PAN`) World Ranks (1 = highest):**
  * **I1 (Arithmetic Mean):** `69`
  * **I2 (Geometric Mean):** `68`
  * **I3 (Including Female Labor Force Participation):** `66`
* **Key Insight:** Across the six assigned countries, switching from an arithmetic to a geometric aggregation formula produces a mean absolute rank shift of `1.67` places, whereas adding female labor force participation (`lfp_female`) produces a larger mean shift of `5.17` places (notably lowering `PAK` by 12 ranks and `JOR` by 10 ranks while lifting `COG` by 5 ranks).

![Figure 1: Composite Index Ranks Slopegraph](figures/fig1_ranks_slopegraph.svg)

---

### 2. Indicator Correlations & Country Profiles

* **Least Correlated Indicator:** `lfp_female` (women's labor force participation), with a mean absolute Spearman rank correlation of `0.044` against the other seven development indicators.
* **Departing Country Pattern:** Jordan (`JOR`) strongly departs from the general development profile—scoring high in life expectancy (`0.892`), under-5 survival (`0.936`), and internet access (`0.956`), yet recording a very low female labor force participation score (`0.160`).
* **Visualization Choice:** Small multiples are used to display each country's multi-indicator profile cleanly without overlapping lines.

![Figure 2a: Spearman Rank Correlation Heatmap](figures/fig2a_spearman_heatmap.svg)

![Figure 2b: Six-Country Indicator Profiles (Small Multiples)](figures/fig2b_country_profiles.svg)

---

### 3. Long-Run Growth of Panama (`PAN`)

* **Average Annual GDP per Capita Growth (1950–2022):** `3.22%`
* **Index Base Year (Panel c):** `1971` (`index = 100`), corresponding to the year Panama first doubled its 1950 GDP per capita.
* **Trend Comparison (2018–2022):** The 10-year centered moving average ends in `2017` due to requiring five future observations, leaving the 2020 COVID-19 contraction unsmoothed, whereas the Hodrick-Prescott (`HP`) filter extends through `2022` and smooths across the temporary 2020 dip and recovery.

![Figure 3: Four Views of Panama's Long-Run GDP per Capita](figures/fig3_pan_four_views.svg)

---

### 4. Global Distribution, Event Time & $\sigma$-Convergence

* **Focus Country Doubling Year:** `1971` (`PAN`)
* **$\sigma$-Convergence Across the Six-Country Group:**
  * **1950 Standard Deviation of Log GDP per Capita:** `0.60`
  * **2022 Standard Deviation of Log GDP per Capita:** `1.06`
  * **Conclusion:** The six countries **diverged** between 1950 and 2022 as cross-country dispersion increased.

![Figure 4a: Global Log GDP per Capita Distribution (141 Countries)](figures/fig4a_all141_log_gdppc.svg)

![Figure 4b: Event-Time Growth Around Doubling Year](figures/fig4b_event_time_doubling.svg)

![Figure 4c: Sigma Convergence Across the Six Countries](figures/fig4c_sigma_convergence.svg)

---

## How to Reproduce

1. Ensure Python (with `pandas`, `numpy`, `scipy`, `statsmodels`, and `matplotlib`/`seaborn`) or R is installed.
2. Run the script inside the `code/` directory from the repository root to regenerate all seven `.svg` figures into `figures/`.