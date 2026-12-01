# Internship Scam Analysis – Student-Focused Investigation

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Project](https://img.shields.io/badge/Project-Data%20Analytics-success)

## 1. Project Overview

Internship opportunities play an important role in helping students and recent graduates gain practical experience, develop professional skills, and transition into the job market. However, fraudulent recruitment practices exploit job seekers through misleading advertisements, fake vacancies, suspicious payment requests, and deceptive recruitment processes.

This project investigates fraudulent job postings with a particular focus on risks affecting students and individuals seeking internship opportunities.

Using a publicly available fake job postings dataset, the project applies data cleaning, exploratory data analysis, and data visualization to identify patterns and characteristics associated with fraudulent recruitment listings.

The ultimate goal is to generate meaningful insights and provide practical recommendations that can help students make safer internship application decisions.

## 2. Project Objectives

- Analyse fraudulent and legitimate job postings.
- Identify common characteristics associated with fraudulent listings.
- Investigate recruitment practices and potential warning indicators.
- Examine patterns in job descriptions, employment types, and work arrangements.
- Explore characteristics that may help distinguish suspicious postings from legitimate opportunities.
- Develop data-driven recommendations to improve student awareness of recruitment scams.

## 3. Dataset

**Dataset:** Fake Job Postings Dataset  
**Source:** Kaggle

[Access the dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

The dataset contains job advertisements classified as either fraudulent or legitimate. It includes information about job titles, descriptions, company profiles, employment arrangements, and recruitment requirements.

### Main dataset attributes

- Job title
- Location
- Company profile
- Job description
- Requirements
- Benefits
- Employment type
- Required experience
- Required education
- Remote work indicators
- Fraudulent classification

**Dataset limitation:** The original dataset covers job postings generally and is not exclusively internship-focused. This investigation therefore applies a student-focused perspective to broader recruitment fraud patterns. Its findings should not be interpreted as the actual prevalence of internship scams.

## 4. Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and documentation |

## 5. Project Methodology

The investigation follows a structured data analytics workflow:

1. **Data Collection:** Obtain the publicly available Kaggle dataset.
2. **Data Inspection:** Examine the dataset structure, variables, data types, and missing values.
3. **Data Cleaning:** Handle missing values, duplicates, and inconsistencies where necessary.
4. **Exploratory Data Analysis:** Investigate distributions and relationships between relevant variables.
5. **Fraud Pattern Analysis:** Examine characteristics associated with fraudulent job postings.
6. **Data Visualization:** Present important patterns through charts and graphs.
7. **Interpretation:** Translate analytical findings into practical insights and recommendations.

## 6. Key Areas of Investigation

### Fraudulent vs. Legitimate Job Postings
Examine the distribution of fraudulent and legitimate advertisements to understand the dataset's class composition.

### Recruitment Warning Indicators
Investigate suspicious recruitment characteristics, including payment-related requests, unusual requirements, and potentially misleading job descriptions where the available data supports such analysis.

### Employment and Work Arrangements
Explore employment types and remote work arrangements to identify patterns across the two job-posting categories.

### Job Description Analysis
Examine the language, length, and content of job advertisements to identify recurring characteristics.

### Student-Focused Risk Assessment
Interpret the findings in relation to students and recent graduates seeking internships and entry-level employment opportunities.

## 7. Key Deliverables

- Jupyter Notebook containing the complete analysis.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Visual representations of identified patterns.
- Analytical findings and interpretations.
- Recommendations for preventing recruitment scams.

## 8. Recommendations

Based on the investigation's student-focused objectives, the following preventive measures are important:

- Verify internship opportunities through official company websites and communication channels.
- Avoid recruitment processes that demand unexplained upfront payments.
- Research organisations and recruiters before submitting applications.
- Be cautious of unrealistic salary promises and guaranteed employment claims.
- Verify offer letters and recruiter identities before sharing sensitive personal information.
- Report suspicious recruitment advertisements to the relevant job platform.

## 9. Limitations

- The dataset contains general job postings rather than internship advertisements exclusively.
- The analysis depends on the variables and information available in the original dataset.
- Fraudulent classification does not explain every reason a posting was labelled fraudulent.
- Patterns identified in the dataset do not independently establish that a particular recruiter or organisation is fraudulent.
- Findings should be interpreted within the limitations of the dataset and its collection methodology.

## 10. Repository Structure

```text
Internship_Scam_Analysis/
│
├── Internship_Scam_Analysis.ipynb
├── README.md
│
└── report/
    └── Internship_Scam_Analysis_Report.pdf
```

The report folder is optional and can be added when the final analytical report is ready.

## 11. Author

**Angel Wangari Mathenge**

Data Science and Analytics Graduate | Aspiring Data Analyst

- **GitHub:** [AngelWangari](https://github.com/AngelWangari)
- **LinkedIn:** [Angel Mathenge](https://www.linkedin.com/in/angel-mathenge-5a973a278)

---

**Assessment:** Data Analyst Internship – Assessment Task 4  
**Project Focus:** Internship Scam Analysis – Student-Focused Investigation

*This project demonstrates the application of data analytics techniques to investigate recruitment fraud patterns and develop insights that support safer internship-seeking practices.*
