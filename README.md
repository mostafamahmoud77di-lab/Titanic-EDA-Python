# Titanic: Exploratory Data Analysis & Visualization

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Project Overview
An end-to-end **Exploratory Data Analysis (EDA)** of the Titanic passenger dataset (`891` records) built with **Python (Pandas & Matplotlib)**. The objective is to systematically clean missing data, engineer meaningful demographic and socioeconomic features, uncover survival drivers, evaluate anomalies, and establish a transparent rule-based baseline.

---

## 🛠️ Tools & Technologies
* **Python 3**
* **Pandas & NumPy:** Data cleaning, missing-value imputation, feature engineering, IQR outlier detection, and aggregations.
* **Matplotlib:** Custom exploratory visualizations, multi-variable comparisons, and correlation heatmaps.
* **Google Colab / Jupyter Notebook**

---

## 🧹 Data Cleaning & Feature Engineering
1. **Duplicate Check:** Confirmed `0` duplicate rows in the dataset.
2. **Missing Value Handling:**
   * `Age` (`19.87%` missing — 177 rows): Imputed using the **median grouped by `Sex × Pclass`**, alongside an `Age_Imputed` boolean flag to preserve transparency.
   * `Embarked` (`0.22%` missing — 2 rows): Imputed with the **mode**.
   * `Cabin` (`77.10%` missing — 687 rows): Transformed into two analytical features — `Has_Cabin` (binary indicator) and `Deck` (first character extracted) — before dropping the raw column.
3. **Engineered Features:**
   * `Title`: Extracted from passenger names (`Mr`, `Miss`, `Mrs`, `Master`, `Rare`).
   * `FamilySize`, `IsAlone`, & `FamilyGroup`: Calculated total family members onboard and grouped into **Solo (1)**, **Small (2–4)**, and **Large (5+)**.
   * `AgeGroup`: Binned passenger ages into logical brackets (`Child`, `Teen`, `Adult`, `Middle`, `Senior`).

---

## 📊 Key Findings & Insights
* **Overall Survival Rate:** **38.4%** survived (`342` passengers) vs. **61.6%** did not survive (`549` passengers).
* **Gender Disparity:** Females achieved a **74.2%** survival rate compared to **18.9%** for males (`r = +0.54`).
* **Socioeconomic Class (`Pclass`):** 1st Class (**63.0%**) → 2nd Class (**47.3%**) → 3rd Class (**24.2%**).
* **Compounding Effect (`Sex × Pclass`):**
  * **Female:** 1st Class (**97%**) | 2nd Class (**92%**) | 3rd Class (**50%**).
  * **Male:** 1st Class (**37%**) | 2nd Class (**16%**) | 3rd Class (**14%**).
* **Title & Age Group:**
  * By title: `Mrs` (**79%**), `Miss` (**70%**), `Master` (**57%**), `Rare` (**35%**), and `Mr` (**16%**).
  * By age group: **Child** (**58%**), **Teen** (**43%**), **Middle** (**38%**), **Adult** (**36%**), and **Senior** (**23%**).
* **Family Size Impact:** Small families (2–4 members) recorded the highest survival rate (**57.9%**), outperforming solo travelers (**30.4%**) and large families (5+, **16.1%**).
* **Cabin & Port Signals:** Passengers with a recorded cabin survived at **66.7%** vs. **30.0%** without. Cherbourg (`55.4%`) outperformed Southampton (`33.9%`), largely driven by a higher share of 1st-class passengers.

---

## 📈 Visualizations & Visual Insights

### 1. Overall Survival Distribution
![Overall Survival](images/01_overall_survival.png)
> **Insight:** Only **38.4%** (342) of passengers survived, while **61.6%** (549) did not.

---

### 2. Survival Rate by Gender & Passenger Class
![Survival by Gender and Class](images/02_survival_by_gender_class.png)
> **Insight:** Females had a decisive survival advantage across every class — **97%** (1st Class) and **92%** (2nd Class), compared to only **14%** for 3rd Class males.

---

