Titanic Dataset - Exploratory Data Analysis (EDA)
Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset to understand passenger characteristics, identify patterns affecting survival, handle missing values, create new features, and perform statistical analysis.

The notebook includes data cleaning, visualization, feature engineering, correlation analysis, and hypothesis testing using Python data science libraries.

Dataset

The project uses the following datasets:

train.csv – Training dataset containing passenger details and survival status.
test.csv – Testing dataset containing passenger details without survival labels.
Key Features
PassengerId
Survived
Pclass
Name
Sex
Age
SibSp
Parch
Ticket
Fare
Cabin
Embarked
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
SciPy

Install required libraries:

pip install pandas numpy matplotlib seaborn scipy
Project Workflow
1. Data Loading
The Titanic training and testing datasets are loaded using Pandas.
2. Data Exploration
Dataset shape
Data types
Summary statistics
Missing value analysis
Duplicate record checking
3. Data Cleaning
Missing values are handled as follows:
Age → Filled with median age
Cabin → Filled with "Unknown"
Embarked → Filled with most frequent value ("S")
4. Univariate Analysis
Visualizations created:
Survival distribution
Age distribution
Fare distribution
Passenger class distribution
Outlier detection using boxplots
5. Bivariate Analysis
6. Relationship analysis between:
Sex vs Survival
Passenger Class vs Survival
Fare vs Survival
Age vs Survival
6. Feature Engineering
Family Size
IsAlone Feature
7. Correlation Analysis
A correlation heatmap is generated to identify relationships among numerical variables.
8. Pair Plot Analysis
Pairwise relationships are visualized using Seaborn pair plots.
9. Statistical Testing
A Chi-Square test is performed to determine whether passenger gender and survival are significantly associated.
chi2, p, dof, expected = chi2_contingency(table)
Visualizations Included
Count Plots
Histograms
Box Plots
Bar Plots
Correlation Heatmap
Pair Plot
Key Insights
Female passengers had a higher survival rate than male passengers.
First-class passengers had better survival chances.
Fare and passenger class influenced survival probability.
Family size showed a relationship with survival.
Statistical testing confirmed a significant association between gender and survival.
Project Structure
Titanic-EDA/
│
├── task5.ipynb
├── train.csv
├── test.csv
└── README.md
How to Run
Clone the repository:
git clone <repository-url>
Navigate to the project folder:
cd Titanic-EDA
Open Jupyter Notebook:
jupyter notebook
Run all cells in task5.ipynb.
Future Improvements
Feature scaling
Advanced feature engineering
Machine Learning model development
Survival prediction using classification algorithms
Hyperparameter tuning
