# Swiggy Restaurant Cuisine, Pricing & City-wise Demand Analysis

### Business Analytics Capstone Project

## 1. Project Overview

This project analyses restaurant-level data to identify cuisine preferences, restaurant demand, pricing patterns and city-wise business opportunities in the online food delivery market.

The objective is to generate actionable business insights that can help Swiggy improve restaurant partnerships, optimise its cuisine portfolio and identify opportunities for expansion across cities.

## 2. Project Objectives

- Identify popular restaurant cuisines based on average monthly orders.
- Compare cuisine performance across different cities.
- Analyse restaurant pricing and customer ratings.
- Examine whether differences in restaurant demand are statistically significant.
- Identify high-potential city and cuisine combinations.
- Develop data-driven business recommendations.

## 3. Dataset Description

The project uses a restaurant-level dataset containing information about:

- Restaurant identification and names.
- City and location details.
- Cuisine categories.
- Monthly order volumes.
- Average restaurant prices.
- Customer ratings and rating counts.
- Restaurant chain information.

**Final analysed dataset:** 1,249 records.

*Note: Verify the final record count against your validated dataset before submission.*

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| SciPy | Statistical hypothesis testing |
| Statsmodels | ANOVA and Tukey HSD |
| Jupyter Notebook | Analysis environment |
| GitHub | Project documentation and version control |

## 5. Methodology

The project follows a structured business analytics approach:

1. Dataset exploration and inspection.
2. Data cleaning and preprocessing.
3. Cuisine-wise demand analysis.
4. City-wise cuisine comparison.
5. Pricing and rating analysis.
6. Spearman correlation analysis.
7. One-Way ANOVA hypothesis testing.
8. Tukey HSD post-hoc comparisons.
9. Data visualisation through charts and heatmaps.
10. Business insights and recommendations.

## 6. Key Findings

### 6.1 Cuisine Performance

The three leading cuisines by average monthly orders were:

| Cuisine | Restaurant Count | Average Monthly Orders | Median Monthly Orders |
|---|---:|---:|---:|
| Biryani | 115 | 593.07 | 556 |
| North Indian | 191 | 509.59 | 484 |
| Fast Food | 153 | 468.22 | 438 |

**Key Insight:**

Biryani recorded the highest average monthly orders among the analysed cuisines, followed by North Indian and Fast Food.

### 6.2 City-wise Opportunities

Some notable city-level results include:

| City | Cuisine | Average Monthly Orders |
|---|---|---:|
| Mumbai | Biryani | 750.52 |
| Bengaluru | Biryani | 700.65 |
| Delhi | Biryani | 688.94 |
| Hyderabad | Biryani | 620.00 |
| Chennai | Biryani | 513.92 |

**Key Insight:**

Biryani demonstrates strong demand across several major cities. This suggests opportunities for city-specific restaurant partnership strategies.

## 7. Statistical Analysis

Statistical methods were applied to identify significant differences and relationships within restaurant demand, pricing and customer ratings.

### 7.1 Tukey HSD – Cuisine Comparison

A Tukey Honestly Significant Difference (HSD) post-hoc comparison was performed to examine differences in average monthly orders between cuisine groups.

**Key Findings:**

- Biryani showed significantly higher average monthly orders than Bakery.
- Fast Food showed significantly higher average monthly orders than Bakery.
- Some cuisine comparisons did not show statistically significant differences.

**Interpretation:**

The findings indicate that demand varies across cuisine categories. These differences can help prioritise restaurant partnerships and catalogue expansion opportunities.

### 7.2 Spearman Correlation – Rating and Monthly Orders

Spearman correlation was used to examine relationships between restaurant ratings, pricing, rating counts and monthly orders.

**Key Findings:**

- Restaurant ratings showed a weak negative correlation with monthly orders (-0.121).
- Restaurant price showed an almost negligible relationship with ratings (-0.016).
- Monthly orders had a very weak positive relationship with rating count (0.100).

**Statistical Interpretation:**

The observed correlations are weak, indicating limited monotonic relationships between the variables examined.

Restaurant ratings alone may therefore be insufficient to explain differences in monthly order volumes. Other factors, such as cuisine preferences, location, pricing and restaurant availability, may also influence demand.

Correlation does not establish causation.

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

Since the p-value (9.06 × 10⁻¹⁸) is significantly below the 0.05 significance level, the null hypothesis is rejected.

The results indicate statistically significant differences in average monthly order volumes across the four restaurant price segments.

The ANOVA establishes that at least one price segment differs from the others. A subsequent Tukey HSD test was conducted to identify the specific pairwise differences.

These findings suggest that restaurant price segments are associated with variations in monthly demand within the analysed dataset.

### 7.4 Tukey HSD – Price Segment Post-hoc Analysis

Following the significant One-Way ANOVA result, the Tukey HSD test was performed to identify which specific restaurant price segments differ in average monthly orders.

**Price Segment Summary:**

| Price Segment | Restaurant Count | Average Monthly Orders |
|---|---:|---:|
| Budget | 584 | 320.22 |
| Mid-Range | 687 | 373.88 |
| Premium | 272 | 266.50 |
| Luxury | 64 | 196.08 |

