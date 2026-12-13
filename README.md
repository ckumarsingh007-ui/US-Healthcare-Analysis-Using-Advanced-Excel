
# US Healthcare Data Analysis | Advanced Excel & Power Query

## 1. Project Overview

The US Healthcare Data Analysis project focuses on understanding patient demographics, medical conditions, hospital admission patterns, healthcare billing, and hospital resource utilization.

Using a dataset of 10,000 patient records, I performed end-to-end data analysis using Microsoft Excel and Power Query Editor. The project transforms raw healthcare data into meaningful insights through data cleaning, data transformation, calculations, Pivot Tables, charts, graphs, and interactive slicers.

The ultimate goal is to understand healthcare trends, identify cost patterns, and provide practical recommendations for patients and hospital management.

## 2. Business Objective – Why Are We Doing This Project?

Healthcare organizations handle thousands of patient records every year. However, raw data alone does not explain where resources are required, which medical conditions generate higher expenses, or how patient admissions vary.

This project aims to answer important business questions:

- Which age groups and genders have higher patient counts for different medical conditions?
- Which medical conditions are more frequently associated with emergency, urgent, or elective admissions?
- Which medical conditions have the highest average healthcare billing amounts?
- Does the average billing amount vary across patient age groups and gender segments?
- When do hospitals experience higher admission volumes?
- How long do patients typically stay in hospitals based on admission type?
- Which medicines have higher monthly demand?
- How can hospitals improve resource allocation and planning?

**Business Goal:** Convert healthcare data into actionable insights that can support better financial planning, patient awareness, medicine inventory planning, and hospital resource management.

## 3. Dataset Description

The project uses a healthcare dataset containing 10,000 patient records.

| Dataset Information  | Details                           |
| -------------------- | --------------------------------- |
| Industry             | Healthcare                        |
| Country              | United States                     |
| Total Records        | 10,000                            |
| Original Columns     | 15                                |
| Processed Columns    | 22                                |
| Admission Date Range | 30 October 2018 – 30 October 2023 |
| Youngest Patient     | 18 years                          |
| Oldest Patient       | 85 years                          |
| Data Format          | Excel (.xlsx)                     |

The original dataset contains patient information, medical conditions, admission details, hospital information, insurance providers, billing amounts, medication details, and test results.

The cleaned dataset includes additional calculated fields to support demographic segmentation and admission pattern analysis.

## 4. Data Dictionary – Understanding Each Column

The following table explains the original dataset fields in simple language.

| Column Name        | Data Type    | Description                                              |
| ------------------ | ------------ | -------------------------------------------------------- |
| Name               | Text         | Name of the patient.                                     |
| Age                | Whole Number | Patient's age in years.                                  |
| Gender             | Text         | Gender of the patient.                                   |
| Blood Type         | Text         | Patient's blood group, such as A+, O-, etc.              |
| Medical Condition  | Text         | Medical condition recorded for the patient.              |
| Date of Admission  | Date         | Date when the patient was admitted.                      |
| Doctor             | Text         | Name of the treating doctor.                             |
| Hospital           | Text         | Name of the hospital.                                    |
| Insurance Provider | Text         | Insurance company associated with the patient.           |
| Billing Amount     | Number       | Amount billed for the patient's healthcare services.     |
| Room Number        | Whole Number | Hospital room number assigned to the patient.            |
| Admission Type     | Text         | Admission category: Elective, Emergency, or Urgent.      |
| Discharge Date     | Date         | Date when the patient was discharged.                    |
| Medication         | Text         | Medication prescribed or recorded for the patient.       |
| Test Results       | Text         | Recorded test result: Normal, Abnormal, or Inconclusive. |

### Additional Columns Created During Data Transformation

The following fields were created from existing columns to support deeper analysis.

| New Column     | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Age Bucket     | Groups patients into Young, Middle, and Senior age categories.        |
| Segment        | Combines Age Bucket and Gender, such as Middle-Male or Senior-Female. |
| Length of Stay | Calculates the number of days between admission and discharge.        |
| ADM Day        | Extracts the day of the month from the admission date.                |
| Week Number    | Groups admission days into Week 1, Week 2, Week 3, and Week 4.        |
| ADM Month      | Extracts the admission month.                                         |
| ADM Year       | Extracts the admission year.                                          |

## 5. Data Cleaning and Transformation

Before performing the analysis, I imported the raw dataset into Power Query Editor to improve data quality and consistency.

The following issues were identified and corrected:

