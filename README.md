# HIES 2024–25: Comprehensive Exploratory Data Analysis

### Exploring Household Socioeconomic Conditions in Pakistan Using Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Visualization-4c72b0)
![Project](https://img.shields.io/badge/Project-Exploratory_Data_Analysis-success)

## Overview

The **Household Integrated Economic Survey (HIES) 2024–25 Comprehensive EDA** project is a data analysis initiative focused on exploring Pakistan's household socioeconomic survey data through Python.

The project brings together multiple Stata dataset files and applies systematic exploratory data analysis techniques to examine dataset structure, data quality, numerical distributions, categorical patterns, missing observations, outliers, and potential imbalances.

The objective is to establish a reliable analytical foundation for deeper socioeconomic investigations into household living conditions, education, health, employment, housing, and economic disparities.

## Objectives

- Consolidate multiple Stata survey modules into an organized analytical workflow.
- Understand dataset dimensions, schemas, variable types, and record structures.
- Identify missing values and evaluate their distribution across variables.
- Investigate duplicate records and potential identifier inconsistencies.
- Generate numerical descriptive statistics and five-number summaries.
- Detect potential numerical outliers using the Interquartile Range (IQR) method.
- Examine categorical distributions, frequency patterns, and class imbalance.
- Visualize numerical distributions, categorical frequencies, and correlations.
- Prepare a foundation for further socioeconomic analysis and statistical investigation.

## Dataset

The project uses HIES 2024–25 survey data supplied in a ZIP archive containing multiple Stata `.dta` files.

The notebook automatically extracts the archive and loads the available Stata files into Pandas DataFrames for individual module-level analysis.

The survey modules may represent different units of observation, such as households, individuals, or specific survey sections.

**Important:** Dataset merging and population-level interpretation require verification of the official questionnaire, codebook, record grain, survey weights, strata, and cluster information.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming and analytical workflow |
| NumPy | Numerical operations and statistical calculations |
| Pandas | Data loading, cleaning, manipulation, and summaries |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Google Colab | Cloud-based notebook execution |
| Stata `.dta` support | Importing survey datasets |

## Project Workflow

### 1. Data Extraction and Loading

- Extract the dataset archive programmatically using Python's `zipfile`.
- Inventory the extracted files.
- Load Stata datasets using Pandas.
- Maintain separate DataFrames for individual survey modules.

### 2. Dataset Overview

- Inspect row and column counts.
- Examine variable names and data types.
- Calculate memory usage.
- Identify duplicate rows.
- Summarize overall data completeness.

### 3. Missing Value Analysis

- Calculate missing-value counts and percentages.
- Identify variables with significant missingness.
- Visualize columns with high missing-value percentages.
- Prepare missing-value summaries for further investigation.

### 4. Duplicate Record Analysis

- Detect exact duplicate rows.
- Calculate duplicate counts and percentages.
- Inspect candidate identifiers.
- Distinguish potential data-quality issues from legitimate repeated records.

### 5. Numerical Descriptive Statistics

Generate statistical summaries for numerical variables, including:

- Minimum
- First Quartile (Q1)
- Median (Q2)
- Third Quartile (Q3)
- Maximum
- Mean
- Standard Deviation
- Valid Observation Count

### 6. Outlier Detection

Apply the Interquartile Range method to screen numerical variables for potential outliers.

The bounds are calculated as:

**Lower Bound = Q1 − 1.5 × IQR**

**Upper Bound = Q3 + 1.5 × IQR**

Observations falling outside these bounds are flagged for further investigation rather than automatically removed.

### 7. Categorical Distribution and Imbalance Analysis

- Analyze categorical and low-cardinality numerical variables.
- Calculate category frequencies.
- Identify majority categories.
- Examine potential class imbalance.
- Prepare distribution summaries for interpretation.

### 8. Exploratory Visualization

Generate visualizations using Matplotlib and Seaborn, including:

- Histograms
- Boxplots
- Categorical frequency plots
- Missingness summaries
- Correlation heatmaps

### 9. Identifier and Survey Weight Inspection

- Inspect candidate household and respondent identifiers.
- Compare identifier uniqueness across survey modules.
- Examine available weight-related datasets.
- Prepare for further survey-aware statistical analysis.

### 10. Exportable Analysis Results

Export analytical summaries into CSV files for further examination, reporting, and visualization.

## Repository Structure

```text
HIES-2024-25-Comprehensive-EDA/
│
├── HIES_2024_25_Comprehensive_Analysis.ipynb
├── Stata-data-1.zip
│
├── hies_eda_outputs/
│   ├── file_inventory.csv
│   ├── dataset_overview.csv
│   ├── column_inventory.csv
│   ├── missing_values_by_column.csv
│   ├── duplicate_summary.csv
│   ├── numeric_five_number_summary.csv
│   ├── iqr_outlier_summary.csv
│   ├── categorical_imbalance_summary.csv
│   └── record_key_check.csv
│
└── README.md
```

*The output directory and its contents are generated when the notebook is executed. The dataset archive is not required to be committed to the repository.*

## Getting Started

### Option 1: Google Colab

1. Upload the notebook to Google Colab.
2. Upload the HIES dataset ZIP archive.
3. Update the ZIP path in the notebook if necessary.
4. Run the notebook cells sequentially.
5. Review the generated summaries and visualizations.
6. Access exported CSV reports in the output directory.

### Option 2: Local Jupyter Notebook

Install the required dependencies:

```bash
pip install numpy pandas matplotlib seaborn jupyter pyreadstat
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and update the ZIP file path and extraction/output directories to match your local environment.

## Analytical Considerations

This project focuses on exploratory data analysis and data-quality assessment.

- Numeric category codes should be interpreted using the official survey codebook.
- Missing values may represent nonresponse, skip patterns, or structurally inapplicable fields.
- Duplicate observations should be evaluated according to the module's record structure.
- Outlier detection identifies unusual observations, not necessarily erroneous data.
- Categorical imbalance should be interpreted in the context of the survey population.
- Survey estimates and socioeconomic comparisons require appropriate sampling weights and survey design information.
- Survey modules should not be merged without verifying their identifiers and units of observation.

## Future Scope

The project can be extended into a deeper socioeconomic analytics pipeline through:

- Household socioeconomic profiling
- Regional and provincial comparisons
- Education and healthcare accessibility analysis
- Housing quality and living standards assessment
- Employment and household income analysis
- Household consumption and expenditure patterns
- Survey-weighted wealth quintile construction
- Multidimensional deprivation index development
- Socioeconomic disparity visualization
- Interactive dashboards for policy-oriented insights

## Author

**Arooba Kinza**

BS Computer Science | Data Science & Analytics

Interested in data-driven problem solving, exploratory analytics, statistical interpretation, and applied machine learning.

## License and Data Usage

The notebook and analysis code may be shared under an appropriate repository license.

The underlying HIES dataset may be subject to separate usage, access, and redistribution restrictions. Verify the dataset's terms before uploading the original data to a public repository.



*This project demonstrates a structured approach to exploratory analysis of large, multi-module socioeconomic survey data using Python's data science ecosystem.*
