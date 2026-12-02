<img width="951" height="480" alt="Screenshot 2026-12-02 at 10 48 57 AM" src="https://github.com/user-attachments/assets/a98f5c1a-d0e2-4d4b-9cf7-5b2c4a17bf25" />
# Customer Segmentation & Pricing Analysis for Billabong UK

**MSc Business Analytics & AI — Final Analytics Project (Distinction)**  
Imperial College Business School | January – September 2026

## Executive Summary:

Consumers increasingly express concern about sustainability, but does this translate into purchasing behaviour and willingness to pay more? Using Python and Microsoft Excel, I analysed 7,557 records across four research-grounded datasets to evaluate whether Billabong should expand investment in sustainable materials and how it could price and position these products commercially.

**Key findings:**

- Identified a **23.2% premium-receptive customer segment** with a median willingness to pay 16.6% above standard prices.
- Found that increasing the price premium from 3% to 15% reduced potential market reach from **61.1% to 15.7%**, highlighting the risk of universal premium pricing.
- High-sustainability products generated **31.15% of modelled revenue from 14.68% of units sold**, indicating a potential commercial opportunity worth investigating.

**Recommendation:** Invest selectively in sustainable product lines, keeping mainstream products accessible while targeting higher premiums towards receptive consumers.

**Next step:** Validate customer segments and pricing strategies using proprietary retail data and controlled pricing experiments.

## Business Problem & Context:

Billabong faces a challenge shared by many fashion, lifestyle and consumer goods brands: balancing sustainability investment with consumer demand, affordability and product performance.

Although surfers have a strong environmental connection, the industry continues to rely on petroleum-based materials. Investing in sustainable alternatives presents an opportunity, but environmental concern alone may not justify higher prices.

This project addresses four commercial questions:

1. Does sustainability concern translate into purchasing behaviour?
2. How do price sensitivity, performance and brand loyalty influence purchasing decisions?
3. Which customer segments are most receptive to sustainable products?
4. How would different pricing strategies affect potential consumer demand?

The objective is to inform product investment, customer targeting and pricing decisions without assuming that sustainability automatically creates commercial value.

<img width="779" height="499" alt="Screenshot 2026-12-02 at 10 46 55 AM" src="https://github.com/user-attachments/assets/0c603554-d04d-47ec-be93-0cb195ae1123" />

## Methodology:

### Data Collection, Cleaning & Validation

With no suitable public dataset available, I constructed four research-grounded datasets using Claude, academic and industry research, existing retail data structures and publicly available Billabong UK product listings.

- **Consumer survey:** 2,710 consumer profiles.
- **Retail transactions:** 4,758 transaction records.
- **Product catalogue:** 80 products, including 48 sourced directly from Billabong UK listings.
- **Sustainability indicators:** Nine materials.

Using Python and Microsoft Excel, I checked for duplicates, missing values, invalid records and inconsistencies. This included correcting one logically impossible consumer record, verifying 215 cancelled transactions and independently reconciling transaction totals to an average difference of £0.02.

### Analytical Approach

- **Exploratory Data Analysis (EDA):** Examined purchasing patterns, consumer priorities and willingness to pay to understand the gap between sustainability attitudes and behaviour.

- **Hypothesis Testing & Spearman Correlation:** Assessed relationships between consumer preferences and purchasing behaviour without assuming normally distributed data.

- **Binary Logistic Regression:** Evaluated whether sustainability concern remained a significant purchasing driver after controlling for price sensitivity, performance and brand loyalty.

- **K-means Clustering:** Segmented 2,443 consumer profiles to identify differences in sustainability preferences and premium tolerance that aggregate analysis could conceal.

- **Pricing Scenario Analysis:** Modelled seven price premiums between 0% and 25% to evaluate trade-offs between pricing and potential market reach.

- **Retail Performance Analysis:** Compared revenue, unit sales and revenue per unit across sustainability tiers to assess their commercial contribution.

## Technical Stack & Specific Skills:

| Tool | Skills Applied |
| --- | --- |
| **Python — pandas & NumPy** | Data cleaning, transformation, aggregation, validation and scenario modelling |
| **Python — SciPy** | Hypothesis testing, Spearman rank correlation and statistical significance testing |
| **Python — statsmodels** | Binary logistic regression, odds ratios, confidence intervals, multicollinearity diagnostics and model evaluation |
| **Python — scikit-learn** | Feature standardisation, K-means clustering, elbow method, silhouette scores and cluster stability testing |
| **Python — Matplotlib & Seaborn** | Data visualisation, distribution analysis, pricing curves and heatmaps |
| **Microsoft Excel** | Data inspection, quality checks and transaction reconciliation |
| **Claude** | Research-grounded synthetic dataset construction |
| **Jupyter Notebook** | Documented analytical workflow |
| **Microsoft Word** | Commercial reporting, executive communication and strategic recommendations |

