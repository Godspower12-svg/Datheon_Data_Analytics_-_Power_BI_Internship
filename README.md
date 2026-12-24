# Telecom Customer Churn & Retention Analysis

**Project:** Remote Data Analyst Internship Task Datheon  
**Dataset:** IBM Telco Customer Churn (7,043 customers | €456.12K revenue)  
**Deliverable:** 3 page interactive retention dashboard  

![Customer Churn Overview](Customer-Churn-Overview.png)

![Customer Cohort Retention](Customer-Cohort-Retention.png)

![Churn Drivers & Risk Segmentation](Churn-Drivers.png)

## The Problem
Overall churn sits at **26.54%** (1.87K lost vs. 5.17K retained)[cite: 1]. On the surface that looks like a company wide issue, but the data shows it is heavily concentrated in a few specific groups.

I broke the dataset down by **tenure (contract vintage)**, **payment method**, **monthly charges**, and **support services** to find out why customers are leaving and what can be done to keep them.

---

## Key Numbers at a Glance
* **Overall churn:** 26.54% (73.46% retention)
* **First-year churn:** 48.28% (0–12 months)
* **Long-term churn:** 6.68% (61+ months)
* **Highest-risk segment:** Month-to-month + Electronic check (**53.73%** churn)
* **Biggest support gap:** Fiber optic without Tech Support (**49.37%** churn vs. **22.63%** with support)[cite: 1, 2, 3]

---

## What the Data Shows

### 1. Tenure & Contract Type
Getting past the first year is the biggest hurdle. Once customers move from months 0–12 into months 13–24, retention jumps by **18.77 percentage points**[cite: 2]. Longer tenured customers also spend more per month (**76** on average vs. **56** in year one)[cite: 2].

| Tenure Cohort | Retention | Churn | Avg. Charge | Month-to-Month | 1-Year | 2-Year |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **0–12 Months** | 51.72% | 48.28% | 56 | 51.94% | 7.84% | — |
| **13–24 Months** | 70.49% | 29.51% | 61 | 37.65% | 10.55% | — |
| **25–36 Months** | 77.97% | 22.03% | 65 | 32.95% | 7.57% | 1.94% |
| **37–48 Months** | 80.48% | 19.52% | 66 | 34.67% | 11.97% | 1.81% |
| **49–60 Months** | 85.00% | 15.00% | 70 | 28.26% | 14.15% | 4.53% |
| **61+ Months** | 93.32% | 6.68% | 76 | 21.26% | 12.17% | 3.04% |
| **Total** | **73.46%** | **26.54%** | **—** | **42.71%** | **11.27%** | **2.83%** |[cite: 1, 2]

---

### 2. Payment Method
Customers paying by **electronic check** churn at nearly **3×** the rate of those on automatic payments[cite: 1, 3]. Manual payments create natural pause points to cancel, especially without a contract.

| Payment Method | Month-to-Month | 1-Year | 2-Year | Total Churn |
| :--- | :---: | :---: | :---: | :---: |
| **Electronic check** | 53.73% | 18.44% | 7.74% | **45.29%** |
| **Mailed check** | 31.58% | 6.82% | 0.79% | **19.11%** |
| **Bank transfer (auto)** | 34.13% | 9.72% | 3.37% | **16.71%** |
| **Credit card (auto)** | 32.78% | 10.30% | 2.24% | **15.24%** |[cite: 1, 3]

---

### 3. Pricing, Internet Service & Tech Support
* **Peak price risk:** Churn climbs from **10.86%** (<$35) and **23.65%** ($35–$69) to a high of **37.91%** in the **$70–$99** tier, then drops back to **28.30%** for **$100+** plans.
* **Fiber optic churn:** **41.89%** overall more than double **DSL** (**18.96%**) and far above **no internet** (**7.40%**).
* **Tech Support matters:** Customers *with* Tech Support churn at roughly half the rate of those without it (**15.17%** vs. **31.19%** overall; **22.63%** vs. **49.37%** on Fiber optic)[cite: 1, 3].

---

## Recommendations

1. **Focus on the first 12 months**  
   Reach out early to **month to month** newcomers (51.94% churn) with simple incentives to move onto a 1-year or 2-year plan before month 12[cite: 2].  


2. **Nudge electronic check users to auto-pay**  
   Offer a small bill credit for **electronic check** payers (45.29% churn) to switch to automatic credit card or bank transfer around (15–17% churn)[cite: 1, 3].  


3. **Bundle Tech Support with Fiber optic & $70–$99 plans**  
   Add Tech Support or offer a free trial to close the gap on **Fiber optic** (49.37% churn without support) and protect the peak churn **$70–$99** tier (37.91%)[cite: 3].  
   
---

## Dashboard Pages
1. **Customer Churn Overview** — Shows the big-picture numbers (total customers, revenue, churn rate, and retention rate) along with simple breakdowns by contract type, payment method, and internet service.![Customer Churn Overview](Customer-Churn-Overview.png)
2. **Customer Cohort & Retention Analysis** — Tracks *when* customers leave by grouping them by tenure, showing the retention curve, churn by contract length, and how average monthly bills change over time. ![Customer Cohort Retention](Customer-Cohort-Retention.png)
3. **Churn Drivers & Risk Segmentation** — Digs into *who* is most likely to leave by comparing monthly charge tiers, internet service with vs. without Tech Support, and payment method combined with contract type. ![Churn Drivers & Risk Segmentation](Churn-Drivers.png)
```[cite: 1, 2, 3]
