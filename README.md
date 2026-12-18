1. Setup & Data Loading: Installs pandas and seaborn, imports standard data science libraries (numpy, pandas, matplotlib, seaborn), and loads the CSV file (374 rows, 10 columns).
2. Data Inspection & Cleaning: Reviews the dataset structure, summary statistics, and data types (head, tail, shape, columns, describe, info), and verifies there are zero missing values (isnull().sum()) or duplicate rows (duplicated().sum()).
3. Statistical Aggregations:
	• Calculates average sleep duration grouped by Occupation.
	• Calculates average stress level grouped by Gender.
	• Counts category frequencies for BMI Category.
	• Computes a Pearson correlation matrix across Sleep Duration, Quality of Sleep, Physical Activity Level, and Stress Level.
4. Data Visualization: Generates 7 charts (barplot, countplot, heatmap, pie, scatterplot, histplot, and boxplot) to visualize occupation sleep differences, gender stress gaps, BMI distributions, variable correlations, activity vs. sleep quality, age distribution, and stress by BMI.
