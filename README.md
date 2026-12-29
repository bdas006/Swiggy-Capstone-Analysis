# Swiggy Restaurant Cuisine, Pricing & City-wise Demand Analysis

### Business Analytics Capstone Project

## 1. Project Overview

This project analyses restaurant-level data to identify cuisine preferences, restaurant demand, pricing patterns and city-wise business opportunities in the online food delivery market.

The objective is to generate actionable business insights that can help Swiggy improve restaurant partnerships, optimise its cuisine portfolio and identify opportunities for expansion across cities.

## 2. Project Objectives

- Identify the most popular restaurant cuisines based on average monthly orders.
- Compare cuisine performance across different cities.
- Analyse restaurant pricing and customer ratings.
- Examine whether differences in cuisine performance are statistically significant.
- Identify high-potential city and cuisine combinations.
- Develop data-driven business recommendations.

## 3. Dataset Description

The project uses a restaurant-level dataset containing information about:

- Restaurant and city details
- Cuisine categories
- Monthly order volumes
- Average restaurant prices
- Customer ratings

After data cleaning, the analysis contains **1,249 records**.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| SciPy / Statistical methods | Hypothesis testing |
| Jupyter Notebook | Analysis environment |
| GitHub | Project documentation and version control |

## 5. Methodology

The project follows these stages:

1. Cuisine-wise demand analysis.
2. City-wise cuisine comparison.
3. Pricing and rating analysis.
4. Spearman correlation analysis.
5. One-Way ANOVA testing.
6. Tukey HSD post-hoc comparison.
7. Visualisation through charts and heatmaps.
8. Business insights and recommendations.

## 6. Key Findings

### Cuisine Performance

The three leading cuisines by average monthly orders were:

| Cuisine | Restaurant Count | Average Monthly Orders | Median Monthly Orders |
|---|---:|---:|---:|
| Biryani | 115 | 593.07 | 556 |
| North Indian | 191 | 509.59 | 484 |
| Fast Food | 153 | 468.22 | 438 |

Biryani recorded the highest average monthly orders among the analysed cuisines.

### City-wise Opportunities

Some notable city-level results:

| City | Cuisine | Average Monthly Orders |
|---|---|---:|
| Mumbai | Biryani | 750.52 |
| Bengaluru | Biryani | 700.65 |
| Delhi | Biryani | 688.94 |
| Hyderabad | Biryani | 620.00 |
| Chennai | Biryani | 513.92 |

These results suggest that Biryani is a strong category across several major cities.

## 7. Statistical Analysis

Statistical methods were applied to identify significant differences and relationships within restaurant demand, pricing and customer ratings.

### 7.1 Tukey HSD – Cuisine Comparison

A Tukey HSD post-hoc comparison was performed to examine differences in average monthly orders between cuisine groups.

Key findings:

- Biryani showed significantly higher average monthly orders than Bakery.
- Fast Food showed significantly higher average monthly orders than Bakery.
- Some cuisine comparisons did not show statistically significant differences.

### 7.2 Spearman Correlation – Rating and Monthly Orders

Spearman correlation was used to examine relationships between restaurant ratings, pricing, rating counts and monthly orders.

Key findings:

- Restaurant ratings showed a weak negative correlation with monthly orders (-0.121).
- Restaurant price showed an almost negligible relationship with ratings (-0.016).
- Monthly orders had a very weak positive relationship with rating count (0.100).

These results suggest that restaurant ratings alone are not a reliable indicator of monthly demand.

### 7.3 One-Way ANOVA – Price Segment Comparison

A One-Way ANOVA test was conducted to determine whether average monthly orders differ across four restaurant price segments: Budget, Mid-Range, Premium and Luxury.

**Results:**

| Metric | Result |
|---|---:|
| F-statistic | 28.20 |
| P-value | 9.06 × 10⁻¹⁸ |
| Significance level | 0.05 |

**Hypotheses:**

- H₀: Average monthly orders are equal across all four price segments.
- H₁: At least one price segment has a different average monthly order volume.

