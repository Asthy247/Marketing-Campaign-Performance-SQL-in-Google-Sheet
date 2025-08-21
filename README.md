# Marketing-Campaign-Performance-SQL-in-Google-Sheet

# Project Overview
This project demonstrates practical data analysis and transformation using SQL-like queries within Google Sheets to derive actionable insights from a real-world marketing campaign performance dataset. It showcases proficiency in data manipulation, visualization, and the ability to extract meaningful conclusions from raw data, essential skills for a Data Scientist.

The primary goal is to analyze key marketing metrics such as Clicks, Impressions, Conversion Rate, ROI, and Engagement Score to understand campaign effectiveness across various types and channels.

**Skills Demonstrated**

SQL (Google Sheets QUERY() Function): Advanced use of SELECT, WHERE, SUM, AVG, GROUP BY, ORDER BY, and calculated fields for data extraction, filtering, and aggregation.

**Data Analysis & Interpretation**: Ability to derive insights, identify trends, and make data-driven observations.

**Data Visualization:** Creation of clear and impactful charts within Google Sheets to communicate findings effectively.

**Data Cleaning & Transformation:** Practical application of functions like TRIM() (if used) and handling potential errors (e.g., division by zero).

**Data Documentation:** Creation of a "Code Book" for variable definitions and a "Source & Download" sheet for data provenance.

**Business Acumen**: Understanding of key marketing metrics and translating analytical results into actionable business recommendations.

**Google Sheets Proficiency:** Demonstrating mastery of Google Sheets as a powerful analytical tool.

# Key Marketing Metrics Analyzed

**Clicks:** Number of times an advertisement was clicked.

**Impressions**: Total number of times an advertisement was displayed/viewed.

**Conversion Rate:** Percentage of leads/impressions that converted into desired actions (e.g., 0.080%).

**ROI (Return on Investment)**: Profitability of the campaign (e.g., 5.01).

**Engagement Score:** A score (1-10) measuring campaign engagement.

**CTR (Click-Through Rate)**: Percentage of impressions that result in a click (e.g., 4.84%).

**Campaign Type:** Category of the marketing campaign (e.g., Display, Email, Influencer, Search, Social Media).

**Channel Used:** Platform used for the campaign (e.g., Google Ads, Facebook, Website, YouTube, Instagram).

# Dataset Source
The dataset used for this analysis is the "Marketing Campaign Performance Dataset" from Kaggle.

**Dataset Link:** https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset

# Project Structure (Google Sheet Tabs)
The accompanying Google Sheet is organized into the following tabs:

**Source & Download:** Provides information about the dataset, its origin, and a direct link for download.

**Code Book:** A data dictionary defining each variable (column) in the dataset, enhancing clarity and understanding.

**marketing_campaign_dataset:** The raw, untouched imported dataset.

**Marketing_Analysis**: Contains the SQL QUERY() formulas and the resulting tables, demonstrating data extraction and transformation.

**Dashboard**: A summary sheet featuring key visualizations (charts) and high-level insights derived from the analysis, along with actionable recommendations.

# Key Findings
The analysis yielded several key insights, presented through three analytical tables and two descriptive bar charts:

# Analytical Tables:
# Total Clicks and Impressions by Campaign Type:

**SQL Query**:

=QUERY('marketing_campaign_dataset'!A:Z, "SELECT C, SUM(L), SUM(M) WHERE C IS NOT NULL GROUP BY C LABEL C 'Campaign Type', SUM(L) 'Total Clicks', SUM(M) 'Total Impressions'", 1)



<img width="701" height="224" alt="image" src="https://github.com/user-attachments/assets/ebd9da62-efa2-4164-bb1a-ae38f6588762" />



**Results:** This table summarizes total clicks and impressions for five campaign types. It shows impressions in the hundreds of millions (e.g., Display: 220,074,756 impressions) and clicks in the tens of millions (e.g., Display: 22,030,979 clicks), indicating broad reach with varying engagement.

**Insight:** Impressions are consistently high across all campaign types, while clicks, though lower, are relatively uniform, suggesting broad reach with varying levels of direct user interaction.

# Campaigns with High Engagement Score and Calculated CTR:

**SQL Query:**

=QUERY('marketing_campaign_dataset'!A:Z, "SELECT C, N, L, M, (L/M)*100 WHERE N > 7 AND M > 0 LABEL C 'Campaign Type', N 'Engagement Score', L 'Clicks', M 'Impressions', (L/M)*100 'CTR (%)'", 1)


**Results:** This extensive table (up to 9,445 rows) identifies specific campaigns with an Engagement Score above 7. It details their Clicks, Impressions, and Click-Through Rate (CTR) (e.g., one campaign shows 321 Clicks, 6,628 Impressions, and a 4.84% CTR), allowing for granular analysis.


