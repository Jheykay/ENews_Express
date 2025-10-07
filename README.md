A/B Testing Analysis: Landing Page Conversion Optimization
Overview

This project explores A/B testing and hypothesis testing to evaluate whether a new website landing page performs better than an existing one in terms of user conversion rate.

Using statistical methods (Z-test, p-values, and confidence intervals), this analysis determines if the new page truly improves performance or if the difference in conversions is due to random variation.

Objective

To test the hypothesis that the new landing page leads to a higher conversion rate than the old landing page, using real-world data and statistical inference techniques.

Dataset

The dataset contains user-level records, including:

user_id: Unique identifier for each visitor

group: Whether the user saw the control (old) or treatment (new) page

landing_page: Type of page visited

converted: Binary variable (1 if the user converted, 0 otherwise)

timestamp: Time of visit

Tools & Technologies

Python 

Pandas, NumPy — Data cleaning & manipulation

Matplotlib, Seaborn — Visualization

SciPy — Statistical testing

Jupyter Notebook — Analysis & documentation

Methodology

Data Cleaning & Validation

Verified data consistency between group and landing_page.

Removed invalid entries (e.g., mismatched records).

Exploratory Data Analysis (EDA)

Visualized conversion rates across groups.

Checked for sample balance between control and treatment groups.

Hypothesis Definition

H₀ (Null Hypothesis): The new page does not increase conversion rate.

H₁ (Alternative Hypothesis): The new page increases conversion rate.

Statistical Testing

Performed a two-tailed Z-test to compare proportions.

Evaluated results using a 5% significance level (α = 0.05).

Interpretation

If p-value < 0.05, reject the null hypothesis (evidence that the new page performs better).

Otherwise, fail to reject the null hypothesis.

Key Insights

The conversion rate difference between the two pages was not statistically significant.

This suggests that the new design did not meaningfully outperform the old one within the test window.

Recommended next step: extend the test duration or explore segmentation (e.g., by device type, geography, or user segment).

Skills Demonstrated

Statistical inference & hypothesis testing

Data wrangling and cleaning

Experimental design & A/B testing methodology

Data visualization & interpretation

Business decision support using data

Potential Improvements

Run a Bayesian A/B Test for probabilistic insights.

Add time-based trend analysis (conversion lift over days).

Integrate results with Power BI or Tableau for executive dashboards.
