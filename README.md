Task 1 – Twitter Data Import and Cleaning Using Power Query
Project
Social Media Sentiment Analysis and Brand Insights Dashboard
Internship
CodeOrbit Tech – Power BI Internship
Objective
The objective of this task was to import the Twitter sentiment dataset into Microsoft Power BI, inspect its structure, and prepare the data for reliable analysis and visualization using Power Query.
Dataset Overview
The source archive contains two CSV files:
- twitter_training.csv – 74,682 source records
- twitter_validation.csv – 1,000 source records
The training file contains four fields: Tweet_ID, Entity, Sentiment, and Tweet_Content. The sentiment labels in the source data are Positive, Negative, Neutral, and Irrelevant.

The Power BI cleaning workflow for this task focused on the training dataset used for the dashboard.
Data Preparation and Cleaning
The following preparation steps were carried out in Power Query:
1. Imported twitter_training.csv into Power BI using the Text/CSV connector.
2. Confirmed that the first row contained data rather than column headings, and retained the records as data.
3. Renamed the generic imported fields to meaningful names: Tweet_ID, Entity, Sentiment, and Tweet_Content.
4. Checked and assigned suitable data types: whole number for Tweet_ID and text for the remaining fields.
5. Applied text-cleaning operations to the text columns to remove unwanted non-printable characters and leading/trailing spaces.
6. Inspected the columns for missing or blank values, with particular attention to Tweet_Content.
7. Reviewed duplicate records at the full-row level rather than removing records solely because Tweet_ID values repeat.
Source Data Quality Observations
A separate inspection of the original training CSV found:
Check	Finding
Source records	74,682
Columns	4
Null values in Tweet_Content	686
Blank-string values in Tweet_Content	172
Exact duplicate full rows	2,700
Distinct sentiment labels	4


These figures describe the original source CSV before cleaning. The final row count depends on the exact missing-value and duplicate-removal actions applied in Power Query. Repeated Tweet_ID values were not treated as duplicates by themselves.
Outcome
The dataset was imported and structured in Power Query with meaningful column names, appropriate data types, and text-cleaning preparation. This prepared the data for the sentiment distribution, entity-level comparisons, KPI cards, and other visuals developed in Task 2.
Deliverable
- Power BI project file (.pbix) containing the Power Query steps.
- This data-cleaning summary document.
