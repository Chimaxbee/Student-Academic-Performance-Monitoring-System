# Student Academic Performance Monitoring System

# Overview

Monitoring pupils’ academic performance and identifying learners who may need additional support can be challenging when schools rely solely on manual record-keeping.

The **Student Academic Performance Monitoring System** is a collaborative data analysis project that uses Python to clean, organise, analyse, and visualise academic records for 74 pupils in Primary 4, Primary 5, and Primary 6 at a selected primary school in Ibadan, Oyo State, Nigeria.

The project demonstrates how data analysis can help teachers and school administrators understand academic performance, compare results across classes and subjects, and identify pupils who may benefit from additional academic attention.

## Project Objectives

- Organise and clean pupils’ academic records.
- Calculate individual total and average scores across 12 subjects.
- Compare academic performance across Primary 4, Primary 5, and Primary 6.
- Examine subject-level performance.
- Identify pupils whose average scores fall below the project-defined support threshold.
- Present findings through charts and visualisations to support data-informed decisions.

## Dataset Description

The dataset contains academic records for 74 pupils across three classes.

| Description | Details |
|---|---|
| Total pupils | 74 |
| Classes | Primary 4, Primary 5, Primary 6 |
| Number of subjects | 12 |
| School location | Ibadan, Oyo State, Nigeria |
| Data source | Excel spreadsheet |
| Score range | 0–100 per subject |

### Subjects Analysed

1. English
2. Mathematics
3. Basic Science
4. Social Studies
5. Yoruba
6. Physical and Health Education
7. Religious Knowledge
8. Cultural and Creative Arts
9. Agriculture
10. Home Economics
11. Civil
12. Computer

## Tech Stack and Libraries

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook / Google Colab
- **Data Analysis:** Pandas
- **Data Visualisation:** Matplotlib and Seaborn
- **Data Source:** Microsoft Excel

### Key Libraries

| Library | Purpose |
|---|---|
| Pandas | Data loading, cleaning, manipulation, grouping, and analysis |
| Matplotlib | Creating charts and visual representations |
| Seaborn | Creating statistical visualisations, including heatmaps |

## Methodology and Workflow

### 1. Data Collection and Loading

Academic records were initially organised in an Excel spreadsheet and imported into a Pandas DataFrame for analysis.

### 2. Data Cleaning and Preparation

The following data preparation activities were performed:

- Checked the dataset for missing values and handled incomplete records.
- Checked for duplicate student IDs and addressed the identified record issue.
- Standardised class labels, including variations such as `P4` and `PRI 4`.
- Removed unnecessary spaces from text fields using `.str.strip()`.
- Standardised text entries using `.str.upper()` and `.replace()`.
- Converted the 12 subject score columns into numeric data types using `pd.to_numeric()`.

### 3. Performance Analysis

Pandas was used to calculate individual pupil performance across the 12 subjects.

The analysis included:

- Total scores for each pupil.
- Average scores for each pupil.
- Average performance by class.
- Number of pupils in each class.
- Highest and lowest individual averages.
- Subject-level average scores.

### 4. Performance Screening

A project-defined average-score threshold of 50 was used to identify pupil records that may require closer academic review.

The performance categories were:

| Category | Average Score |
|---|---|
| Needs Support | Below 50 |
| Satisfactory | 50 to below 70 |
| High Performance | 70 and above |

The screening is intended to support further teacher review. It is not a formal diagnosis or a definitive assessment of a pupil's ability.

### 5. Data Visualisation

Charts and visualisations were created to make the findings easier to interpret.

These included:
- Class-level performance comparisons.
- Subject-level average scores.
- Pupil performance summaries.
- A subject-by-class heatmap.

## Key Findings and Insights

### Overall Performance

- **Total pupils analysed:** 74
- **Overall mean pupil average:** 60.85
- **Highest individual average:** 84.08
- **Lowest individual average:** 41.17

### Class-Level Performance

| Class | Number of Pupils | Class Average | Highest Individual Average | Lowest Individual Average |
|---|---:|---:|---:|---:|
| Primary 4 | 22 | 55.12 | 77.54 | 48.38 |
| Primary 5 | 24 | 72.15 | 84.08 | 51.38 |
| Primary 6 | 28 | 55.67 | 79.25 | 41.17 |

### Key Observations

- **Primary 5** recorded the highest class average of 72.15 and the highest individual average of 84.08.
- **Primary 4** recorded the lowest class average of 55.12.
- **Primary 6** had the largest number of pupils, with 28 records, and contained the lowest individual average of 41.17.

These findings show why class-level averages alone may not provide a complete picture of academic performance. Individual pupil records also need to be examined.

### Subject-Level Performance

- Highest subject average: Religious Knowledge — 65.19.
- Lowest subject average: Mathematics — 57.03.

No subject had an overall average below 50. However, individual pupils may still have lower scores in particular subjects.

### Pupils Flagged for Further Review

A total of **10 pupil records** had average scores below the project-defined threshold of 50.

| Class | Records Flagged |
|---|---:|
| Primary 4 | 2 |
| Primary 5 | 0 |
| Primary 6 | 8 |
| **Total** | **10** |

These records were identified for closer review to help teachers consider where additional academic support may be appropriate.

## Project Outcomes

The project demonstrates how Python-based data analysis can:

- Reduce reliance on manual academic record calculations.
- Organise pupil performance data more efficiently.
- Provide class and subject performance summaries.
- Highlight pupil records that may need further attention.
- Support evidence-informed academic monitoring and intervention planning.

## Limitations

- The analysis covers one selected primary school in Ibadan, Oyo State; the findings should not be treated as representative of all Nigerian primary schools.
- The dataset represents one assessment period and does not measure changes in performance over time.
- The project-defined performance threshold is a screening guide, not an official national pass mark.
- Further information, such as attendance, assessment history, and classroom observations, would be needed for a more comprehensive understanding of pupil performance.

## Future Enhancements

Possible improvements include:

1. Expanding the dataset to include multiple schools for broader comparisons.
2. Tracking pupil performance across different terms and academic sessions.
3. Developing an interactive dashboard using Streamlit.
4. Introducing additional indicators, such as attendance and assessment history.
5. Automating the generation of academic performance reports for teachers and school administrators.

## About This Repository

This repository is my personal fork of the collaborative **Student Academic Performance Monitoring System** project.

The project was developed collaboratively by Chimamaka Victor Daniel and Umeizudike Franklyn Chukwuemeka, combining our efforts in Python programming, data cleaning, data analysis, and data visualisation.

This repository is maintained as part of my personal GitHub portfolio to document and showcase the collaborative work and the skills developed during the project.

**Original Collaborative Repository:** [Student Academic Performance Monitoring System](https://github.com/franklinxlnt16-dotcom/Student-Academic-Performance-Monitoring-System)

## Project Contributors

- **Chimamaka Victor Daniel**
- **Umeizudike Franklyn Chukwuemeka**

Both contributors are acknowledged for their collaborative contributions to this project.

---

*This project was developed for educational and analytical purposes. Pupil information has been anonymised to protect privacy.*
