# getting-and-cleaning-data-project
# Getting and Cleaning Data Course Project

This repository contains the files for the Coursera Getting and Cleaning Data course project using the UCI HAR Dataset.

## Files
- `run_analysis.R`: R script that downloads/reads the UCI HAR dataset, merges training and test sets, extracts mean and standard deviation measurements, applies descriptive activity and variable names, and writes `FinalData.txt`.
- `CodeBook.md`: Describes the source dataset, cleaning transformations, identifiers, and variables.
- `README.md`: Explains the repository structure and how the script works.

## How to Run
1. Open R or RStudio with the `dplyr` package installed.
2. Run `source("run_analysis.R")`.
3. The script generates `FinalData.txt` with the average of each variable for each subject and activity.
