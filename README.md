<h1>Employee Burnout Analysis</h1>

An exploratory data analysis and feature-preparation project focused on understanding employee burnout patterns using workforce, work-arrangement, resource-allocation, and mental-fatigue data.

The notebook explores relationships between employee characteristics and Burn Rate, visualizes patterns across different groups, prepares categorical variables for analysis, applies Principal Component Analysis (PCA), and creates training and testing partitions for a subsequent predictive-modeling stage.

Project scope: The current notebook performs data exploration and preprocessing. It prepares a PCA-transformed dataset and train/test split, but does not train or evaluate a burnout prediction model. No predictive accuracy or model-performance claim is made.

Project Highlights
Inspected dataset structure, column types, descriptive statistics, missing values, duplicate records, and unique category values.
Removed the Employee ID field from the analysis.
Converted Date of Joining to a datetime field.
Imputed missing values in Resource Allocation, Mental Fatigue Score, and Burn Rate using their respective column means.
Explored numerical distributions and relationships using correlation analysis and visualizations.
Compared Burn Rate and Mental Fatigue Score across employee designations and gender.
Examined workforce characteristics such as gender, company type, and work-from-home availability.
Encoded categorical variables using LabelEncoder.
Applied PCA with a 95% variance-retention threshold.
Split the PCA-transformed data into training and testing partitions.
Dataset
The notebook uses an employee burnout dataset with 22,750 records and the following fields:

Column	Description
Employee ID	Employee identifier; removed before analysis
Date of Joining	Employee joining date
Gender	Employee gender category
Company Type	Company classification (for example, Product or Service)
WFH Setup Available	Whether a work-from-home setup is available
Designation	Employee designation level/category
Resource Allocation	Resource allocation measure
Mental Fatigue Score	Mental fatigue measure
Burn Rate	Target measure explored in the notebook
Dataset setup
The notebook loads the dataset using pandas.read_excel(). Place the dataset file in the notebook's working directory and update the path in the data-loading cell if necessary.

Example:

burnoutDf = pd.read_excel("employee_burout.xlsx")
If your source dataset is a CSV file, use pd.read_csv() instead:

burnoutDf = pd.read_csv("employee_burout.csv")
The dataset is not included in this repository. Add the appropriate dataset source and usage/licensing information before publishing or redistributing the data.

Technologies & Libraries
Language: Python
Data manipulation: Pandas, NumPy
Data visualization: Matplotlib, Seaborn, Plotly
Machine learning / preprocessing: Scikit-learn
Environment: Jupyter Notebook / Google Colab
Repository Structure
Employee-Burnout-Analysis/
│
├── EmployeesBurnoutProject.ipynb   # Exploratory analysis and preprocessing
├── employee_burout.xlsx            # Add the dataset locally; not included
└── README.md
The dataset filename shown above is an example. Use the actual filename and path in your notebook.

Workflow
Load the data — import the employee dataset into a Pandas DataFrame.
Inspect and validate — review dimensions, data types, descriptive statistics, missing values, duplicates, and category distributions.
Clean the data — remove the employee identifier, convert the joining date, and fill selected numerical missing values with column means.
Explore the data — calculate correlations and visualize distributions and group-wise patterns.
Encode categorical features — transform Gender, Company Type, and WFH Setup Available into numeric labels.
Prepare features and target — select the input columns and use Burn Rate as the target variable.
Reduce dimensionality — apply PCA using a 95% explained-variance threshold.
Split the data — create training and testing partitions using a 75:25 split and random_state=10.
PCA and Data Split
In the notebook's current run:

Stage	Result
Original selected feature count	6
PCA components retained	4
PCA variance threshold	95%
Training records	17,062
Testing records	5,688
Train/test split	75% / 25%
PCA reduced the selected feature representation from six columns to four components while meeting the configured variance-retention threshold. These figures describe preprocessing, not predictive model performance.

Installation
Create and activate a virtual environment if you are running the notebook locally, then install the required libraries:

pip install pandas numpy matplotlib seaborn plotly scikit-learn openpyxl jupyter
Run the Project
Option 1: Google Colab
Upload EmployeesBurnoutProject.ipynb to Google Colab.
Upload the dataset to the Colab session or mount Google Drive.
Update the dataset path in the data-loading cell.
Run the notebook cells in order.
Option 2: Run locally
git clone <your-repository-url>
cd <your-repository-folder>
pip install pandas numpy matplotlib seaborn plotly scikit-learn openpyxl jupyter
jupyter notebook
Open EmployeesBurnoutProject.ipynb, update the dataset path, and run the cells from top to bottom.

Important Notes & Potential Improvements
The notebook uses LabelEncoder for categorical inputs. For a production predictive pipeline, consider an appropriate encoder such as one-hot encoding for nominal categories.
Fit preprocessing transformations on the training data only, then apply the fitted transformations to the test data to avoid data leakage.
Consider whether Date of Joining should be transformed into useful tenure-related features rather than excluded from the selected model inputs.
Validate the dataset's missing-value strategy and investigate whether missingness itself carries useful information.
Add a regression model (for example, Linear Regression, Random Forest Regressor, or Gradient Boosting) if the goal is to predict Burn Rate.
Evaluate any future model using suitable regression metrics such as MAE, RMSE, and R² on a held-out test set.
Review the notebook for compatibility with current NumPy versions; older aliases such as np.int and np.float may need to be replaced with int, float, or explicit NumPy dtypes.
Disclaimer
This project is intended for educational and analytical purposes. Burn Rate and mental-fatigue indicators should not be treated as definitive clinical or employee-health assessments. Any workplace use should account for privacy, consent, fairness, context, and appropriate human oversight.

Author Imad Aiman

GitHub: Imad-Aiman
