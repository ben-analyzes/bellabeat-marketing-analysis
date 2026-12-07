# Bellabeat Marketing Analysis

**Google Data Analytics Capstone Project — Case Study 2**

## Project Overview

This project explores smart-device usage data to identify patterns in daily activity and sleep behavior. The goal is to use these findings to develop high-level marketing recommendations for Bellabeat, a wellness company focused on health products for women.

The **Bellabeat app** was selected as the focus product because its wellness features connect with the activity and sleep behaviors explored in this analysis.

## Business Task

As a junior data analyst on Bellabeat's marketing analytics team, the task was to analyze non-Bellabeat smart-device usage data, identify trends in consumer activity and wellness habits, and apply relevant insights to Bellabeat's marketing strategy.

The analysis focused on three questions:

1. What trends exist in smart-device usage?
2. How could these trends apply to Bellabeat customers?
3. How could these trends influence Bellabeat's marketing strategy?

## Tools

- Python
- pandas
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Data Source

The analysis used the **FitBit Fitness Tracker Data** made available by Mobius on Kaggle. The dataset contains personal fitness-tracker information from Fitbit users, including daily activity and sleep measurements.

The case-study guide identifies the dataset as CC0 public domain.

The data was collected in 2016 and represents a small, voluntary sample of users.

## Data Preparation

Two daily activity files covering March 12–May 12, 2016, were combined into one dataset. The sleep dataset was cleaned separately.

Key preparation steps included:

- Inspecting the datasets for missing values and duplicate records.
- Removing three confirmed exact duplicate sleep records.
- Converting date columns to datetime format.
- Investigating conflicting activity records on April 12, 2016, and documenting the decision to retain records from the second dataset.
- Combining the daily activity datasets and validating the results.
- Exporting the prepared datasets for analysis.

The final prepared datasets contained:

- **Daily activity:** 1,373 records across 35 participants.
- **Sleep:** 410 records across 24 participants.

## Analysis

The analysis explored:

- Descriptive statistics for daily activity and sleep.
- Weekly activity patterns based on average steps and distance.
- Weekly sleep patterns based on average sleep duration and time in bed.
- Relationships between daily steps, activity minutes, and recorded calories.
- Relationships between sleep duration, daily steps, and recorded calories.

## Key Findings

- **Daily activity:** Saturday had the highest average daily step count (approximately 7,752), while Sunday had the lowest (approximately 6,607).
- **Sleep patterns:** Average recorded sleep duration was approximately 419 minutes per day. Sunday had the highest average, while Thursday had the lowest.
- **Steps and calories:** Daily steps had a moderate positive correlation with recorded calories (r = 0.580).
- **Activity and calories:** Very active minutes had the strongest positive correlation with recorded calories (r = 0.594).
- **Sleep and activity:** Sleep duration had very weak correlations with daily steps (r = -0.190) and recorded calories (r = -0.032) in the matched observations.


## Visualizations

### 1. Average Daily Steps by Day of the Week

![Average Daily Steps by Day of the Week](Visualizations/Average%20Daily%20Steps%20by%20Day%20of%20the%20Week.png)

### 2. Average Sleep Duration by Day of the Week

![Average Sleep Duration by Day of the Week](Visualizations/Average%20Sleep%20Duration%20by%20Day%20of%20the%20Week.png)

### 3. Correlation Between Activity Minutes and Calories

![Correlation Between Activity Minutes and Calories](Visualizations/Correlation%20Between%20Activity%20Minutes%20and%20Calories.png)

### 4. Correlation Between Sleep and Daily Activity

![Correlation Between Sleep and Daily Activity](Visualizations/Correlation%20Between%20Sleep%20and%20Daily%20Activity.png)

### 5. Relationship Between Daily Steps and Calories

![Relationship Between Daily Steps and Calories](Visualizations/Relationship%20Between%20Daily%20Steps%20and%20Calories.png)


## Marketing Recommendations

Based on the findings, three high-level recommendations were developed for the Bellabeat app:

1. **Encourage activity throughout the week:** Introduce personalized weekly activity challenges and gentle reminders to encourage consistent engagement.
2. **Promote sleep awareness and healthy routines:** Highlight sleep insights, bedtime reminders, and weekly sleep summaries.
3. **Encourage activity through personalized wellness insights:** Use personalized activity summaries and progress tracking to help users understand their daily movement patterns.

## Limitations

- The dataset contains a small, voluntary sample of Fitbit users and may not represent the broader population or Bellabeat customers.
- The data was collected in 2016 and may not reflect current consumer behavior or technology.
- The sleep analysis covers 24 participants, compared with 35 participants in the daily activity dataset.
- Participants contributed different numbers of daily records.
- Correlation does not establish causation.

The findings should therefore be treated as exploratory. More recent and diverse data, including Bellabeat app engagement data, would help evaluate the recommendations.

## Project Files

- `Notebooks/` — Jupyter Notebook containing the analysis.
- `Visualizations/` — Charts created during the analysis.
- `README.md` — Project overview, findings, and recommendations.

