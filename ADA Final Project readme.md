# ADA Final Project: NHANES Hypertension Analysis
Final project for Advanced Data Analysis (ADA) 

## Project Description  
This repository includes the R Markdown file used to analyze NHANES data for the ADA final project.  
This repository contains the R Markdown workflow used to complete the ADA Final Project using NHANES 2021–2023 data. 
The analysis evaluates whether BMI category, high cholesterol, and diabetes are associated with hypertension among U.S. adults using complex survey methods.
The project includes data cleaning,recoding,missingness evaluation, survey-weighted regression modeling, diagnostic assessments, predicted probabilities, and visualization tools (flowchart, DAG, ROC curve).

## Files Included  
R code ADA final project.Rmd: The complete R Markdown analysis pipeline
Merged dataset.sav: Includes the Data set
README.md: This file

## What the Code Does  

#Chunk 1 – Setup

Sets global knitr options so code and output show up the way we want (`echo = TRUE`).

#Chunk 2 – Install and load packages

Installs the R packages used in the project (only really needed the first time you run the file)

Loads all the packages for data wrangling, survey work, imputation, modeling, tables, and graphics (e.g., `tidyverse`, `haven`, `survey`, `srvyr`, `mice`, etc.).

#Chunk 3 – Load NHANES datasets and Select variables

Reads the merged NHANES exam/lab file from a local path into an object called `Merged dataset.sav`.

#Chunk 4 – Catagorize BMI

Converts the NHANES BMI variable to numeric and creates standard BMI categories (Underweight, Normal, Overweight, Obese).

Uses case_when() to assign categories based on WHO cut-points.

Converts the categories into a factor and sets Normal as the reference group for regression.

#Chunk 5 – Recode Variables
Recodes age, gender, and race into clean numeric/factor variables for analysis.

Creates binary diabetes, hypertension, and high-cholesterol variables by converting NHANES codes (1 = Yes, 2 = No, 7/9 = missing).

Converts each condition into factors labeled “Yes/No,” and generates a numeric 0/1 version for hypertension.

Ensures all key covariates and exposures are standardized for modeling.

#Chunk 6 – Extracts NHANES survey design variables

Extracts NHANES survey design variables (PSU, strata, and sample weights) from the raw dataset.

Merges these design variables into your cleaned dataset (nhanes_recode) using the unique participant ID SEQN.

This step is required so later analyses (e.g., weighted regression) correctly account for NHANES’ complex survey design.

#Chunk 7 – Check missingness

Selects all variables used in the analysis, including outcomes, exposures, covariates, and survey design fields.

Calculates the number of missing values for each variable.

Calculates the percentage of missing values for each variable.

Reshapes results into tidy tables so you can easily review missingness and identify variables needing imputation or exclusion.

#Chunk 8 – complete-case analytic dataset with valid MEC weights

Creates a complete-case dataset by keeping only participants with no missing values in the outcome, exposures, covariates, and survey design variables.

Ensures PSU, strata, and MEC weights are present so NHANES’ complex survey structure is valid for analysis.

Filters out records with non-positive MEC weights, which NHANES recommends removing since they cannot be used for weighted analyses.

Produces a clean dataset (nhanes_cc) ready for complete-case modeling.

#Chunk 9 – Build NHANES survey design object

Creates a survey design object required for properly analyzing NHANES’ complex sampling structure.

Specifies the primary sampling units (PSU), strata, and MEC sample weights so estimates are nationally representative.

Sets nest = TRUE to correctly handle NHANES’ nested stratified design.

Uses the complete-case dataset (nhanes_cc) as the input for all weighted analyses.

#Chunk 10 – Primary survey-weighted logistic regression

Fits a survey-weighted logistic regression predicting hypertension using BMI category, cholesterol status, diabetes, and demographic covariates.

Uses the NHANES survey design object so results are nationally representative and variance estimates are correct.

Outputs adjusted odds ratio estimates (after exponentiation), standard errors, and p-values for each predictor.

#Chunk 11 – Adjusted ORs and 95% CIs

This chunk calculates the adjusted odds ratios (ORs) and their 95% confidence intervals (CIs) from the logistic regression model model_htn. 
The regression coefficients (log-odds) are extracted and exponentiated to produce ORs. 
The confidence intervals are also exponentiated to correspond to the OR scale. Finally, the results are combined into a table for easy interpretation.

#Chunk 12 – #Diagnostics
#Multicollinearity (VIF on unweighted glm)

Fits an unweighted logistic regression (glm_unweighted) predicting Hypertension_num from key covariates.

Uses car::vif() to calculate Variance Inflation Factors (VIFs) to detect multicollinearity among predictors.

High VIF values indicate predictors are highly correlated, which could affect model stability.

#Chunk 13– #Discrimination: ROC & AUC

Assesses the model’s ability to discriminate between participants with and without hypertension.

Calculates predicted probabilities for each participant and uses them to generate a ROC curve.

Computes the Area Under the Curve (AUC) to quantify model performance: higher values indicate better discrimination.

Visualizes the ROC curve to show the trade-off between sensitivity and specificity.

#Chunk 14 – Predicted Probabilities

Estimate predicted probabilities of hypertension for specific hypothetical individuals.

Creates a dataset varying BMI categories while holding other variables constant (cholesterol = No, diabetes = No, age = 60, gender = Female, race = Non-Hispanic White).

Uses the fitted model to calculate predicted probability of hypertension for each BMI category.

Results allow comparison of risk across BMI categories under standardized conditions.

#Chunk 15 – Descriptive Table 

Create a descriptive table showing the characteristics of participants, stratified by hypertension status.

Prepares the dataset by recoding variables for readability and labeling them with descriptive names (e.g., “Sex” for Gender, “BMI category” for BMI_cat).

Produces a table that includes Age, Sex, Race/ethnicity, BMI category, Diabetes, High cholesterol, and Hypertension, showing distributions separately for those with and without hypertension.

  
## Author  
 Name: Eyerusalem Zewde  
 Course: Advanced Data Analysis (ADA)  