| Column             | Issue Identified                                           | Action Taken                                            |
| ------------------ | ---------------------------------------------------------- | ------------------------------------------------------- |
| Age                | Letter "I" entered instead of number "1".                  | Corrected the value and converted it to a whole number. |
| Gender             | "M" used instead of "Male".                                | Standardized gender values.                             |
| Blood Type         | Inconsistent formats such as O neg, AB negative, and O+ve. | Standardized blood group formats.                       |
| Medical Condition  | Inconsistent capitalization.                               | Standardized condition names.                           |
| Date of Admission  | Date format inconsistency.                                 | Converted to Date data type.                            |
| Hospital           | Unwanted spaces and inconsistent capitalization.           | Applied Trim and Capitalize Each Word.                  |
| Insurance Provider | Incorrect spelling of United Healthcare.                   | Corrected the provider name.                            |
| Billing Amount     | Letter "O" entered instead of numeric zero.                | Corrected the value and converted the data type.        |
| Admission Type     | "Emer" used instead of "Emergency".                        | Standardized admission categories.                      |
| Discharge Date     | Date format inconsistency.                                 | Converted to Date data type.                            |
| Medication         | Inconsistent text formatting.                              | Applied Trim and Capitalize Each Word.                  |
| Test Results       | Inconsistent text formatting.                              | Applied Trim and Capitalize Each Word.                  |

### Additional Transformation Steps

- Created duplicate date columns to extract day, month, and year.
- Generated age groups for demographic analysis.
- Created combined age and gender segments.
- Calculated patient length of stay.
- Created week numbers to analyse admission patterns.
- Standardized column names and data types.
- Prepared the cleaned dataset for further analysis.

**Outcome:** The raw data was converted into a structured and consistent dataset containing 10,000 records and 22 columns.

## 6. Analysis Approach – Business Questions and Key Findings

The analysis is divided into four major business objectives.

### Objective A: Patient Demographic Analysis

**Business Question:** Which patient groups are more frequently associated with different medical conditions?

Analysis performed:

- Age Group vs Medical Condition
- Gender vs Medical Condition
- Blood Group vs Medical Condition
- Age and Gender Segment vs Medical Condition

Key findings:

- Hypertension has the highest number of patient records, with 2,155 cases.
- Asthma is the leading condition among young male and female patients, accounting for approximately 27% of each group.
- Hypertension is prominent among middle-aged and senior male segments.
- Obesity is the leading condition among middle-aged female patients.
- Arthritis is the leading condition among senior female patients.

**Business Value:** Helps understand patient demographics and identify which medical conditions are more common across different patient segments.

### Objective B: Admission Type and Healthcare Cost Analysis

**Business Question:** How do admission types and medical conditions affect healthcare billing?

Analysis performed:

- Medical Condition vs Admission Type
- Admission Type vs Average Billing Amount
- Medical Condition vs Average Billing Amount
- Insurance Provider vs Average Billing Amount
- Age Group vs Average Billing Amount
- Age and Gender Segment vs Average Billing Amount

Key findings:

- Cancer has the highest average billing amount at approximately $39,664.
- Diabetes follows with an average billing amount of approximately $30,014.
- Asthma has an average billing amount of approximately $22,592.
- Arthritis has an average billing amount of approximately $19,991.
- Hypertension has an average billing amount of approximately $17,596.
- Obesity has the lowest average billing amount at approximately $12,473.
- The Middle-Male segment has the highest average cancer billing, approximately $43,085.
- Arthritis and Obesity admissions are predominantly elective.
- Asthma admissions are predominantly urgent, while Hypertension admissions are predominantly emergency.

**Business Value:** Helps identify high-cost medical conditions, understand admission patterns, and evaluate healthcare billing differences across patient segments.

### Objective C: Hospital Resource Management

**Business Question:** How can hospitals plan their resources based on patient admission patterns?

Analysis performed:

- Daily Admission Analysis
- Weekly Admission Analysis
- Length of Stay by Admission Type
- Monthly Admission Trends
- Yearly Admission Trends
- Monthly Medicine Demand Analysis

Key findings:

**1. Weekly Admission Pattern**

| Week   | Total Admissions |
| ------ | ---------------: |
| Week 1 |            1,519 |
| Week 2 |            2,755 |
| Week 3 |            2,589 |
| Week 4 |            3,137 |

Week 4 records the highest admission volume, while Week 1 records the lowest.

No emergency admissions were recorded during Week 1 in this dataset.

**2. Average Length of Stay**

| Admission Type | Average Stay |
| -------------- | -----------: |
| Elective       |    9.97 days |
| Emergency      |   15.62 days |
| Urgent         |   15.42 days |

Emergency and urgent patients have longer average stays than elective patients.

**3. Monthly and Yearly Admission Trends**

- Monthly admissions remain relatively stable, ranging approximately from 778 to 883.
- The highest monthly admission count is recorded in October, with 883 patients.
- The highest annual admission count is recorded in 2021, with 2,063 patients.
- The dataset shows lower admission volume in 2023 compared with the preceding full years.

**4. Medicine Demand Analysis**

Monthly medicine demand was analysed to identify which medicines recorded the highest patient counts in each month.

