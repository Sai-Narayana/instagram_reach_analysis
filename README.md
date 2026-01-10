# Instagram Impressions Analysis and Prediction

This project focuses on analyzing Instagram post performance using data analytics and basic machine learning techniques. The goal is to understand how different engagement metrics such as likes, comments, shares, hashtags, and profile visits contribute to overall post impressions and follower growth.

Using real Instagram data, the project performs exploratory data analysis (EDA), visualization, correlation analysis, and builds insights that help content creators and marketers improve their reach and engagement.

---

## Objectives

- Analyze factors affecting Instagram post impressions  
- Understand user engagement patterns  
- Visualize relationships between impressions and engagement metrics  
- Measure follower conversion rate from profile visits  
- Gain insights for improving social media performance  

---

## Dataset

- Source: Instagram Data (CSV file)
- Total Records: 119 posts
- Features include:
  - Impressions
  - Likes, Comments, Shares, Saves
  - Profile Visits and Follows
  - Impressions from Home, Hashtags, Explore, and Other
  - Captions and Hashtags

---

## Technologies & Libraries Used

- **Python**
- **NumPy** – Numerical computations
- **Pandas** – Data cleaning and manipulation
- **Matplotlib & Seaborn** – Data visualization
- **Plotly Express** – Interactive visualizations
- **WordCloud** – Text visualization for captions and hashtags
- **Scikit-learn** – Machine learning utilities

---

## Exploratory Data Analysis (EDA)

- Checked for missing values and data types
- Analyzed distributions of impressions from:
  - Home
  - Hashtags
  - Explore
- Visualized impressions sources using pie charts
- Generated word clouds for:
  - Captions
  - Hashtags

---

## Key Visualizations

- Distribution plots for impressions sources
- Pie chart showing impressions contribution from different sources
- Scatter plots showing relationships between:
  - Impressions vs Likes
  - Impressions vs Comments
  - Impressions vs Shares
- Trendline analysis using linear regression

---

## Correlation Analysis

Correlation with **Impressions**:

- From Explore – Strong positive correlation
- Follows – Strong positive correlation
- Likes – High positive correlation
- Saves & Profile Visits – Moderate correlation
- Comments – Very low correlation

This analysis helps identify which metrics most influence post reach.

---

## Conversion Rate Analysis

- Calculated follower conversion rate from profile visits
- **Conversion Rate ≈ 41%**
- Analyzed relationship between profile visits and followers gained using scatter plots

---

## Insights & Conclusion

- Impressions from the **Explore page** have the highest impact on total reach
- Likes and follows strongly influence impressions
- Hashtags contribute moderately to impressions
- High profile visits lead to significant follower growth
- Data-driven content strategies can significantly improve engagement

---

## Project Type

- Machine Learning (Basic)
- Data Analysis & Visualization
- Exploratory Data Analysis (EDA)

---

## Future Enhancements

- Build a regression model to predict impressions
- Add NLP-based sentiment analysis on captions
- Deploy insights as a dashboard
- Use advanced ML models for engagement prediction

---

## Author

Developed as a Machine Learning and Data Analytics project using Python.