**Insight:** This granular view pinpoints high-performing campaigns based on engagement and CTR, providing a basis for deeper dives into successful strategies.


# Average Conversion Rate and Average ROI by Channel Used:

**SQL Query:**

=QUERY('marketing_campaign_dataset'!A:Z, "SELECT K, AVG(O), AVG(P) WHERE K IS NOT NULL GROUP BY K LABEL K 'Channel Used', AVG(O) 'Avg Conversion Rate', AVG(P) 'Avg ROI'", 1)



<img width="705" height="212" alt="image" src="https://github.com/user-attachments/assets/a099e0c1-7bdf-4827-af43-2b0e220d9407" />


**Results**: This table displays the average Conversion Rate (e.g., Email: 0.08028%) and average ROI (e.g., Email: 4.996) for various marketing channels.


**Insight**: Average ROI is consistently strong across all channels (around 5.00), despite average conversion rates being relatively low (around 0.08%), suggesting efficient campaign spend.


# Key Visualizations (Dashboard):

# Bar Chart: Total Clicks and Total Impressions by Campaign Type

**Visualization:** This chart visually compares the hundreds of millions of Impressions (red bars) against the tens of millions of Clicks (blue bars) for each campaign type.

<img width="1224" height="520" alt="image" src="https://github.com/user-attachments/assets/f4d2fd00-879c-46b9-8db7-6553af086755" />


**Insight:** Impressions significantly outweigh clicks, highlighting the scale of exposure versus direct engagement, with Impressions showing more consistency across campaign types.


# Bar Chart: Average Conversion Rate and Average ROI by Channel Used

<img width="1244" height="487" alt="image" src="https://github.com/user-attachments/assets/1be0a7f2-02d8-4d93-b0fb-a8a390b7d6ad" />


**Visualization**: This chart shows the Average ROI (red bars, around 5.00) is significantly higher than the Average Conversion Rate (blue bars, around 0.08%) across channels like Email, Google Ads, Website, Facebook, YouTube, and Instagram.


**Insight:** Average ROI remains remarkably uniform across all channels, despite low conversion rates, indicating efficient campaign spend.

# Project Recommendations
Based on the key findings, here are actionable recommendations for optimizing marketing campaign performance:

**Optimize Click-Through Rates (CTR):** While impressions are consistent, investigate campaign types (e.g., Email, Social Media) with relatively lower clicks. Focus on A/B testing different call-to-actions, ad creatives, and audience targeting to boost CTR and improve engagement.


**Enhance Conversion Strategies**: Despite strong ROI, conversion rates are low. Explore strategies to incrementally boost conversion rates across all channels, such as A/B testing landing page designs, refining ad copy for stronger conversion intent, and optimizing the post-click user experience.


**Leverage High-Engagement Insights**: Utilize the granular data from high-engagement campaigns (Engagement Score > 7) to identify common characteristics, messaging strategies, or audience segments that drive superior performance. Replicate these successful elements across other campaigns and channels.


**Monitor Channel-Specific Opportunities**: While ROI is consistent, continuous monitoring for subtle shifts in average conversion rates and ROI for each channel can reveal emerging opportunities or areas needing attention. This could involve investing more in channels showing slight upward trends or re-evaluating underperforming ones.


# Conclusion
This "Marketing Campaign Performance" project effectively demonstrates a comprehensive analytical workflow, from initial data ingestion and SQL-based transformation to advanced insights and actionable recommendations. By systematically analyzing campaign data, visualizing key metrics, and providing a clear data dictionary, this project showcases robust skills in data analysis, SQL, visualization, and strategic thinking. The derived insights offer tangible value, enabling data-driven decisions to optimize marketing spend, enhance campaign effectiveness, and ultimately drive business growth. This serves as a strong foundation for continued data exploration and performance improvement.

# Live Google Sheet
Explore the live, interactive Google Sheet directly:
https://docs.google.com/spreadsheets/d/1vRlgULGZWpmk4wLlTX7oG78lMJRU6CBdfS53vxa7w_8/edit?gid=1098658337#gid=1098658337


# Usage (Replicating the Project)

**To replicate this analysis:**

Download the dataset from the Kaggle link provided above.

Import the CSV into a new Google Sheet (rename the tab to marketing_campaign_dataset).

Create new sheets named Marketing_Analysis, Code Book, Source & Download, and Dashboard.

Copy the content from the respective sections of this project into your new sheets.

Verify column mappings in your QUERY() formulas on the Marketing_Analysis tab.

Observe the dynamic results and explore further with your own QUERY() variations!
