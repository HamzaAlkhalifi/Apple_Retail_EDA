# Apple Exploratory Data Analysis

**NOTE: This dataset is not based on real **Apple Inc.** data. 
source: https://www.kaggle.com/datasets/amangarg08/apple-retail-sales-dataset

## Objectives:
1. Under what category are most of the product sold, and which one earned the highest avg. revenue.
2. Revenue trend over time of the best 5 selling product. 
3. Where are most of the revenue coming from.
4. Under which quarter of the year revenue is the highest
5. Is there any linear relationship between features
6. What features can affect revenues if any

## Answers:
1. There is a high demand on **Accessories** and as it shows it is selling the best, but the highest avg. is **Tablets** and it comes at fourth place on demanding 
<img src="./img/category_count_&_avg_revenue.png">

2. Cause the most on demand are **Accessories**, the highest total revenues are all **AirPods**
<img src="./img/revenue_trend.png">

3. The most earning avg. revenue country per day is **USA**, but by the city is **Abu Dhabi**
<img src="./img/highest_cities_avg.png">

4. No answer due to the fact that this data is synthetic 
<img src="./img/annual_revenue_perQ.png">

5. Yes, the higher the price of the product or quantity the higher the revenue 
<img src="./img/correlations_heatmap.png">

6. Country, city and store name dose not have direct impact on revenue, but the product it self and the category it belongs to has a high impact
<img src="./img/anova_test.png">

## To View JupyterLab File:
- install uv 
```bash
pip install uv 
```
- initialize and install dependencies
```bash
uv sync 
```
- change virtual environment 
```bash
source .venv/bin.activate 
```
- start jupyter lab
```bash 
jupyter lab 
```

## Tools:
- jupyter lab 
- pandas 
- scipy
- matplotlib 
- seaborn 

## Process
#### Importing 
- Importing needed dependencies for EDA and reading dataset files 
- Merging all the files to one pandas Dataframe
#### Data Cleaning 
- Dealing with missing data
- Data formatting and changing data type if needed 
- Removing duplicates if there is any 
#### Data Exploration 
1. Descriptive Analysis:
  - Summarize main characteristics of the data 
  - Visualize data 
  - Find patterns
2. Diagnostic Analysis:
  - Correlation analysis 
  - Hypothesis testing 
