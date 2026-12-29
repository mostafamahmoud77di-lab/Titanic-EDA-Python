# Titanic: Exploratory Data Analysis & Visualization

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Project Overview
An end-to-end **Exploratory Data Analysis (EDA)** of the Titanic passenger dataset (`891` records) built with **Python (Pandas & Matplotlib)**. The goal is to clean missing data systematically, engineer meaningful features, visualize survival patterns, and quantify correlations with passenger survival.

---

## 🛠️ Tools & Technologies
* **Python 3**
* **Pandas & NumPy:** Data cleaning, missing-value imputation, feature engineering, and aggregations.
* **Matplotlib:** Custom charts, multi-variable comparisons, and correlation visualizations.
* **Google Colab / Jupyter Notebook**

---

## 📊 Key Findings & Insights
* **Overall Survival Rate:** **38.4%** survived (`342` passengers) vs. **61.6%** did not survive (`549` passengers).
* **Gender & Class (`Sex × Pclass`):**
  * **Female:** 1st Class (**97%**), 2nd Class (**92%**), 3rd Class (**50%**).
  * **Male:** 1st Class (**37%**), 2nd Class (**16%**), 3rd Class (**14%**).
* **Title & Age Group:**
  * By title: `Mrs` (**79%**), `Miss` (**70%**), and `Master` (**57%**) led survival rates, while `Mr` stood at **16%**.
  * By age group: **Child** (**58%**) > **Teen** (**43%**) > **Middle** (**38%**) > **Adult** (**36%**) > **Senior** (**23%**).
* **Correlation with Survival (Pearson `r`):**
  * **Strongest Positive Drivers:** `Sex_female` (**+0.54**), `Has_Cabin` (**+0.32**), `Fare` (**+0.26**).
  * **Strongest Negative Drivers:** `Pclass` (**-0.34**), `IsAlone` (**-0.20**).

---

## 📈 Visualizations Included
1. **Overall Survival:** Bar & pie charts comparing survived vs. non-survived counts and shares.
2. **Survival Rate by Gender & Class:** Grouped bar chart highlighting the `Sex × Pclass` gap.
3. **Age Distribution by Outcome:** Overlapping histograms with a median reference line (`26` years).
4. **Fare Distribution by Class:** Log-scale boxplot showing fare spread and outliers.
5. **Survival by Family Size:** Analysis of family group survival rates.
6. **Survival Rate by Title & Age Group:** Horizontal and vertical bar charts comparing social titles and age brackets.
7. **Fare vs. Age by Outcome:** Symlog-scale scatter plot colored by survival outcome.
8. **Correlation Matrix (Pearson):** Heatmap showing linear relationships across all numeric and engineered features.
9. **Correlation with Survival:** Ranked bar chart quantifying each variable's Pearson correlation (`r`) with survival.

---

## 👤 Author
**Mostafa Mahmoud**  
Data Analyst | Python • SQL • Power BI • Tableau • Excel