Examples:

- Penicillin records the highest monthly demand in January.
- Lipitor records the highest monthly demand in February.
- Penicillin also records the highest demand in April, May, and June.

**Business Value:** Helps hospitals understand admission trends, plan bed availability, organize elective procedures, and improve medicine inventory planning.

### Objective D: Recommendations

Based on the findings, the project provides two categories of recommendations.

**Recommendations for Patients**

- Maintain regular health check-ups and screenings.
- Pay attention to medical conditions associated with higher average billing.
- Consider appropriate health insurance coverage.
- Focus on preventive healthcare and healthy lifestyle practices.

**Recommendations for Hospitals**

- Consider scheduling elective procedures during lower-admission periods.
- Evaluate whether available Week 1 capacity can be used to reduce pressure during busier periods.
- Monitor medicine demand by month to support inventory planning.
- Prepare adequate resources for conditions associated with higher emergency and urgent admissions.

These are analytical recommendations based on the dataset, not medical diagnoses or clinical treatment advice.

## 7. Tools and Technologies Used

| Tool                             | Purpose                                       |
| -------------------------------- | --------------------------------------------- |
| Microsoft Excel                  | Data analysis and calculations.               |
| Power Query Editor               | Data cleaning and transformation.             |
| Excel Pivot Tables               | Summarizing and analysing large datasets.     |
| Pivot Charts                     | Visual representation of analytical findings. |
| Excel Formulas                   | Calculations, categorization, and analysis.   |
| Excel Slicers                    | Interactive filtering of analysis.            |
| Excel Data Model / Relationships | Organizing related data for analysis.         |

### Excel Functions Used

- SUM
- AVERAGE
- AVERAGEIF
- COUNT
- COUNTA
- COUNTIF
- COUNTIFS
- SUMIF
- IF
- MAX
- MIN
- INDEX
- MATCH
- Date and text functions
- VLOOKUP
  

## 8. Project Workflow

The complete project followed this workflow:

1. **Data Understanding:** Examined the raw dataset and identified its structure and business relevance.
2. **Data Cleaning:** Corrected inconsistent values, spelling errors, formatting issues, and data types using Power Query.
3. **Data Transformation:** Created additional columns for age groups, segments, admission dates, and length of stay.
4. **Data Modelling:** Established the required data relationships for analysis.
5. **Data Analysis:** Developed Pivot Tables and performed calculations to answer business questions.
6. **Data Visualization:** Created relevant charts and graphs to communicate findings.
7. **Interactive Analysis:** Added slicers to enable dynamic filtering.
8. **Business Recommendations:** Converted analytical findings into practical recommendations.

## 9. Project Deliverables

The Excel workbook contains the following worksheets:

| Worksheet                       | Purpose                                                |
| ------------------------------- | ------------------------------------------------------ |
| Cover                           | Project introduction and overview.                     |
| Raw Data                        | Original healthcare dataset.                           |
| Cleaning Log                    | Documentation of data quality issues and corrections.  |
| Data Dictionary                 | Explanation of original dataset columns.               |
| Clean Data                      | Final transformed dataset.                             |
| Sample Size                     | Dataset overview and key statistics.                   |
| A1_Demographics                 | Patient demographic analysis.                          |
| A2_Admission Type               | Medical condition and admission analysis.              |
| A3_Cost                         | Healthcare billing analysis.                           |
| A4_Hospital Resource Management | Admission trends, length of stay, and medicine demand. |
| Recommendation_Patients         | Recommendations based on patient-related findings.     |
| Recommendation_Hospitals        | Recommendations for hospital management.               |
| Dashboard                       | Dashboard worksheet.                                   |

## 10. Final Project Outcome

This project demonstrates how raw healthcare data can be transformed into meaningful business information using Advanced Excel and Power Query.

Through demographic analysis, admission pattern analysis, billing analysis, and hospital resource planning, the project provides a structured understanding of healthcare trends.

It also demonstrates practical skills in data cleaning, data transformation, data modelling, Excel calculations, Pivot Tables, data visualization, and business-oriented analytical thinking.

## 11. Skills Demonstrated

- Data Cleaning and Data Preparation
- Power Query
- Advanced Microsoft Excel
- Data Transformation
- Data Modelling and Relationships
- Pivot Tables and Pivot Charts
- Data Visualization
- Interactive Slicers
- Business Analysis
- Healthcare Data Analysis
- Analytical Thinking
- Business Recommendations

## 12. Repository Contents

- `US Healthcare Project Analysis.xlsx` – Complete Excel analysis workbook.
- `README.md` – Project documentation and explanation.

---

**Project Category:** Data Analytics | Healthcare Analytics

**Tools:** Microsoft Excel | Power Query Editor

**Project Type:** End-to-End Data Analysis Case Study
