# Exploratory-Data-Analysis_thiranix_internshiptask3
Exploratory Data Analysis (EDA) project using the Iris dataset with statistical summaries, correlation analysis, visualizations, and key insights to identify patterns and trends in flower species classification.
# 🌸 Exploratory Data Analysis (EDA) Project – Iris Dataset

## 📊 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Iris dataset to identify patterns, trends, correlations, and important features affecting flower species classification.

The goal is to use statistical summaries and visualizations to better understand the dataset and generate meaningful insights for future predictive modeling.

## 🎯 Objectives

- Analyze the dataset using descriptive statistics
- Identify patterns and relationships among features
- Detect correlations between variables
- Find outliers and data distribution trends
- Present insights in a structured and understandable format

## 🛠️ Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📁 Dataset Information

The Iris dataset contains 150 flower records with the following features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Species

Target Classes:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

This dataset is commonly used for data analysis and machine learning practice.

## 🔍 EDA Process Performed

### 1. Dataset Overview

- Checked dataset shape, columns, and structure
- Reviewed statistical summary using `describe()`
- Verified data types using `info()`

### 2. Data Cleaning

- Checked for missing values
- Removed duplicate records
- Verified dataset consistency

### 3. Species Distribution Analysis

- Analyzed class balance using countplot
- Verified equal distribution among species

### 4. Correlation Analysis

- Used heatmap to identify relationships between numerical features
- Found strong correlation between petal features

### 5. Pairplot Visualization

- Compared all features visually across species
- Observed clear separation of Iris-setosa

### 6. Outlier Detection

- Used boxplots to detect unusual values
- Minor outliers observed in Sepal Width

### 7. Scatter Plot Analysis

- Studied the relationship between Sepal Length and Petal Length
- Identified positive correlation patterns

## 📈 Visualizations Included

- Countplot
- Heatmap
- Pairplot
- Boxplot
- Scatter Plot
- Histogram

## 💡 Key Insights

- Petal Length and Petal Width are the strongest features for species classification
- Iris-setosa is clearly separable from the other species
- Iris-versicolor and Iris-virginica show slight overlap
- The dataset is balanced and clean with minimal preprocessing required
- Minor outliers exist in Sepal Width but do not significantly affect analysis
- Petal features are more influential than sepal features

## 🚀 Conclusion

This project successfully performed Exploratory Data Analysis on the Iris dataset using Python visualization and statistical tools.

The analysis helped uncover important feature relationships and species patterns, providing a strong foundation for machine learning model development.

This project demonstrates analytical thinking, data exploration skills, and effective data storytelling.

## 🔗 Future Scope

This project can be extended by:

- Building predictive machine learning models
- Applying classification algorithms
- Hyperparameter tuning
- Model deployment using Streamlit or Flask
