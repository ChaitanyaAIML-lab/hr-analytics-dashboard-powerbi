<div align="center">
  <h1>📊 HR Analytics Dashboard – Power BI</h1>
  <p><i>Interactive HR insights on headcount, diversity, age, salary, and leave built in Microsoft Power BI Desktop</i></p>
</div>

<br>

<div align="center">
  <img alt="Tool" src="https://img.shields.io/badge/Tool-Power%20BI-0066ff">
  <img alt="Language" src="https://img.shields.io/badge/Language-DAX%20%7C%20Power%20Query-yellow">
  <img alt="Data Source" src="https://img.shields.io/badge/Data-Excel%20HR%20Dataset-brightgreen">
</div>

<div align="center">
  <br>
  <b>Built with the tools and technologies:</b>
  <br><br>
  <code>Microsoft Power BI Desktop</code> |
  <code>DAX</code> |
  <code>Power Query</code> |
  <code>Excel</code>
</div>

---

## **Table of Contents**
* [Overview](#overview)
* [Features](#features)
* [Getting Started](#getting-started)
    * [Project Structure](#project-structure)
    * [Prerequisites](#prerequisites)
    * [Installation](#installation)
    * [Configuration](#configuration)
    * [Usage](#usage)

---

## **Overview**

**HR Analytics Dashboard – Power BI** is an end-to-end data analytics project that transforms a raw HR dataset into a clean, interactive Power BI report.

The dashboard surfaces key HR questions:

- How many employees do we have, and in which job roles?
- What is our gender distribution across the organisation?
- How are employees distributed by age and qualification?
- How do salary and leave patterns vary by role and education?
- How has our team grown over time?

The project is inspired by the classic HR analytics dashboard walkthrough for Power BI and extended with multiple detailed analysis pages, DAX measures, and clean report layout.

<br>

### **Project Highlights**

- **End-to-end Power BI workflow:** Import, clean, model, and visualise HR data from Excel.
- **Simple star schema model:** Central `Staff` table plus a `Qualification Dimension` table.
- **Reusable DAX measures:** Headcount, average salary, min/max salary, average leave, staff with high leave balance, and cumulative headcount.
- **Multi-page design:** One main dashboard + focused drill-down pages (job count, gender, age, salary, leave, employee index).
- **Portfolio-ready:** Clear layout, descriptive titles, and business-friendly wording suitable for interviews and data-analytics portfolios.

---

## **Features**

### **Main HR Dashboard**

- **Key Metrics Cards**
  - Total headcount
  - Average salary
  - Average leave balance
  - Number of employees with leave balance over a threshold (e.g. > 20 days)

- **Job Role Distribution**
  - Horizontal bar chart: headcount by job title  
  - Shows which roles dominate the workforce (e.g. Packaging Associate, Production Operator, Research Scientist, etc.)

- **Gender Composition**
  - Pie / donut chart showing male vs female headcount percentages.
  - Gives an instant view of diversity.

- **Age Distribution**
  - Column chart using age bins (20–25, 25–30, 30–35, …).
  - Optional split by gender to see where age groups differ across genders.

- **Salary vs Qualification**
  - Scatter / dot plot of salary versus qualification level.
  - Colour legend for education levels (High School, Diploma, Bachelor's, Master's).
  - Reveals overlaps and gaps in salary ranges by education.

- **Team Growth Over Time**
  - Line chart of cumulative headcount by date of joining.
  - Highlights hiring waves and organisational growth since a base year (e.g. 2018).

---

### **Detailed Analysis Pages**

You can adapt or remove pages as you like; this is the structure used in the `.pbix`:

- **Job Count** – Bar chart: headcount by job title.
- **Gender Job Analysis** – Pie chart: headcount by gender with slicer by job title.
- **Age Analysis** – Column chart: headcount by age bins and gender.
- **Salary Analysis** – Table/matrix with Job Title, Average Salary, Headcount, Min/Max Salary.
- **Salary Employee Analysis** – Top 3 highest and lowest paid employees.
- **Salary Qualification Analysis** – Scatter chart: salary vs qualification ID.
- **Employee Count Analysis** – Cumulative headcount over time.
- **Employee Index** – Flat table of all staff as an interactive directory.
- **Leave Balance Analysis** – Average leave balance by job title with gender split.

---

## **Getting Started**

Follow the steps below to run and explore the dashboard locally.

### **Project Structure**

    hr-analytics-dashboard-powerbi/
    ├─ HR_Dashboard.pbix              # Main Power BI report
    ├─ data/
    │  └─ HR_Staff_Data.xlsx          # HR dataset
    └─ README.md

---

### **Prerequisites**

- **Operating System:** Windows 10 or later (Power BI Desktop is Windows-only).
- **Power BI Desktop:** Download from the official Microsoft Power BI download page.
- **Excel or CSV Viewer (optional):** To inspect or modify the dataset before loading.

---

### **Installation**

1. Download or clone this repository to your local machine.
2. Open `HR_Dashboard.pbix` in Power BI Desktop.

---

### **Configuration**

1. If the report opens without warnings, the data is already embedded — explore immediately.
2. If you see a data source warning, go to **Home > Transform data > Data source settings** and point to your local copy of `data/HR_Staff_Data.xlsx`.
3. Click **Home > Refresh** to reload the data.

---

### **Usage**

1. Start on the main dashboard page to see KPI cards, job role charts, gender composition, age distribution, salary scatter, and growth over time.
2. Use the page tabs at the bottom to navigate to detailed analysis pages.
3. Hover over charts for tooltips, click on elements to cross-filter.
4. Optionally modify the report in Model view or Power Query.

---

**Author:** Chaitanya Atole