## Results & Recommendations:

### 1. Consumer Behaviour: Environmental Concern Does Not Guarantee Purchasing

Despite high sustainability concern, only **26.6%** of modelled consumers purchased an eco-product in the previous 12 months.

- **90.8%** prioritised product performance and **85.2%** prioritised durability.
- A one-point increase in sustainability concern was associated with **15.3% higher purchasing odds**.
- A one-point increase in price sensitivity was associated with **18.7% lower purchasing odds**.

**Recommendation:** Position sustainable products around performance, durability and value rather than relying solely on environmental messaging.

### 2. Customer Segmentation: Not Every Sustainable Consumer Is a Premium Customer

K-means clustering identified three consumer segments:

| Consumer Segment | Segment Size | Median Willingness to Pay |
| --- | ---: | ---: |
| Sustainability-conscious, low-premium | 38.5% | 3.0% |
| Sustainability-receptive, premium | **23.2%** | **16.6%** |
| Sustainability-disengaged | 38.4% | 2.8% |

The three-segment solution achieved a mean Adjusted Rand Index of **0.892** across 50 random subsamples, demonstrating strong reproducibility despite modest cluster separation.

One of the most interesting findings was that the consumers with the strongest environmental concerns were not those willing to pay the highest premiums. This challenged the assumption that sustainability awareness and premium purchasing power go hand in hand.

**Recommendation:** Differentiate customer targeting and product positioning based on purchasing preferences rather than sustainability concern alone.

### 3. Pricing Strategy: Protect Market Reach While Capturing Premium Opportunities

| Pricing Strategy | Premium | Overall Potential Reach | Premium-Segment Reach |
| --- | ---: | ---: | ---: |
| Broad-access | 3% | 61.1% | 100% |
| Moderate-premium | 5% | 48.4% | 100% |
| Targeted-premium | 15% | 15.7% | 61.8% |

A universal 15% premium reduced potential market reach by **45.4 percentage points** compared with a 3% premium, but remained within the willingness to pay of 61.8% of premium-receptive consumers.

**Recommendation:** Test modest premiums across mainstream sustainable products and reserve higher premiums for selected product ranges targeting receptive consumers.

<img width="948" height="478" alt="Screenshot 2026-12-02 at 10 49 20 AM" src="https://github.com/user-attachments/assets/c737acfd-a692-48c9-8d61-1b4a5c3255ba" />

### 4. Retail Performance: Revenue Opportunity Beyond Sales Volume

High-sustainability products accounted for **31.15% of modelled revenue despite representing only 14.68% of units sold**.

Revenue per unit reached **£108.80**, compared with £48.93 for conventional products. However, differences in underlying product prices mean this advantage cannot be attributed to sustainability alone.

**Recommendation:** Assess product-level profitability, category performance and production costs before committing to wider sustainable material investment.

## Limitations & Next Steps:

### Limitations

- Consumer and transaction datasets are research-grounded synthetic data rather than actual Billabong customer records.
- Stated willingness to pay may overestimate actual purchasing behaviour.
- Logistic regression identified statistically significant relationships but had limited explanatory power.
- Customer segments demonstrated strong reproducibility but modest separation.
- Revenue differences cannot be attributed to sustainability independently of product pricing and category.

### Next Steps

- **Customer Analytics:** Integrate proprietary CRM and transaction data, applying RFM and customer lifetime value analysis to identify high-value customer segments.

- **Pricing & Experimentation:** Conduct controlled pricing experiments to measure actual conversion, price elasticity and purchasing behaviour.

- **Business Intelligence:** Develop a Power BI dashboard to monitor revenue, gross margin, sell-through and product performance across sustainability tiers.

- **Financial Analysis:** Incorporate production costs, supplier costs and expected investment returns to assess the profitability of sustainable materials.

- **Sustainability Strategy:** Integrate environmental impact and supplier performance metrics to evaluate commercial and environmental outcomes together.

---

*This independent academic case study uses research-grounded synthetic data supplemented by publicly available product information. Findings illustrate a commercial decision-making framework and do not represent actual Billabong customer behaviour or company performance.*
