# Healthcare Operations & Patient Experience Analytics

## Project Overview

This project focuses on healthcare data analytics, hospital operational performance, and patient experience analysis using Machine Learning and data visualization.

The project uses a structured hospital patient-interaction dataset to analyze operational issues, identify patient experience patterns, classify feedback, and support data-driven hospital management decisions.

## Project Objectives

- Analyze hospital operational issues.
- Identify negative patient experience patterns.
- Classify patient feedback using AI and Machine Learning.
- Analyze department-wise and scenario-wise performance.
- Develop an interactive Excel dashboard.
- Explore the application of Few-Shot Prompting in healthcare.

## Dataset Overview

The dataset contains:

| Parameter | Details |
|---|---|
| Total Records | 100 |
| Total Features | 29 |
| Hospital Scenarios | 20 |
| Negative Experience Records | 55 |
| Neutral / Operational Records | 45 |
| Missing Values | 90 |

## Hospital Operational Scenarios

The dataset covers 20 hospital scenarios:

1. Delayed Medication Administration
2. Patient Call-Bell Response
3. Discharge Instructions Clarification
4. Missing Allergy Documentation
5. Fall-Risk Precautions
6. Delayed Test Result Communication
7. Room Cleanliness Concern
8. Pain Reassessment Documentation
9. Handover Information Gap
10. Visitor Policy Confusion
11. Equipment Availability
12. Dietary Request Mismatch
13. Specimen Collection Delay
14. Patient Identity Check
15. Interpreter Support Request
16. Noise Complaint Overnight
17. Follow-up Appointment Confusion
18. Ward Transfer Coordination
19. Patient Privacy Concern
20. Supply Stock-out

## Key Dataset Features

The dataset includes:

- Patient ID and Record ID
- Interaction Date and Time
- Hospital Shift
- Operational Scenario
- Responsible Department
- Priority Level and Priority Score
- Target SLA Minutes
- Patient Communication Flags
- Issue Summary
- Suggested Follow-up
- Patient Experience Signal
- Target Classification

## Dashboard & Data Analysis

An Excel dashboard has been developed to visualize and analyze hospital interaction data.

Dashboard components include:

- Total patient records
- Total dataset columns
- Negative experience records
- Missing data analysis
- Patient experience distribution
- Department-wise analysis
- Scenario-wise analysis
- Shift-wise analysis
- Priority-level distribution

## Few-Shot Prompt Engineering

The project also explores Few-Shot Prompting for healthcare applications.

Example task:

**Role:** Act as a hospital patient experience analyst.

**Examples:**

- "The doctor explained my treatment properly." – Positive
- "I waited for two hours before seeing the doctor." – Negative
- "The hospital staff was polite." – Positive

**New Feedback:**

"The nursing staff did not respond to my call on time."

The objective is to classify patient feedback and provide a reason for the classification.

## Machine Learning Applications

This dataset can be used for:

1. Patient Experience Classification
2. Hospital Complaint Analysis
3. Department-wise Performance Analysis
4. Operational Issue Identification
5. Priority-based Issue Analysis
6. Exploratory Data Analysis (EDA)
7. Predictive Modelling

## Tools & Technologies

- Microsoft Excel
- Google Sheets
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Generative AI
- Prompt Engineering

## Project Structure

```text
Healthcare-Operations-and-Patient-Experience-Analytics/
│
├── README.md
│
├── Dataset/
│   └── Hospital_100_Patients_ML_Dataset.csv
│
├── Dashboard/
│   └── Hospital_100_Patients_ML_Dashboard.xlsx
│
├── Prompts/
│   └── FEW_SHOT_PROMPT.docx
│
└── Documentation/
    └── Data_Dictionary
```

## Expected Outcomes

- Better understanding of hospital operational challenges.
- Identification of patient experience trends.
- Improved understanding of healthcare data analytics.
- Practical application of AI and Machine Learning in healthcare.
- Data-driven insights for hospital administration.

## Limitations & Data Privacy

- The dataset contains 100 records and is intended for educational and analytical purposes.
- The workbook contains 90 missing cells, primarily in the optional Sub_Category_2 field.
- Dataset provenance should be verified before public distribution.
- No identifiable patient information should be published.
- Results from this dataset should not be used directly for clinical decisions or treated as actual hospital performance indicators.

## Author

**Healthcare Management & Digital Healthcare Project**

Focus Areas:
- Hospital Operations Management
- Healthcare Analytics
- Artificial Intelligence in Healthcare
- Machine Learning
- Patient Experience Management
- Digital Health Transformation

---

**Project Goal:** Leveraging Healthcare Data, Artificial Intelligence and Machine Learning to support smarter hospital operations and better patient experiences.