### 3. Age Distribution by Outcome
![Age Distribution](images/03_age_distribution.png)
> **Insight:** The median passenger age is **26 years**. Children under 10 show a notably higher survival proportion relative to young adults aged 20–30.

---

### 4. Fare Distribution by Class (Log Scale)
![Fare Distribution by Class](images/04_fare_by_class.png)
> **Insight:** Ticket fares vary dramatically by class with substantial outliers in 1st Class, reinforcing the strong socioeconomic divide.

---

### 5. Survival by Family Size
![Survival by Family Size](images/05_survival_by_family_size.png)
> **Insight:** Small families (2–4 members) achieved the highest survival rate, peaking at family size 4 before dropping sharply for larger families (5+).

---

### 6. Survival Rate by Title & Age Group
![Survival by Title and Age Group](images/06_survival_by_title_age_group.png)
> **Insight:** Titles reflecting women and children (`Mrs` **79%**, `Miss` **70%**, `Master` **57%**) dominate survival rates, while `Mr` sits at **16%**.

---

### 7. Fare vs. Age by Outcome
![Fare vs Age](images/07_fare_vs_age.png)
> **Insight:** Higher-fare passengers cluster heavily among survivors across almost all age brackets.

---

### 8. Feature Correlation Matrix (Pearson)
![Correlation Matrix](images/08_correlation_matrix.png)
> **Insight:** Highlights collinear relationships such as `FamilySize` with `SibSp`/`Parch`, and strong inverse relationships between `Pclass` and `Fare` / `Has_Cabin`.

---

### 9. Correlation of Each Variable with Survival
![Correlation with Survival](images/09_correlation_with_survival.png)
> **Insight:** Being female (`+0.54`), having a recorded cabin (`+0.32`), and paying a higher fare (`+0.26`) are the strongest positive predictors; lower class (`-0.34`) and traveling alone (`-0.20`) are the strongest negative drivers.

---

## 🧪 Anomaly Check & Rule-Based Baseline
* **Outliers (IQR):** `33` age outliers (`3.7%`) and `116` fare outliers (`13.0%`).
* **Anomalies Flagged:**
  * `15` zero-fare tickets (`£0`) — likely crew/guests or recording gaps worth verifying.
  * `3` legitimate luxury suite tickets priced at `£512.33` (kept, not removed).
* **Simple Rule-Based Baseline:**
  * Majority class (*everyone dies*): **61.6%** accuracy.
  * Rule 1 (*female → survives*): **78.7%** accuracy.
  * Rule 2 (*female in Class 1–2 or child*): **79.1%** accuracy.

---

## 🚀 Recommendations & Next Steps
### Analytical
1. **Do not drop `Age` / `Cabin` blindly:** Keep the imputation flag and `Has_Cabin` feature, because missingness itself carries signal.
2. **Use engineered features:** Leverage `Title`, `FamilySize`, and `AgeGroup` in future modeling to capture patterns hidden in raw columns.
3. **Handle skewed `Fare`:** Apply a log transform or binning before training linear models.
4. **Next step — ML Modeling:** Build a classification model (Logistic Regression / Random Forest) and benchmark against the **~79%** rule-based baseline using cross-validation, precision/recall, and a confusion matrix.

### Business & Safety Planning
* **Equalize access to safety resources** across service tiers rather than tying evacuation access to ticket class or deck location.
* **Design group evacuation plans** to assist large families and keep groups together.
* **Prioritize vulnerable groups** (children and elderly passengers aged 60+, who survived at only `22.7%`).
* **Improve passenger data quality** with mandatory capture at booking to prevent massive gaps (`77%` missing cabins, `20%` missing ages).

---

## ⚠️ Limitations
* Observational, historical data from a single event — correlations are **not causal**.
* Dataset represents a **sample of 891 passengers**, not the full manifest.
* Median imputation reduces variance in `Age` and may understate its true effect.
* Rule-based accuracy was evaluated on the same data used to design the rules (no train/test split), so it represents an optimistic baseline.

---

## 👤 Author
**Mostafa Mahmoud**  
Data Analyst | Python • SQL • Power BI • Tableau • Excel
