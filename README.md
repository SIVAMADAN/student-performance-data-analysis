# Student Performance Data Analysis

## Project Overview
This project explores student academic performance using Python and data analysis techniques. It analyzes how factors such as study time, absences, previous grades, and other student-related attributes relate to final academic performance.

The analysis uses the **UCI Student Performance Dataset**, containing 395 student records and 33 attributes.

## Objectives
- Explore and understand student performance data.
- Clean and preprocess the dataset.
- Analyze the relationship between study time, absences, and final grades.
- Visualize academic performance using graphs.
- Identify correlations between numerical attributes and final grades.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Dataset
**Source:** [UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)

- Records: 395
- Features: 33
- Target variable: G3 (Final Grade)

## Project Workflow
1. Dataset download and loading.
2. Data exploration and inspection.
3. Missing value and duplicate checks.
4. Data cleaning and preprocessing.
5. Exploratory Data Analysis (EDA).
6. Correlation analysis.
7. Data visualization.
8. Saving cleaned data and analysis results.

## Key Findings
- Average final grade (G3): **10.42**
- Highest final grade: **20**
- Lowest final grade: **0**
- Students meeting the analysis pass threshold (G3 >= 10): **265**
- Students below the threshold: **130**
- G2 had the strongest positive correlation with G3 (**0.905**), followed by G1 (**0.801**).
- Study time had a weak positive correlation with G3 (**0.098**).
- Past failures had a negative correlation with G3 (**-0.360**).

*Note: Correlation does not imply causation. The pass threshold of 10 is used for this project's analysis.*

## Visualizations

### 1. Final Grade Distribution
### 1. Final Grade Distribution
![Final Grade Distribution](01_final_grade_distribution.png)

### 2. Average Grades
![Average Grades](02_average_grades.png)

### 3. Study Time vs Final Grade
![Study Time vs Grade](03_study_time_vs_grade.png)

### 4. Absences vs Final Grade
![Absences vs Grade](04_absences_vs_grade.png)

### 5. Pass and Fail Distribution
![Pass Fail Distribution](05_pass_fail_distribution.png)

### 6. Correlation Heatmap
![Correlation Heatmap](06_correlation_heatmap.png)

## Repository Contents
- `Student_Performance_Data_Analysis_FIXED.ipynb` – Complete project notebook.
- `student_performance_cleaned.csv` – Cleaned dataset.
- `analysis_summary.txt` – Summary of analysis results.
- PNG files – Generated visualizations.

## How to Run
1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Run the notebook cells.
4. View the generated graphs and analysis results.

## Conclusion
This project demonstrates the use of Python for data cleaning, exploratory data analysis, statistical correlation, and visualization. It provides insights into patterns associated with student academic performance.

## Author
**Student Performance Data Analysis Project**
