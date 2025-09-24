# Data Cleaning and Preprocessing using Titanic Dataset

This repository demonstrates exploratory data analysis (EDA), data cleaning, and preprocessing techniques using the famous Titanic dataset.

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Data Cleaning & Preprocessing](#data-cleaning--preprocessing)
- [Results & Insights](#results--insights)
- [References](#references)

## Overview

The goal of this project is to guide users through the steps of cleaning and preprocessing real-world data using the Titanic dataset. This includes:
- Generating summary statistics
- Visualizing data distributions and relationships
- Identifying missing values and outliers
- Making basic feature-level inferences

## Installation

1. Clone this repository:
    ```bash
    git clone https://github.com/Sriharikj/Data-Cleaning-and-Preprocessing-using-Titanic-Dataset.git
    cd Data-Cleaning-and-Preprocessing-using-Titanic-Dataset
    ```

2. Install required Python packages:
    ```bash
    pip install pandas matplotlib seaborn plotly
    ```

## Usage

1. Place the Titanic dataset CSV file (`titanic.csv`) in the project directory.
2. Run the EDA script:
    ```bash
    python eda_titanic.py
    ```
   Or open the script in Jupyter Notebook for interactive exploration.

## Exploratory Data Analysis (EDA)

The EDA script performs the following steps:
- Loads the Titanic dataset
- Generates summary statistics (mean, median, std, etc.)
- Plots histograms and boxplots for numeric features
- Visualizes feature relationships using pairplots and correlation matrix
- Identifies missing values and outliers
- Shows survival rate by gender and class

**Sample Visualizations:**
- Distribution of Age, Fare, and other numeric features
- Survival rates grouped by gender and passenger class
- Correlation between numeric features

## Data Cleaning & Preprocessing

Further steps (not shown in the EDA script) may include:
- Imputing missing values
- Encoding categorical variables
- Feature engineering

## Results & Insights

Based on the analysis, you can make basic inferences such as:
- Which groups had a higher survival rate
- Which features are most correlated with survival
- Any anomalies or patterns in the data



Feel free to contribute or open issues for suggestions and improvements!
