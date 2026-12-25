# Mobile Game Analytics Case Study

Analysis of event data from a mobile game: evaluating an A/B test between two game variants, and a level-by-level analysis of difficulty, coin spend and churn.

**Tools:** Python (pandas, NumPy, SciPy, statsmodels, scikit-learn, matplotlib, seaborn), SQL (BigQuery)

---

## Key findings

**A/B test: revenue**
- Ads generate about 90% of revenue and reach most users; in-app purchases come from only 54 payers but are driven by a few high spenders.
- Variant B is ahead on every revenue metric: revenue per user (+17%), revenue per engaged user (+20%) and revenue per paying user (+66%).
- None of these differences is statistically significant (Mann–Whitney U, p = 0.22 / 0.12 / 0.40). Revenue is highly skewed and the payer group is very small, so the test has low power.

**A/B test: retention**
- Variant B has higher retention on every day from D1 to D45, but the gaps are small (0.1–1.5 pp).
- D1 and D14 are just below p = 0.05, but after a Bonferroni correction for six tests, none of the differences is significant.

**Recommendation:** Variant B is the more promising variant, but the evidence is not conclusive. Extending the test to collect more payers would allow a confident decision.

**Level design (Variant A)**
- K-means clustering identifies **79 difficulty-spike levels** with about 4.9 attempts per user.
- Early levels have the longest time per attempt but the fewest failures: duration reflects the learning curve rather than difficulty, so it was removed from the final clustering.
- Players who progress further spend more coins per level (r = 0.40).
- Churn is concentrated in the **first 20–30 levels** and stays low after about level 40. Tuning the early levels is the main lever to reduce churn.

---

## Approach highlights

- **The right test for the data:** revenue is heavily right-skewed, so a non-parametric Mann–Whitney U test is used instead of a t-test; retention is compared with two-proportion z-tests.
- **Honest interpretation:** observed differences are separated from statistically reliable ones, with attention to sample size, outliers and multiple testing.
- **Iterative modelling:** a simple weighted difficulty score produced inconsistent groups, so the analysis moved to K-means clustering and then refined the features after diagnosing the learning-curve effect.
- **Clear limitations:** each section notes what the analysis cannot tell, and what the next step would be.

---

## Repository structure

```
├── mobile_game_analytics_case.ipynb   # full analysis
└── README.md
```

## How to run

The data is not included in this repository. The notebook reads event tables (installs, sessions, level start/end, ad revenue, purchases, coin spend) from BigQuery using a service account key, which is not shared.

Requirements: `pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn google-cloud-bigquery db-dtypes`

---

**Author:** Şevval Yılmaz · [LinkedIn](https://www.linkedin.com/in/sevval-yilmaz-9b3ab0133/)
