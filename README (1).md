# MSCS 634 – Lab 1
## Data Visualization, Preprocessing, and Statistical Analysis

### Student: Farheen Dhanani
### Course: MSCS 634 – Data Mining
### Lab: Lab 1

## Purpose of This Lab
The purpose of this lab is to gain hands-on experience with essential data mining tasks using Python and Jupyter Notebook. The work involves collecting a dataset, exploring it visually, cleaning and preparing it through preprocessing techniques, and performing statistical analysis to understand the underlying patterns.

## Dataset Description
A dataset was selected/created to analyze trends in numerical and categorical features. It was loaded into a Pandas DataFrame and served as the basis for data visualization, preprocessing, and statistical analysis.

## Key Visualizations Produced
### Scatter Plot
Used to show relationships between two numeric variables.

### Histogram
Displayed the frequency distribution of a numerical column.

## Data Preprocessing Performed
### 1. Handling Missing Values
Detected missing values and applied methods such as mean replacement or dropping rows.

### 2. Outlier Detection (IQR Method)
Calculated Q1, Q3, and IQR to identify and remove outliers.

### 3. Data Reduction
Applied sampling and column elimination to reduce dataset size.

### 4. Data Scaling & Discretization
Performed Min-Max scaling, Z-score normalization, and discretization into bins.

## Statistical Analysis Completed
### Dataset Overview
Used .info() and .describe() to summarize data.

### Central Tendency
Calculated mean, median, mode, min, and max.

### Dispersion Measures
Computed range, quartiles, IQR, variance, and standard deviation.

### Correlation Matrix
Used .corr() to analyze relationships between numerical variables.

## Key Insights
- Visualizations helped reveal trends and distributions.
- Preprocessing improved data quality by removing inconsistencies.
- Statistical analysis provided deeper understanding of variability and relationships.

## Challenges & Decisions Made
Challenges included selecting appropriate imputation methods, handling outliers carefully, and learning the Jupyter workflow.

## Repository Structure
```
MSCS_634_Lab_1/
│
├── Lab1.ipynb
├── sales_data.csv
├── Lab1.dox
├── README.md


```

## Conclusion
This lab provided practical experience with core data mining steps—collecting data, exploring it visually, preprocessing, and statistical analysis. These skills are foundational for real-world data analysis and machine learning work.
