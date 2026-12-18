# Statistical Analysis: A/B Testing & Logistic Regression

An end-to-end statistical evaluation of an e-commerce landing page A/B test to determine whether a newly designed landing page (`new_page`) improves user conversion rates compared to the existing page (`old_page`).

## Overview & Key Takeaway

**Recommendation: Keep the old landing page.**  
Across **290,584 unique user sessions**, the new landing page did **not** outperform the old page. Every statistical method tested—Monte Carlo simulation, two-proportion z-test, and three logistic regression models—failed to reject the null hypothesis at the 5% significance level ($\alpha = 0.05$).

## Dataset & Data Cleaning

- **Source Files:** `ab_data.csv` (user experiment logs) and `countries.csv` (geographic mapping)
- **Raw Records:** 294,478 rows, 5 columns (`user_id`, `timestamp`, `group`, `landing_page`, `converted`)
- **Mismatched Rows Removed:** 3,893 rows where `group` and `landing_page` did not align (e.g., `treatment` users served `old_page`), reducing the dataset to 290,585 rows
- **Duplicates Removed:** 1 duplicate `user_id` (`773192`) dropped, leaving **290,584 unique users**
- **Traffic Split:**
  - Control (`old_page`): **145,274** users
  - Treatment (`new_page`): **145,310** users (**50.01%** assigned to `new_page`)
- **Country Breakdown (merged dataset):** US (`203,619`), UK (`72,466`), CA (`14,499`)

## Key Results

### 1. Observed Conversion Probabilities
| Segment | Users | Conversion Rate |
| :--- | :---: | :---: |
| Overall (Cleaned) | 290,584 | 11.96% (`0.119597`) |
| Control (`old_page`) | 145,274 | 12.04% (`0.120386`) |
| Treatment (`new_page`) | 145,310 | 11.88% (`0.118808`) |

- **Observed Difference (`control - treatment`):** `0.001578` (old page is ~0.16 percentage points higher)

### 2. Hypothesis Testing (A/B Test)
- $H_0: p_{\text{old}} - p_{\text{new}} \ge 0$
- $H_1: p_{\text{old}} - p_{\text{new}} < 0$

| Method | Test Statistic | p-value | Decision ($\alpha = 0.05$) |
| :--- | :--- | :---: | :--- |
| 10,000-Iteration Simulation ($p_{\text{null}} = 0.1196$) | `obs_diffs = 0.001578` | `0.0951` | Fail to reject $H_0$ |
| Two-Proportion Z-Test (`statsmodels`, one-sided) | `z = 0.001154` (critical: `1.9600`) | `0.4995` | Fail to reject $H_0$ |

### 3. Logistic Regression (`statsmodels.api.Logit`)
| Model | Features Included | Key p-values | Conclusion |
| :--- | :--- | :--- | :--- |
| **Model 1 (Baseline)** | `intercept`, `ab_page` | `ab_page`: `0.190` (LLR `p = 0.1899`) | `ab_page` (`coef = -0.0150`) is not significant |
| **Model 2 (+ Country)** | `intercept`, `new_page`, `UK`, `US` (baseline: `CA`) | `new_page`: `0.191`, `UK`: `0.074`, `US`: `0.130` | Country variables are not significant |
| **Model 3 (+ Interactions)** | `intercept`, `new_page`, `UK_new_page`, `US_new_page`, `UK`, `US` | `new_page`: `0.195`, `UK_new_page`: `0.168`, `US_new_page`: `0.383`, `UK`: `0.767`, `US`: `0.642` (LLR `p = 0.1920`) | No main or interaction effects are significant |

## Tech Stack
- **Python 3**
- `pandas` & `numpy` (data cleaning, probability calculations, simulation)
- `matplotlib` (null distribution visualization)
- `statsmodels` & `scipy` (z-test, logistic regression, critical value calculations)

## Future Improvements
- Engineer time-based features from `timestamp` (e.g., time of day: morning/afternoon/evening, or weekday vs. weekend) to check for segment-specific effects.
- Evaluate potential interaction terms and multicollinearity when adding new behavioral features.
```[cite: 23]

---

### LinkedIn Post Write-Up

> Just wrapped up a classic—and very real-world—A/B testing and logistic regression project analyzing **290,584 user sessions** to answer a simple product question: *Should we ship the new landing page?*
>
> **The short answer: No. Keep the old page.**
>
> Here’s a quick breakdown of what I did and what the numbers actually showed:
>
> **1. Data Cleaning Comes First**  
> Starting with 294,478 rows, I found 3,893 mismatched rows where the experiment group didn’t match the landing page shown, plus 1 duplicate user session. Cleaning those out left **290,584 unique users** with a balanced 50/50 split (145,274 control vs. 145,310 treatment).
>
> **2. The Observed Numbers Were Almost Identical**  
> • Old page (control): **12.04%** conversion rate  
> • New page (treatment): **11.88%** conversion rate  
> • Overall conversion rate: **11.96%**
>
> **3. Hypothesis Testing & Regression Confirmed It**  
> • **10,000-iteration simulation:** p-value = **0.0951** → Fail to reject the null  
> • **Two-proportion z-test:** z = **0.0012**, p-value = **0.4995** → Fail to reject the null  
> • **Logistic regression (baseline, country, and country × page interactions):** Neither `ab_page` (p = **0.190**) nor any geographic or interaction features crossed the 5% significance threshold.
>
> **Big Takeaway:** A "new and shiny" redesign doesn’t always win—and knowing when *not* to ship saves engineering time, protects conversion rates, and keeps product decisions grounded in evidence.
>
> Built with Python (`pandas`, `numpy`, `matplotlib`, `scipy`, `statsmodels`). Next up: exploring time-based features (time of day / weekday vs. weekend) to see if behavioral patterns are hiding beneath the aggregate numbers!
>
> #DataAnalytics #ABTesting #Statistics #Python #DataScience #LogisticRegression #ProductAnalytics[cite: 23]
