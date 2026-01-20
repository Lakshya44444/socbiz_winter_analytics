# Winter Analytics Project: India Productivity Analysis

## Overview
This project analyzes productivity trends and economic performance in India using various econometric models and statistical analyses. It combines data from the Penn World Table (PWT), International Labour Organization (ILO), and sector-specific economic indicators to study labor productivity, economic shocks, and their impacts across sectors.

## Project Structure

### Main Analysis
- **WA_lakshya_g_code.ipynb** - Primary Jupyter notebook containing comprehensive analysis including:
  - Data loading and preprocessing (ILO and PWT data)
  - Labor productivity analysis (per worker and per hour metrics)
  - OLS regression models
  - ML model performance evaluation
  - Event study analysis
  - Shock impact and persistence analysis
  - Sector-specific productivity analysis
  - Feature importance analysis

### Data Files

#### Input Data
- **Table14.6_stat_year_book_2014.csv** - Statistical yearbook data for 2014

#### Output/Analysis Results
- **output_per_hour_per_worker.csv** - Hourly labor productivity metrics by time period
- **output_perworker.csv** - Annual labor productivity per worker
- **sector_productivity_betas.csv** - Beta coefficients for sector-level productivity models
- **shock_impact_by_sector.csv** - Impact of economic shocks across different sectors
- **shock_persistence_event_study.csv** - Event study analysis of shock persistence over time
- **ml_model_performance.csv** - Performance metrics for machine learning models
- **ols_productivity_results.csv** - Results from OLS regression models on productivity
- **feature_importance_Elec_growth.csv** - Feature importance rankings for electricity growth predictions

## Key Analyses

### 1. Labor Productivity
- **Per Worker**: Total output divided by number of employed workers (measures employment-based productivity)
- **Per Hour**: Total output divided by total hours worked (measures labor efficiency)

### 2. Economic Shocks
- Identifies productivity shocks using statistical thresholds (sigma = 1.5)
- Analyzes shock persistence across time periods
- Evaluates sector-specific impact variations

### 3. Sector Analysis
- Estimates productivity betas by sector
- Compares relative performance across industries
- Examines differential shock impacts

### 4. Machine Learning Models
- Develops predictive models for productivity metrics
- Evaluates feature importance for economic growth drivers
- Assesses model performance metrics

## Requirements

The analysis uses the following Python libraries:
- pandas
- numpy
- matplotlib
- seaborn
- statsmodels
- scikit-learn (for ML models)

## Data Sources
- **Penn World Table (PWT)** - v11.0 for macroeconomic indicators
- **International Labour Organization (ILO)** - Labor productivity data for India
- **Statistical Yearbook** - Sector and regional economic data

## Usage

1. Open `WA_lakshya_g_code.ipynb` in Jupyter Notebook or VS Code with Jupyter extension
2. Ensure all CSV input files are in the same directory
3. Run cells sequentially to:
   - Load and prepare data
   - Perform statistical analyses
   - Generate visualizations
   - Produce output results

## Output Interpretation

- **CSV outputs** contain numerical results suitable for further analysis or reporting
- **Visualizations** within the notebook show productivity trends, shock patterns, and model diagnostics
- **Statistical tables** provide regression coefficients, significance tests, and model diagnostics

## Notes

- All productivity figures are PPP-adjusted (Purchasing Power Parity)
- Analysis focuses on India's economic data
- Shock detection uses 1.5 standard deviation threshold
- Results should be interpreted in context of data availability and measurement periods
