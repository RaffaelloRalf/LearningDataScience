# Remote Work Preferences of Developers – Stack Overflow 2017 Survey

## LearningDataScience - Repository in order to provide projects tasks


## Installation
This project was developed using Python 3.8+ and the following libraries:

`pip install pandas numpy matplotlib scikit-learn xgboost`

Note: Most libraries are included in the Anaconda distribution. xgboost may need to be installed separately.

## Project Motivation
What influences developers’ preferences for remote work? With remote work became a norm in tech , I wanted to understand how developers felt about it back in 2017 — and what shaped their choices. The analysis aims to answer:

**1. What factors influence developers' remote work preferences?**

**2. Which technologies are most commonly used by experienced developers?**

**3. What do developers prioritize when evaluating job opportunities?**
The project follows the CRISP-DM methodology, focusing on data understanding, preparation, and modeling in this case

## File Descriptions
- BlogProject.ipynb: Jupyter Notebook containing the full analysis, visualizations and modeling as html
- BlogProject 1.html: Jupyter Notebook containing the full analysis, visualizations and modeling as html
- survey_results_public.csv: Raw survey data used for analysis
- survey_results_schema.csv: Schema file providing descriptions of each column in the dataset

## How to Interact With This Project
This project is not interactive, but showcases a part of a data science workflow:

### Key Steps:
- Data Understanding: Exploration of missing values and relevant columns
- Data Preparation: Imputation of missing values, encoding of categorical variables
- Modeling: Classification using XGBoost to predict remote work preferences

### Results Summary (back in 2017, today it might be different):
- Remote Work: Most developers work remotely occasionally; only ~10% are fully remote
- Technology Usage: JavaScript, C#, SQL, .NET Core, AngularJS, Node.js are popular

### Modeling Performance:
Model: XGBoost Classifier
Accuracy: ~49.4%
F1 Score: ~45.5%
Insights: Good performance on major classes; poor on minority classes due to imbalance. Optimizations in data prepration recommended

## Licensing, Authors, Acknowledgements
- Author: Rafael Heinrich
- Data Source: Stack Overflow Developer Survey 2017
- Acknowledgements:
  - Udacity Data Science Nanodegree materials
  - Stack Overflow community
