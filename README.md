# Titanic EDA Analysis

## 📌 Overview
This project performs *Exploratory Data Analysis (EDA)* on the Titanic dataset to uncover insights, patterns, and relationships that influenced passenger survival.  
The analysis is part of an internship task and uses *Python, Pandas, Matplotlib, and Seaborn* for statistical and visual exploration.

---

## 📂 Dataset
We used the *Kaggle Titanic dataset*, specifically the train.csv file.  
The dataset contains passenger details such as age, gender, ticket class, and survival status.

*Source:* [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)

---

## 📊 Steps Performed
1. *Data Inspection*
   - Used .info() and .describe() to understand data structure and statistics.
   - Identified missing values: Age (~19.8%), Cabin (~77.1%).

2. *Data Cleaning*
   - Handled missing values where necessary.
   - Checked and addressed outliers in the Fare column.

3. *Visual Analysis*
   - Survival count by gender.
   - Survival distribution by passenger class.
   - Age distribution and its relation to survival.
   - Fare distribution and survival relationship.
   - Correlation heatmap.

4. *Statistical Insights*
   - Females had higher survival rates than males.
   - Higher passenger classes had better chances of survival.
   - Fare positively correlated with survival.
   - Age showed minimal correlation with survival.

---

## 📌 Key Findings
- Dataset has *891 entries*; significant missing data in Age and Cabin.
- *38%* passengers survived, *62%* did not.
- Females and first-class passengers had the *highest survival rates*.
- Third-class males had the *lowest survival rates*.
- Fare had a mild positive correlation with survival; age was less influential.

---

## 📄 Files in Repository
- Titanic_EDA.ipynb — Jupyter Notebook with code and outputs.
- data/train.csv — Dataset used for analysis.
- Titanic_EDA_Findings.pdf — PDF report with findings and summary.
- README.md — Project documentation.
