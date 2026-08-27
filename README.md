About This Project

This project performs data preprocessing on an Employee dataset.

The main goal is to clean and prepare the data for machine learning.

What This Notebook Does
Question 1 — Data Exploration
Loads the dataset
Checks the dataset structure
Finds unique values
Performs statistical analysis
Renames columns
Question 2 — Data Cleaning
Finds missing values
Replaces age 0 with NaN
Treats missing values
Removes duplicate rows
Finds outliers
Question 3 — Data Analysis
Filters people with age greater than 40 and salary less than 5000
Plots age vs salary
Counts people from each place
Creates visual charts
Question 4 — Data Encoding
Converts categorical values into numerical values
Uses Label Encoding
Uses One-Hot Encoding
Question 5 — Feature Scaling
Applies StandardScaler
Applies MinMaxScaler
Libraries Used
pandas
numpy
matplotlib
scikit-learn
Dataset
pd.read_csv()        → Read CSV file
head()               → Show first rows
info()               → Dataset information
describe()           → Statistics
unique()             → Unique values
isnull()             → Find missing values
fillna()             → Fill missing values
drop_duplicates()    → Remove duplicates
value_counts()       → Count values
replace()            → Replace values
LabelEncoder()       → Convert text to numbers
get_dummies()        → One-Hot Encoding
StandardScaler()     → Standardize data
MinMaxScaler()       → Scale data from 0 to 1

The Employee dataset is used for this project.

Conclusion

After completing these steps, the raw data is cleaned, analyzed, encoded, and scaled, making it more suitable for machine learning.

Raw Data → Explore → Clean → Analyze → Encode → Scale
