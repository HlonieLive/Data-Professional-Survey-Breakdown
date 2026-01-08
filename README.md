# Data Professional Survey Breakdown

## Overview
This project is a **Power BI** report designed to analyze and visualize survey data from data professionals. It provides insights into various aspects of the data profession, including detailed breakdowns of salaries, job satisfaction, demographics, and preferred tools/technologies.

The report aims to answer key questions about the state of the data industry, such as:
- What is the average salary for different roles?
- Which programming languages are most popular?
- How happy are data professionals with their work/life balance and management?
- What are the demographics of the workforce (Age, Gender, Country, Ethnicity)?

## Features & Insights
The report is built upon a semantic model that processes raw survey data into actionable insights including:

*   **Role & Industry Analysis**: Breakdown of job titles (Data Analyst, Data Scientist, etc.) and industries.
*   **Salary Insights**: Analysis of yearly salary ranges and calculated average salaries.
*   **Job Satisfaction**: Detailed happiness ratings (scale 1-10) for:
    *   Salary
    *   Work/Life Balance
    *   Coworkers
    *   Management
    *   Upward Mobility
    *   Learning New Things
*   **Technical Skills**: Popularity of programming languages among professionals.
*   **Demographics**: country of residence, age groups, gender, and ethnicity.
*   **Career Entry**: Difficulty of breaking into the data field and career switching trends.

## Project Structure
This project utilizes the **Power BI Project (.pbip)** format, which supports source control and collaborative development.

- **`Data Professional Survey Breakdown.pbip`**: The main project entry file. Open this to load the project in Power BI Desktop.
- **`Data Professional Survey Breakdown.Report`**: Contains the report layout, visual definitions, and page structures.
- **`Data Professional Survey Breakdown.SemanticModel`**: Contains the data model definition (TMDL), relationships, and Power Query transformations.

## Data Processing
The data is sourced from an Excel survey file and processed using **Power Query (M)** scripts. Key transformations include:
- **Data Cleaning**: Splitting columns to remove unnecessary text (e.g., removing text inside parentheses for clearer labels).
- **Metric Calculation**: parsing salary ranges to compute an `Average Salary` for quantitative analysis.
- **Type Conversion**: Ensuring correct data types for dates, numbers, and text.
- **Privacy**: Removal of PII and unnecessary technical fields (Email, Browser, OS, IP address).

## Getting Started

### Prerequisites
- **Power BI Desktop**: Ensure you have the latest version of Microsoft Power BI Desktop installed.

### Installation & Usage
1.  Clone or download this repository.
2.  Navigate to the project folder.
3.  Double-click on **`Data Professional Survey Breakdown.pbip`**.
4.  Power BI Desktop will launch and load the report and model.
5.  *Note*: If the source data matches the original path (`C:\Users\USER\Downloads\Power BI - Final Project.xlsx`), the data will refresh automatically. If the source file is in a different location, open "Transform Data" -> "Data Source Settings" to update the file path.