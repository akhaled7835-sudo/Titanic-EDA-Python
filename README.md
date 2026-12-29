# Titanic Exploratory Data Analysis (EDA) 🚢🐍

A comprehensive **Exploratory Data Analysis (EDA)** project using **Python** to inspect the Titanic dataset, diagnose data quality issues, uncover correlations, and generate an automated HTML profiling report.

![Titanic Profiling Report](Py.png)

## 🎯 Problem Statement
Working with a raw dataset of **891 passengers** and **12 variables** (5 numeric, 4 categorical, and 2 text), the data contained **866 missing cells** and **11 data quality alerts**. The goal of this project is to systematically inspect the dataset, diagnose missing values and distributions, and identify key factors correlated with passenger survival (such as **Gender** and **Passenger Class**) before building any predictive model.

## 🛠️ Tech Stack & Workflow
* **Python (Google Colab):** Core environment for analysis and visualization.
* **`Pandas` (`Titanic Project.ipynb`):** Data loading (`train.xlsx`), shape verification (`891 rows × 12 columns`), feature encoding (`Gender_num`), and correlation analysis.
* **`Matplotlib` & `Seaborn`:** Visualizing survival distribution across passenger classes (`Pclass`).
* **`WordCloud`:** Extracting and visualizing the most frequent passenger names and titles.
* **`ydata_profiling` (`ProfileReport`):** Generating an interactive automated HTML report covering overview statistics, variable distributions, interactions, correlations, and missing values.

## 💡 Key Findings
* **Strong Gender Correlation:** Survival and gender showed a notable correlation coefficient of **`0.54`**, confirming that gender was a major factor in survival probability.
* **Data Quality Diagnosis:** Automatically flagged all **866 missing cells** and **11 alerts**, providing a clear roadmap for data cleaning and preprocessing prior to Machine Learning modeling.

## 🖼️ Code & Visualization Preview
![Python EDA Code & Plot](pyt.png)

## 📂 Project Files
* `Titanic Project.ipynb`: Full Python notebook containing the EDA workflow and automated report code.
* `Py.png`: Automated `ydata_profiling` overview report screenshot.
* `pyt.png`: Data loading, plotting, and survival analysis preview.