**Key Findings:**

- Five out of six pairwise comparisons showed statistically significant differences.
- Budget and Mid-Range restaurants differed significantly.
- Budget and Premium restaurants differed significantly.
- Budget and Luxury restaurants differed significantly.
- Mid-Range and Premium restaurants differed significantly.
- Mid-Range and Luxury restaurants differed significantly.
- Luxury and Premium restaurants did not show a statistically significant difference (p = 0.0685).

**Business Interpretation:**

Mid-Range restaurants recorded the highest average monthly orders (373.88), followed by Budget restaurants (320.22).

Premium and Luxury restaurants recorded lower average order volumes.

These results suggest that Swiggy could prioritise partnerships with Mid-Range and Budget restaurants while developing targeted strategies for Premium and Luxury categories.

The findings describe associations within the analysed dataset and should not be interpreted as proof that pricing alone causes differences in order volumes.

## 8. Business Recommendations

Based on the cuisine analysis, city-wise demand patterns, pricing analysis, customer ratings and statistical findings, the following recommendations are proposed.

### 8.1 Strengthen High-Demand Cuisine Partnerships

Prioritise partnerships with high-performing Biryani restaurants in cities such as Mumbai, Bengaluru and Delhi, where the analysis indicates strong demand.

### 8.2 Expand North Indian Cuisine Availability

Evaluate opportunities to increase North Indian restaurant partnerships in cities showing strong order volumes.

### 8.3 Develop Fast Food Partnerships

Expand Fast Food partnerships by identifying restaurants that offer competitive pricing, consistent customer ratings and attractive menu options.

### 8.4 Implement City-Specific Expansion Strategies

Develop individual restaurant partnership strategies for each city rather than applying a uniform expansion model.

### 8.5 Optimise Restaurant Pricing Strategies

Use price-segment analysis to understand differences in average monthly orders.

Mid-Range restaurants recorded the highest average monthly orders, followed by Budget restaurants. Swiggy could explore targeted promotional campaigns and value-oriented restaurant partnerships while monitoring Premium and Luxury segment performance.

### 8.6 Improve Customer Experience Monitoring

Monitor customer ratings, rating counts and order volumes together. Since the observed relationship between ratings and monthly orders is weak, ratings should not be used as the sole indicator of restaurant performance.

### 8.7 Adopt Data-Driven Expansion Decisions

Before expanding restaurant partnerships, evaluate:

- Average monthly orders.
- Cuisine popularity.
- City-wise restaurant availability.
- Average price for two.
- Customer ratings and rating counts.
- Statistical differences between price segments.

**Overall Recommendation:**

Swiggy should adopt a city-specific, cuisine-focused and price-aware restaurant partnership strategy. Combining demand analysis with statistical evidence can help identify expansion opportunities, improve restaurant portfolio planning and support better business decisions.

## 9. Limitations and Future Scope

### Limitations

- The dataset may not represent Swiggy's actual internal business data.
- Monthly order volumes and restaurant ratings may not fully capture seasonal demand or changing customer preferences.
- Customer income, delivery time, discount utilisation and customer retention data were not available.
- The analysis identifies statistical associations but does not establish causal relationships.
- Some restaurant and cuisine categories may have limited observations, which can affect comparisons.

### Future Scope

- Incorporate time-series forecasting to predict future restaurant demand.
- Develop predictive models to estimate restaurant order volumes.
- Analyse customer segmentation and purchasing behaviour.
- Evaluate the impact of discounts, delivery time and promotional campaigns.
- Build an interactive Power BI dashboard for ongoing business performance monitoring.

These improvements could provide deeper insights into restaurant performance and support more effective business decision-making.

## 10. Project Files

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

## 11. Conclusion

The analysis highlights the importance of cuisine-level and city-level demand patterns in restaurant portfolio planning.

Biryani, North Indian and Fast Food emerged as the leading cuisines by average monthly orders in the analysed dataset. City-level comparisons further indicate that restaurant partnership and expansion strategies should be tailored to local demand.

The price-segment analysis also identified statistically significant differences in average monthly orders, with Mid-Range restaurants recording the highest average order volume.

This project demonstrates how Python-based data analysis, statistical testing and data visualisation can transform restaurant-level information into actionable business insights.

The findings provide a framework for identifying high-demand cuisines, evaluating price segments and prioritising city-specific restaurant partnership opportunities. Overall, the project highlights the role of business analytics in supporting evidence-based decision-making in the online food delivery industry.

## 12. How to Run This Project

1. Download or clone this GitHub repository.
2. Open `Swiggy_Capstone_Analysis.ipynb` using Jupyter Notebook or Google Colab.
3. Install the required Python libraries.
4. Run the notebook cells sequentially.
5. Review the generated CSV files, statistical results and visualisations.

### Required Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## 13. Author

**Business Analytics Capstone Project**

**Project:** Swiggy Restaurant Cuisine, Pricing & City-wise Demand Analysis

**Category:** Business Analytics

**Focus Areas:** Python, Exploratory Data Analysis, Statistical Analysis, Data Visualisation and Business Strategy.

**GitHub Repository:** https://github.com/bdas006/Swiggy-Capstone-Analysis
