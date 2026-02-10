# Prodigy InfoTech – Data Science Internship  
## Task 02: Exploratory Data Analysis (EDA) on Titanic Dataset

### 📌 Task Overview
This task focuses on performing data cleaning and exploratory data analysis (EDA) on the Titanic dataset to understand patterns, relationships, and trends that influenced passenger survival.

The objective was to:
- Clean the dataset
- Handle missing values
- Perform univariate and bivariate analysis
- Visualize insights using plots

---

### 📊 Dataset Information
- Source: Kaggle – Titanic Dataset
- Files used:
  - train.csv
  - test.csv

The training dataset contains passenger details along with survival labels.

---

### 🛠 Tools & Libraries Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

### 🔍 Steps Performed

#### 1. Data Loading
- Loaded dataset using Pandas
- Inspected structure using `.info()` and `.head()`

#### 2. Data Cleaning
- Handled missing values:
  - `Age` filled using median
  - `Embarked` filled using mode
- Dropped `Cabin` column due to excessive missing values

#### 3. Exploratory Data Analysis (EDA)
- Survival count analysis
- Survival comparison by:
  - Gender
  - Passenger class
- Age distribution analysis
- Correlation heatmap for numerical features

---

### 📈 Key Insights
- Female passengers had a significantly higher survival rate
- Passengers in higher classes (1st class) were more likely to survive
- Fare and passenger class showed correlation with survival
- Majority passengers were between 20–40 years of age

---

### ✅ Conclusion
EDA helped uncover important survival patterns in the Titanic dataset and provided a strong foundation for further machine learning modeling.

---

### 📁 Repository Structure

