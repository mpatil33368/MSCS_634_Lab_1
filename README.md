# MSCS 634 -- Lab 1

## Data Visualization, Data Preprocessing, and Statistical Analysis using Python

### Student Information

**Name:** Mona\
**Course:** MSCS 634 -- Data Mining\
**Assignment:** Lab 1 -- Data Visualization, Preprocessing, and
Statistical Analysis

------------------------------------------------------------------------

# Overview

The purpose of this lab is to apply fundamental data analysis,
preprocessing, and visualization techniques using Python within a
Jupyter Notebook environment. The lab demonstrates how raw data can be
explored, cleaned, and analyzed to extract meaningful insights.

Using the Superstore Sales dataset, several data science techniques were
implemented including data visualization, handling missing values,
outlier detection, data reduction, data scaling, and statistical
analysis.

------------------------------------------------------------------------

# Dataset

The dataset used in this lab is **Superstore Sales Data**, which
contains information about retail transactions such as orders,
customers, products, sales amount, shipping details, and geographic
regions.

### Key Attributes

-   Order ID
-   Order Date
-   Ship Date
-   Customer Name
-   Segment
-   Country
-   City
-   State
-   Region
-   Category
-   Sub-Category
-   Product Name
-   Sales

The dataset was loaded into a Pandas DataFrame for further analysis.

------------------------------------------------------------------------

# Technologies Used

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn

------------------------------------------------------------------------

# Data Visualization

Several visualization techniques were used to understand the dataset:

-   Scatter Plot -- Relationship between order records and sales values.
-   Line Plot -- Sales trend over time.
-   Bar Chart -- Comparison of total sales across product categories.
-   Histogram -- Distribution of sales values.
-   Box Plot -- Detection of potential outliers in sales.
-   Pie Chart -- Sales proportion by region.

### Key Insights

-   Sales distribution is uneven with some orders contributing
    significantly higher values.
-   Certain product categories generate more revenue compared to others.
-   Sales patterns vary across different periods.

------------------------------------------------------------------------

# Data Preprocessing

### Handling Missing Values

Missing values were detected using:

df.isnull().sum()

Forward filling was used to handle missing data:

df.ffill(inplace=True)

### Outlier Detection

Outliers were detected using the **Interquartile Range (IQR)** method
and removed to ensure more accurate analysis.

### Data Reduction

Data reduction techniques used: - Sampling of dataset rows - Removal of
less relevant columns

### Data Scaling and Discretization

Sales values were normalized using **Min-Max Scaling**, and continuous
values were categorized into **Low, Medium, and High** sales ranges.

------------------------------------------------------------------------

# Statistical Analysis

### Dataset Overview

Dataset structure and summary statistics were explored using:

df.info()\
df.describe()

### Central Tendency

The following were calculated: - Minimum - Maximum - Mean - Median -
Mode

### Dispersion Measures

To understand variability: - Range - Quartiles - Interquartile Range
(IQR) - Variance - Standard Deviation

### Correlation Analysis

A correlation matrix was generated to identify relationships between
numerical variables.

------------------------------------------------------------------------

# Challenges Encountered

-   Converting date format (DD/MM/YYYY) correctly during preprocessing.
-   Managing missing values while maintaining dataset integrity.
-   Detecting and handling outliers appropriately.

------------------------------------------------------------------------

# Repository Structure

MSCS_634_Lab_1 │ ├── Lab1_Data_Analysis.ipynb ├── superstore_sales.csv │
├── screenshots │ ├── dataset_preview.png │ ├── scatter_plot.png │ ├──
histogram.png │ ├── missing_values.png │ ├── outlier_detection.png │ ├──
scaling_results.png │ ├── statistical_summary.png │ └──
correlation_matrix.png │ └── README.md

------------------------------------------------------------------------

# Conclusion

This lab demonstrated practical data analysis using Python. It
emphasized the importance of data visualization, preprocessing, and
statistical analysis for understanding datasets before applying advanced
data mining or machine learning techniques.
