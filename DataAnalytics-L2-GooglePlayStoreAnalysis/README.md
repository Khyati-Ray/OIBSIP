# Google Play Store Data Analysis

## Project Overview

This project focuses on analyzing Google Play Store applications and user reviews to understand app performance, ratings, installations, pricing trends, and customer sentiment.

Python libraries are used to clean, process, analyze, and visualize the data to discover meaningful insights and trends.

## Objectives

- Analyze the distribution of apps across different categories.
- Understand app ratings and user preferences.
- Explore the relationship between app size and installations.
- Compare free and paid applications.
- Analyze paid app pricing and estimated revenue.
- Perform sentiment analysis on user reviews.
- Generate interactive visualizations using Plotly.
- Provide data-driven insights and recommendations.

## Datasets

This project uses two datasets:

1. **Google Play Store Apps Dataset** – Contains app details such as category, rating, reviews, size, installs, type, price, and last updated date.
2. **Google Play Store User Reviews Dataset** – Contains user reviews, sentiment labels, sentiment polarity, and subjectivity.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly Express
- TextBlob

## Project Workflow

### 1. Dataset Loading and Initial Inspection
- Loaded both CSV datasets separately.
- Checked dataset shape, columns, data types, missing values, and duplicates.

### 2. Data Cleaning and Preprocessing
- Handled missing values.
- Removed duplicate app records.
- Converted installs and prices into numeric formats.
- Converted app sizes into MB.
- Converted dates into datetime format.
- Cleaned user review data.

### 3. Category Analysis
- Analyzed category-wise app distribution.
- Identified the top 10 app categories.
- Explored highly saturated categories.

### 4. Ratings Analysis
- Analyzed the overall rating distribution.
- Calculated average ratings by category.
- Identified highly and poorly rated categories.

### 5. Size and Installs Analysis
- Explored app size versus installations.
- Analyzed app size versus ratings.
- Studied installation distribution.
- Created scatter plots and correlation analysis.

### 6. Pricing Analysis
- Compared free and paid applications.
- Analyzed paid app price distribution.
- Calculated average price by category.
- Estimated revenue by category.

### 7. Sentiment Analysis
- Preprocessed user reviews.
- Applied TextBlob for sentiment classification.
- Classified reviews into Positive, Negative, and Neutral.
- Analyzed category-wise sentiment distribution.

### 8. Interactive Visualizations
Created interactive Plotly visualizations:

- Top 10 App Categories.
- App Ratings Distribution.
- App Size vs Installs.
- Category-wise User Review Sentiment Analysis.

### 9. Final Insights and Recommendations
Summarized important findings and provided recommendations for app developers based on the analysis.

## Key Findings

1. The FAMILY category has the highest number of applications, with 1,943 apps.
2. The GAME category has the highest total installations, approximately 31.54 billion.
3. The overall average app rating is approximately 4.20.
4. Approximately 92.6% of the analyzed apps are free.
5. TextBlob sentiment analysis identified 19,102 positive, 6,282 negative, and 4,308 neutral reviews.

## Recommendations

- Focus on user feedback and improve app quality.
- Regularly fix bugs and release updates.
- Introduce unique features in highly competitive categories.
- Consider free and premium application strategies.
- Use sentiment analysis to understand customer satisfaction.

## Conclusion

This project provides insights into Google Play Store applications through data cleaning, exploratory data analysis, pricing analysis, and sentiment analysis.

The findings help understand app market trends, user preferences, installation patterns, and customer satisfaction.

Interactive Plotly visualizations make the analysis easier to explore and understand.

---

**Project Type:** Data Analytics

**Language:** Python

**Visualization:** Matplotlib, Seaborn, Plotly

