# Data Science Internship Projects

A collection of practical Data Science projects developed during my Data Science internship. These projects cover Python programming, data analysis, data visualization, statistical analysis, Tableau dashboards, and machine learning.

## 📌 Projects

### 1. Basic Student Performance Analysis

A Python-based project that analyzes student performance using fundamental Python programming concepts.

**Concepts Covered:**
- Lists and dictionaries
- String and arithmetic operations
- Conditional statements and loops
- User-defined functions
- `break` and `continue`
- Average, highest, and lowest grades
- Pass/Fail classification

---

### 2. Advanced Sales Data Analysis

A sales analysis project demonstrating the use of Python data structures and data science libraries.

**Concepts and Tools Covered:**
- Lists, tuples, sets, and dictionaries
- NumPy and Pandas
- Seaborn and Matplotlib
- Plotly
- Product-wise and region-wise sales analysis
- Sales visualization

---

### 3. Sales Data Dashboard

A sales data analysis and visualization project that prepares data using Python and creates an interactive dashboard using Tableau.

**Work Performed:**
- Data loading and cleaning
- Missing and invalid data handling
- Data type conversion
- Revenue calculation
- Product-wise and region-wise revenue analysis
- Revenue trend analysis
- Top 5 sales days analysis
- Statistical and correlation analysis
- Seaborn and Plotly visualizations
- Tableau dashboard development

**Dashboard Includes:**
- Revenue by Product
- Revenue Over Time
- Revenue by Region
- Top 5 Sales Days by Revenue

#### 📊 Tableau Dashboard

![Sales Data Dashboard](03_Sales_Data_Dashboard/documentation/dashboard_screenshot.png)

The interactive Tableau dashboard provides visual insights into sales revenue across products, regions, and time.

---

### 4. Simple Linear Regression – House Price Prediction

A machine learning project that uses Simple Linear Regression to predict house prices based on the number of rooms.

**Work Performed:**
- Dataset loading and exploration
- Missing value analysis
- Correlation analysis
- Feature and target selection
- Train-test split
- Linear Regression model training
- House price prediction
- Model evaluation
- Actual vs. Predicted visualization
- Regression line visualization
- Regression equation
- Prediction for a new house
- Prediction results export

**Model Evaluation:**
- Mean Squared Error (MSE): `46.6308`
- R² Score: `0.3677`

**Regression Equation:**

`Price = -36.22 + (9.34 × room_num)`

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Tableau
- Git and GitHub

---

## 📂 Repository Structure

```text
Data-Science-Internship-Projects/
│
├── 01_Basic_Student_Performance_Analysis/
│   └── notebook/
│       └── Basic_Student_Performance_Analysis.ipynb
│
├── 02_Advanced_Sales_Data_Analysis/
│   └── notebook/
│       ├── Advanced_Sales_Data_Analysis.ipynb
│       └── iframe_figures/
│
├── 03_Sales_Data_Dashboard/
│   ├── notebook/
│   │   └── Sales_Data_Dashboard.ipynb
│   ├── data/
│   │   └── sales_data.csv
│   ├── output/
│   │   └── cleaned_sales_data.csv
│   └── Sales_Data_Dashboard.twbx
│
└── 04_Simple_Linear_Regression_House_Price/
    ├── notebook/
    │   └── Simple_Linear_Regression_House_Price.ipynb
    ├── data/
    │   └── House_Price.csv
    └── output/
        └── prediction_results.csv
```
