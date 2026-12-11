Marketing A/B Test Analysis

Business Problem
A company ran an A/B test to see if a new advertisement campaign increased user conversions compared to a control group. The goal was to determine if the ad was statistically significant and to identify the best times of day to run the ads.

The Data
The dataset contains 588,101 users. It includes user IDs, test group (ad vs. psa), conversion status (True/False), total ads seen, and the day/hour they saw the most ads.

Methodology
1. Data Cleaning: Converted the 'converted'  column from strings to binary (1/0) for analysis.
2. Statistical Testing: Ran a Chi-Square test to compare the converion rates of the Ad group vs. the Control (psa) group.
3. Time Optimization: Created a pivot table and a Seaborn heatmap to analyze conversion rates by day of the week and hour of the day.

Results
Ad Group Conversion Rate: 3.07%
Control Group Conversion Rate: 2.22%
P-Value: 1.2527e-09

Conclusion: The ad campaign is statistically significant (p < 0.05) and resulted in a relative lift of 38% over the control group.

Key Insights (Heatmap)
Ads are most effective on early Saturday mornings. There is a strong conversion window on Monday and Tuesday afternoons. Sunday nights also show higher-than-average conversion rates.

Files
'MarketingA_B.ipynb': The python notebook containing the data cleaning, statistical test, and heatmap generation.
'Heatmap' and 'P-Value': Visuals of the conversion rates and the heatmap.
