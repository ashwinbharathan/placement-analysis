# Campus Recruitment Analytics Dashboard

An interactive Power BI dashboard providing deep insights into university placement opportunities by analyzing and visualizing data sourced from the college placement cell. This project transforms raw, unstructured data into an actionable tool for students to understand recruitment trends and make informed career decisions.


## Key Features

* **Executive Summary:** A high-level overview with key metrics like total companies, average CTC, branch-wise opportunities, and top-paying companies.
* **Company & Role Deep-Dive:** Detailed analysis of companies, including a breakdown of internship vs. full-time roles, the most common job titles, and performance metrics.
* **Branch-Wise Analytics:** A comprehensive view for students to compare branches based on job volume, average salary, CTC quality (tiers), and the types of roles offered.
* **Advanced DAX Measures:** Incorporates comparative analytics, such as showing a company's or branch's average CTC as a percentage vs. the overall campus average.
* **Interactive Filtering:** A fully interactive report with synced slicers and cross-filtering across all visuals, allowing for granular exploration of the data.

## Tech Stack

* **Data Transformation:** Python, Pandas
* **Data Modeling & Visualization:** Power BI, DAX, Power Query

### Main Dashboard (Executive Summary)
![alt text](image.png)
### Company & Role Analysis
![alt text](image-1.png)

### Branch-Wise Analysis
![alt text](image-2.png)

## Data Model & Setup
![alt text](image-3.png)

The report uses a clean data model designed for performance and flexibility within Power BI.

1.  **Data Source:** The initial data was sourced and cleaned from emails using Python/Pandas.
2.  **Data Model:** The dashboard connects to two main tables:
    * `cleaned_placement_data`: A fact table containing the details of each unique job opportunity.
    * `eligible_branches`: A dimension table that links each job to the multiple branches eligible for it, enabling many-to-many analysis.
3.  **Usage:** To explore the dashboard, open the `.pbix` file in Power BI Desktop. The report is connected to the CSV files included in this repository.