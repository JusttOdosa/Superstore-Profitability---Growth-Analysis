# Superstore-Profitability-Growth-Analysis
Statistical analysis of Superstore sales in Python: regression, hypothesis tests and outlier detection show where discounting drains profit.

**Discounts above 20% make up 14% of Superstore's order lines and lost USD 135K over four years, close to half of everything the business earned.** This project uses Python and applied statistics to find where a growing US retailer wins, where it leaks profit, and what to change next quarter.

> **Author:** Praise Odosa Eghaghe, Data Analyst · [LinkedIn](https://www.linkedin.com/in/praise-odosa-eghaghe/)
> **Stack:** Python · pandas · NumPy · SciPy · statsmodels · matplotlib · seaborn · Jupyter

---

## Headline findings

| | Finding | Evidence |
|---|---|---|
| 1 | **Each extra 10 points of discount cuts margin by about 20 points.** | OLS, r = −0.86, R² = 0.75; the effect holds at −19.9 pts after controlling for sub-category, region, segment, quantity and price |
| 2 | **The break-even discount sits between 20% and 30%.** Lines at 20% off still earn 11.8%; at 30%, 92% of lines lose money. | Linear break-even 21.8%; logistic P(loss) = 50% at 26.3%; Mann-Whitney p ≈ 0, effect size 0.97 |
| 3 | **Tables sold USD 207K but lost USD 17.7K, and was negative in all four years.** It earns an 18.5% margin at full price, so the cause is discounting, not pricing. | Mann-Whitney, discounted vs full-price lines, p = 5e-38 |
| 4 | **6% of order lines cause 90% of all loss dollars.** Binders, Tables and Machines hold 67% of them while making up only 20% of volume. | IQR outlier detection; chi-square goodness of fit p ≈ 0 |
| 5 | **Texas, Ohio and Pennsylvania account for 59% of state-level losses.** Central has the highest discount (24%) and the lowest margin (7.9%). | Kruskal-Wallis and chi-square across regions; state-level discount vs margin Spearman ρ = −0.77 |
| 6 | **"Discounting is how the industry works" does not hold up.** Above-average discounting lowers margin in **17 of 17** sub-categories. | Within-sub-category comparison; sign test p = 7.6e-6 |

**Sizing the fix:** a 20% discount cap would have lifted four-year profit from **USD 286K to about USD 422K (+47%)** even if all deep-discount business were lost. If half of those customers accepted 20% off instead, profit would be about USD 459K.

![Discount vs profit margin](figures/06_discount_margin.png)

---

## Business scenario

Superstore sells Furniture, Office Supplies and Technology to Consumer, Corporate and Home Office customers across 49 US states. Revenue has grown steadily, but finance flagged that many orders lose money once discounts are applied. The VP of Sales and the CFO asked for an evidence-based answer to ten questions, covering trend, product mix, discounting, geography, segments, customer concentration, shipping and order size, with concrete recommendations.

**Data:** `Superstore_Data.csv`, 9,994 order lines × 21 columns, Jan 2014 to Dec 2017 (5,009 orders, 793 customers, USD 2.30M sales, USD 286K profit).

## Statistical methods used

| Method | Question it answers |
|---|---|
| Descriptive statistics, skewness, kurtosis, coefficient of variation | How spread out and skewed are sales and profit? (very; median line profit is USD 8.67 vs a mean of USD 28.66) |
| Normality tests (D'Agostino K², Shapiro-Wilk), Q-Q plots | Can parametric tests be trusted? (no, so rank-based tests are used throughout) |
| OLS trend model with month-of-year seasonality and a quadratic term | Is growth significant, and is it accelerating? (yes: +USD 615/month, p < 0.001; quadratic p = 0.01) |
| Simple and multiple OLS with robust (HC3) standard errors | How much margin does each discount point cost, after controls? |
| Piecewise (hinge) regression and logistic regression | Where is the discount threshold? |
| Pearson and Spearman correlation with bootstrap CIs | How strong is each relationship? |
| Mann-Whitney U, Welch t, Kruskal-Wallis, Levene | Do groups (discount levels, regions, segments, order sizes) differ? |
| Chi-square (independence and goodness of fit), Cramér's V | Are losses concentrated? Is ship mode tied to order value? |
| IQR fences and robust (MAD) z-scores | Which lines are extreme losses, and where are they? |
| Pareto curves, Gini, customer-loss simulation | How dependent is the business on top customers? |
| Bootstrap confidence intervals | Is one segment's margin really higher than another's? |
| Scenario modelling | What is a discount cap worth? |

## Answers to the ten business questions

1. **Trend:** Sales grew at a 14.8% CAGR and the growth is accelerating. Profit is starting to lag, though: in 2017 sales rose 20% and profit 14%, and Q4 2017 margin fell to about 10%.
2. **Revenue vs profit:** Furniture brings in 32% of sales but 6% of profit. Copiers earns the most (USD 55.6K) despite ranking 8th on sales.
3. **Unprofitable lines:** Tables, Bookcases and Supplies. In all three the cause is discounting; each is profitable at full price.
4. **Discount threshold:** Between 20% and 30%, with about −20 pts of margin per +10 pts of discount.
5. **Geography:** Central and Texas/Ohio/Pennsylvania. Central still trails by 6–8 margin points after controlling for discount.
6. **Segments:** Consumer leads on volume and Home Office on margin, but the differences are not statistically significant (p = 0.40).
7. **Customers:** Dependency is low (top 20 = 26% of profit). The leakage is high: 112 high-sales customers lose USD 49K.
8. **Ship mode:** Each mode delivers on time, but premium modes are used without regard to order value (χ² p = 0.84).
9. **Order size:** Large orders produce 76% of profit at a slightly lower margin. 262 large orders with a deep-discount line lost USD 70K.
10. **Recommendations:** See below and the executive report.

## Recommendations

1. Cap standard discounts at **20%**, with VP approval above that.
2. Set a **15% ceiling on Tables, Bookcases and Supplies**.
3. End **60–80% discounts on Binders and Machines** (USD 58K lost on 636 lines).
4. Run a **pricing audit in Central**, starting with Texas and Illinois.
5. Move the **112 "leaky" customers** to standard terms.
   
## Limitations

- **No cost or shipping-cost fields.** The pricing-vs-discounting diagnosis uses full-price margin as a proxy, and ship-mode costs cannot be measured.
- **Observational data.** Regression controls reduce, but do not remove, the chance of confounding. A controlled pricing test would confirm the causal effect.
- **Scenario figures are sizing estimates.** Customer response to price changes is unknown, so the cap is modelled under several volume-retention assumptions.