**Conclusion:**

Since the p-value is significantly below 0.05, the null hypothesis is rejected.

The results indicate statistically significant differences in average monthly order volumes across the four price segments.

A further Tukey HSD post-hoc test can identify which specific price segments differ significantly.

These findings suggest that pricing category is associated with differences in restaurant demand within the analysed dataset.
## 8. Business Recommendations

Based on the analysis:

1. **Strengthen Biryani partnerships:** Prioritise high-performing Biryani restaurants in cities such as Mumbai, Bengaluru and Delhi.
2. **Expand North Indian offerings:** Evaluate opportunities to increase restaurant selection in cities where demand is strong.
3. **Develop Fast Food partnerships:** Focus on restaurants with competitive pricing and strong customer ratings.
4. **Use city-specific strategies:** Avoid applying the same cuisine strategy across every city.
5. **Monitor pricing and ratings:** Evaluate price competitiveness alongside demand and customer satisfaction.
6. **Use data-driven expansion:** Consider restaurant count, average orders, ratings and pricing before making partnership decisions.

## 9. Project Files

### Main Notebook
[Swiggy Capstone Analysis Notebook](Swiggy_Capstone_Analysis.ipynb)

### Analysis Outputs

- [Cleaned Restaurant Dataset](restaurants_clean.csv)
- [Cuisine Analysis](cuisine_analysis.csv)
- [City Cuisine Analysis](city_cuisine_analysis.csv)
- [Final Cuisine Business Insights](final_cuisine_business_insights.csv)
- [Final Business Recommendations](final_business_recommendations.csv)
- [Tukey Cuisine Comparison](tukey_cuisine_comparison.csv)
- [Price Analysis](price_analysis.csv)
- [Rating Analysis](rating_analysis.csv)
- [Top 3 Cuisines by City](top_3_cuisines_by_city.csv)
- [Top City Cuisine Opportunities](top_city_cuisine_opportunities.csv)

### Visualisations

- [City Cuisine Heatmap](city_cuisine_heatmap.png)
- [Swiggy Management Dashboard](swiggy_management_dashboard.png)

## 10. Conclusion

The analysis highlights the importance of cuisine-level and city-level demand patterns in restaurant portfolio planning.

Biryani, North Indian and Fast Food emerged as the leading cuisines by average monthly orders in the analysed dataset. City-level comparisons further indicate that restaurant partnership and expansion strategies should be tailored to local demand.

This project demonstrates how business analytics and statistical methods can support data-driven decision-making in the online food delivery industry.

---

**Project:** Swiggy Restaurant Cuisine, Pricing & City-wise Demand Analysis  
**Category:** Business Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Statistical Analysis and GitHub
## 11. Project Limitations

- The findings are based on the available dataset and may not represent the entire Swiggy restaurant ecosystem.
- Monthly order volumes and ratings are treated as indicators of restaurant performance.
- The analysis identifies associations and patterns but does not establish direct causation.
- Business recommendations should be validated using actual operational and customer data before implementation.
- ## 12. Expected Business Impact

The analysis can support Swiggy in:

- Identifying high-demand cuisine categories.
- Prioritising restaurant partnerships in promising cities.
- Understanding pricing and rating patterns.
- Identifying potential areas for restaurant expansion.
- Supporting data-driven catalogue and market decisions.
- ## 13. How to Run This Project

1. Download or clone this GitHub repository.
2. Open Swiggy_Capstone_Analysis.ipynb using Jupyter Notebook or Google Colab.
3. Install the required Python libraries.
4. Run the notebook cells sequentially.
5. Review the generated CSV files, statistical results and visualisations.

### Required Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- ## 14. Author

**Business Analytics Capstone Project**

**Project:** Swiggy Restaurant Cuisine, Pricing & City-wise Demand Analysis

**Focus Areas:** Business Analytics, Python, Exploratory Data Analysis, Statistical Analysis and Business Strategy.

**GitHub Repository:** https://github.com/bdas006/Swiggy-Capstone-Analysis
