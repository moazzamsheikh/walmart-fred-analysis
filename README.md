# FRED Retail Sales as a Leading Indicator of Walmart Revenue

A rigorous time-series forecasting analysis answering the question:

> *"Does monthly FRED retail sales (RSXFS) predict Walmart's quarterly revenue better than a naive baseline? If yes, by how much, and what should we worry about? If no, what evidence would change our minds?"*

---

## Key Findings

**Conditionally yes — but the mechanism is not what it appears.**

| Model | OOS MAPE | OOS R² | vs Seasonal Naive |
|-------|----------|--------|-------------------|
| B1: Seasonal Naive | 3.83% | 0.872 | — |
| B2: Naive + Drift | 2.20% | 0.958 | −42% |
| Model A: Retail OLS | 2.67% | 0.928 | −30% |
| **Model B: Retail + AR(1)** | **2.08%** | **0.954** | **−45%** |

*39 OOS quarters · 2016–2026 · expanding-window walk-forward · no future data used in training*

**The honest read:**
- Model A beats the seasonal naive but **does not beat the simple drift baseline**. The OLS intercept captures Walmart's secular growth trend — the same thing drift already does. The retail coefficient (β₁) adds a small positive adjustment that is **not statistically significant** (p ≈ 0.15).
- Model B beats everything including drift — but its driver is Walmart's own **AR(1) momentum** (p < 0.001), not the retail coefficient (p ≈ 0.37).
- The cross-lag structure is **symmetric**: retail-leads-Walmart-by-2Q (r = 0.18) ≈ Walmart-leads-retail-by-2Q (r = 0.16). Both series share a common macro driver rather than retail being a genuine one-way leading indicator.

**Regime breakdown:**

| Period | Naive MAPE | Model A MAPE | Verdict |
|--------|-----------|-------------|---------|
| Pre-COVID (2016–2019) | 2.1% | 1.3% | Signal works (−36%) |
| COVID (2020–2021) | 4.4% | 4.2% | Signal fails (−3%) |
| Post-COVID (2022–2025) | 5.0% | 3.0% | Signal recovers (−40%) |

---

## What Would Change Our Minds

The honest reading leans toward "weak signal, not yet proven." We would upgrade the view with:

1. **β₁ reaches p < 0.05** consistently across rolling sub-periods (currently p ≈ 0.15)
2. **Asymmetric cross-lag** — retail-leads clearly outperforms Walmart-leads (currently symmetric)
3. **Granger causality p < 0.10** in a bivariate YoY VAR (comparable analysis found p ≈ 0.92)
4. **Retail-only model beats drift** by >10% MAPE (currently Model A MAPE 2.67% > Drift 2.20%)
5. **Signal generalizes** — same β₁ is significant for Target, Costco, Dollar General

---

## Methodology

### Why this design

Most analyses of this question make one of two errors: they use a fixed hold-out (e.g., last 8 quarters), which is too small to draw reliable conclusions, or they use contemporaneous retail data as a feature, which introduces look-ahead bias. This analysis avoids both.

### No look-ahead bias

Walmart's Q1 ends April 30 and is reported ~mid-May. FRED's April retail data is also released around May 15 — the timing is ambiguous. The safer and more conservative choice is to use the **prior quarter's** retail YoY as the feature: it is fully published well before the current quarter ends and is a genuine one-quarter lead.

| Walmart quarter end | Retail data used | Published by |
|---------------------|-----------------|--------------|
| Apr 30 (Q1) | Prior Q4: Nov/Dec/Jan mean | ✓ Feb 15 |
| Jul 31 (Q2) | Prior Q1: Feb/Mar/Apr mean | ✓ May 15 |
| Oct 31 (Q3) | Prior Q2: May/Jun/Jul mean | ✓ Aug 15 |
| Jan 31 (Q4) | Prior Q3: Aug/Sep/Oct mean | ✓ Nov 15 |

### Walk-forward expanding window

Train on all history through quarter T, predict T+1, expand the window, repeat. OLS coefficients are re-estimated from scratch at every step. The test set covers 39 quarters (2016–2026) — more than 4× larger than a typical 8-quarter hold-out, giving error-bar estimates that are actually meaningful.

### Statistical inference

Using `statsmodels.api.OLS` to report p-values and confidence intervals — not just point estimates from `numpy.linalg.lstsq`. This is what separates "the model improved MAPE" from "the retail signal is a statistically real predictor."

### Calendar alignment

Walmart's fiscal year ends in January (quarters end Jan/Apr/Jul/Oct). Monthly FRED data is resampled to `QE-JAN` frequency. Incomplete first/last quarters (< 3 monthly observations) are dropped before any YoY calculation.

### Working in YoY growth, not levels

Levels correlation between retail and Walmart revenue is r ≈ 0.93 — but that is shared upward trend, not signal. YoY growth rates remove that spurious component. The YoY correlation drops to r ≈ 0.05 contemporaneously, making clear how weak the linear relationship actually is.

---

## Models

**B1 — Seasonal Naive:** $\hat{R}_t = R_{t-4}$ — same quarter one year ago. Zero parameters, zero external data.

**B2 — Naive + Drift:** $\hat{R}_t = R_{t-4} \times (1 + \bar{g}_{\text{train}})$ — adds historical mean YoY growth, re-estimated each step.

**Model A — Retail OLS:** $g_t^{\text{WMT}} = \beta_0 + \beta_1\, g_{t-1}^{\text{retail}} + \varepsilon$

**Model B — Retail + AR(1):** $g_t^{\text{WMT}} = \beta_0 + \beta_1\, g_{t-1}^{\text{retail}} + \beta_2\, g_{t-1}^{\text{WMT}} + \varepsilon$

All models use $\hat{R}_t = R_{t-4} \times (1 + \hat{g}_t^{\text{WMT}})$ to convert predicted YoY back to revenue.

---

## Repository Structure

```
├── analysis.ipynb     # Full analysis — 20 cells, 3 figures, runs end-to-end
├── requirements.txt   # pandas, numpy, matplotlib, statsmodels
├── README.md
└── data/
    ├── retail_sales_fred.csv    # Monthly FRED RSXFS (2010–2026)
    └── walmart_revenue.csv      # Quarterly Walmart revenue (2010–2026)
```

---

## How to Run

```bash
pip install pandas>=2.0 numpy>=1.24 matplotlib>=3.7 statsmodels>=0.14
jupyter notebook analysis.ipynb
```

Run all cells top-to-bottom. The notebook produces:
- **Figure 1** — Levels vs. YoY growth (why levels correlation is spurious)
- **Figure 2** — Walk-forward forecasts vs. actual + absolute errors
- **Figure 3** — Regime breakdown (MAPE by model by period)

All printed metrics match the tables in this README exactly.

---

## Recommendation

Use **Model B (retail + momentum)** as a supplementary forecasting input in stable macro regimes. Suspend it during macro shocks (COVID, recessions) — both models fail during those windows. Re-estimate coefficients quarterly as new data arrives. Do not treat the retail signal alone as a validated leading indicator until statistical significance is established on a longer sample.

---

*Analysis by Moazzam Sheikh · Take-home exercise · 2026-05-15*
