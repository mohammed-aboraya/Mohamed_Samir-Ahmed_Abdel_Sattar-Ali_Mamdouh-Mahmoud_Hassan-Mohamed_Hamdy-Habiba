 Store Sales Data Analysis
 Project Overview:
This project focuses on analyzing the Superstore Sales Dataset using Power BI. The goal is to understand sales performance, identify trends, compare different products and regions, and present useful insights through data analysis and visualizations.
 
 1. Project Planning & Management
Summary:

This document explains how the project will be organized and completed. It includes the project objectives, scope, timeline, expected deliverables, and distribution of tasks among team members. It also identifies possible risks and how to deal with them, along with the KPIs that will be used to evaluate sales performance and track the project's progress.

Team Members & Responsibilities:
- Mahmoud Hassan: Worked on organizing project tasks, planning the timeline, and defining the project scope.
- Mohamed Samir Mohamed Hassan (Team Leader): Worked on coordinating the team, organizing the project plan, and defining KPIs and risk management plans.

#2. Literature Review

Summary:

This document discusses the project background and the Superstore sales dataset. It covers feedback and evaluation, suggested improvements to the project, and the criteria used for final project grading. It helps the team understand what needs to be evaluated, which improvements can be made, and what aspects should be considered when assessing the project.

Team Members & Responsibilities:
- Mohamed Hamdy: Worked on reviewing information related to sales analysis and identifying relevant findings.
- Ali Mamdouh: Worked on organizing the review, documenting suggested improvements, and preparing the evaluation criteria.

3. Requirements Gathering

Summary:

This document explains what the project needs to include before starting the analysis and dashboard development. It identifies the stakeholders, describes user stories and use cases, and lists the functional and non-functional requirements. It also identifies the KPIs and analyses that can be created from the available dataset, such as total sales, total orders, average order value, customer analysis, and sales comparisons by product, category, region, and segment. Finally, it outlines the assumptions and constraints that must be considered during the project.

Team Members & Responsibilities:
- Ahmed Abd El Sattar: Worked on identifying stakeholders, writing user stories and use cases, and documenting functional requirements.
- Habiba: Worked on documenting non-functional requirements, identifying relevant KPIs, and organizing the requirements document.

Team Collaboration
All team members contribute to reviewing the documents, sharing feedback, and preparing the project deliverables.
___________________________________________________________________________________________________________________________________________________________________
Phase 2 – System Analysis & Design
Project Overview
This project aims to analyze the Superstore Sales Dataset to evaluate sales performance, identify trends, and generate insights that support better business decisions using Power BI.
1. Problem Definition
The project focuses on transforming raw sales data into meaningful information by analyzing orders, customers, products, sales, and geographical performance.
Main Objectives:
- Analyze sales and order performance.
- Identify top-selling products and categories.
- Compare sales across regions and customer segments.
- Track sales trends over time.
- Develop interactive Power BI dashboards.
 2. Use Case Diagram
Defines how the **Business User / Sales Manager** interacts with the system through:
- View Sales Dashboard and KPIs.
- Analyze Sales by Region.
- Analyze Products and Categories.
- Analyze Customer Segments.
- Analyze Sales Trends.
- Apply Filters and View Insights.
3. Entity Relationship Diagram (ERD)
The current data model consists of two tables:
- Clean Data:Contains order, customer, product, sales, and geographical information.
- DateTable:Contains Date, Day, Month, Month Number, Quarter, and Year.
Relationship:
`DateTable[Date] (1) → Clean Data[Order Date] (*)`
The relationship supports time-based sales analysis.
 4. Data Flow Diagram (DFD)
The DFD describes the main data processing workflow:
1. Import Data.
2. Clean & Transform Data.
3. Model Data.
4. Analyze & Visualize Data.
Both Level 0 and Level 1 diagrams were prepared to represent the system overview and detailed processes.
 5. Dashboard Wireframes
Initial layouts were designed for three dashboard pages:
- Sales Overview:** Overall sales performance, KPIs, trends, and regional analysis.
- Product Analysis:** Product rankings, categories, and sub-categories.
- Customer & Geographic Analysis:** Customer segments, top customers, and geographical sales distribution.
 6. Technology Stack
   Technology : Purpose 
 Microsoft Excel : Data source and inspection 
 Power Query : Data cleaning and transformation 
 Power BI Desktop : Datamodeling and visualization 
 DAX : Measures and KPI calculations 
 GitHub : Documentation and collaboration 
 
Phase 2 Deliverables
- Problem Definition
- Use Case Diagram
- ERD
  ___________________________________________________________________________________________________________________________________________________________________
Phase -3:
 Superstore Sales Analysis Project
 1. Project Overview
This project focuses on analyzing Superstore sales data using Microsoft Power BI to understand sales performance, product performance, customer behavior, and geographic distribution.
The goal is to transform raw data into meaningful insights that support better business decisions.
___________________________________________
2. Project Objectives
- Analyze overall sales performance.
- Identify the best-performing and lowest-performing regions.
- Evaluate product and category sales performance.
- Analyze customer contributions to total sales.
- Explore sales trends over time.
- Build interactive dashboards to support data-driven decisions.
___________________________________________
 3. Dataset Description
The project uses the Superstore Sales Dataset.
The main data table includes:
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Product ID
- Product Name
- Category
- Sub-Category
- Sales
- Segment
- Country
- Region
- State
- City
- Postal Code

A separate DateTable was created to support time-based analysis.
___________________________________________
4. Data Cleaning and Preparation
Data preparation was performed using Microsoft Excel and Power Query.
The process included:
- Checking and handling missing values.
- Removing duplicate records where appropriate.
- Correcting data types.
- Reviewing column names and data consistency.
- Preparing the cleaned dataset for analysis.
___________________________________________
 5. Data Modeling
The project uses two main tables:
- Clean Data: Contains sales, customer, product, and geographic information.
- DateTable: Contains date attributes such as Day, Month, Month Number, Quarter, and Year.
___________________________________________
Relationship
`DateTable[Date] (1) → Clean Data[Order Date] (*)`
The relationship is active and uses single-direction filtering.
___________________________________________
6. DAX Measures
DAX was used to create key performance indicators and analytical measures, including:
- Total Sales
- Total Orders
- Average Order Value
- Total Customers
- Total Products
- Average Sales per Customer
- Average Shipping Days
- Sales YTD
- Sales MTD
- Sales YoY %
- Product Sales Rank
- Customer Sales Rank
- Product Sales Contribution %
- Customer Sales Contribution %
___________________________________________
 7. Dashboard Pages
 1. Sales Overview
Provides an overview of sales performance through:
- Total Sales and Orders KPIs.
- Sales trends over time.
- Sales by Region.
- Sales by Category and Segment.
- Top 5 Products.
___________________________________________
2. Product Analysis
Focuses on product performance through:
- Sales by Category and Sub-Category.
- Top 10 Products.
- Product sales ranking.
- Product contribution to total sales.
___________________________________________
3. Customer and Geographic Analysis
Analyzes customer and geographic performance through:
- Top 5 Customers.
- Customer sales contribution.
- Customer sales ranking.
- Sales distribution by State.
- Average Sales per Customer.
___________________________________________
8. Tools and Technologies
- Microsoft Excel
- Power Query
- Microsoft Power BI
- DAX
- GitHub
___________________________________________
9. Installation Requirements
To explore the project, you need:
- Windows operating system.
- Microsoft Power BI Desktop.
- Microsoft Excel (for viewing the cleaned dataset).
___________________________________________
10. Setup and Run Instructions
1. Download or clone this repository.
2. Open the `Power BI Dashboard` folder.
3. Open the `.pbix` file using Power BI Desktop.
4. If required, update the data source path to the location of the cleaned Excel file.
5. Refresh the data.
6. Explore the interactive dashboards using the available slicers and filters.
___________________________________________
11. Project Deliverables
- Cleaned dataset.
- Data model documentation.
- DAX measures documentation.
- Interactive Power BI dashboard.
- Dashboard screenshots.
- Project insights report.
___________________________________________  
Project: Superstore Sales Analysis  
Program: Digital Egypt Pioneers Initiative (DEPI)  
Field: Data Analysis
- DFD Level 0 & Level 1
- Dashboard Wireframes
- Technology Stack
Next Phase: Implementation
Data preparation, modeling, DAX calculations, business insights, and Power BI dashboard development.
Program:Digital Egypt Pioneers Initiative (DEPI)  
Project: Store Sales Data Analysis
___________________________________________________________________________________________________________________________________________________________________
Phase 4 – Final Project Delivery

SUPERSTORE SALES ANALYSIS
 Turning Sales Data into Business Insights

 1. Phase Overview
Phase 4 is the final stage of the Superstore Sales Analysis project. It focuses on testing and validating the Power BI dashboards, documenting the project, preparing the final presentation, and organizing all project deliverables.
___________________________________________________________________________________
 2. Testing & Bug Fixes
The project was tested to ensure the accuracy and reliability of the analysis.

Testing activities included:
- Validating DAX calculations and KPI results.
- Checking data model relationships.
- Testing dashboard slicers and filters.
- Verifying interactions between visuals.
- Reviewing data quality and consistency.

Two calculation issues were identified and fixed:
- **Customer Sales Contribution %:** Corrected the calculation by removing both Customer ID and Customer Name filters from the denominator.
- **Product Sales Contribution %:** Corrected the calculation by removing the Product Name filter from the denominator.
___________________________________________________________________________________
3. Project Documentation
The following documentation files were prepared:

File : Description 
Testing_and_Bug_Report.pdf:Testing activities, identified issues, and fixes 
User_Guide_EN.pdf : Instructions for using the interactive dashboards 
Technical_Documentation_EN.pdf :Technical details of data preparation, modeling, DAX, and dashboards 
___________________________________________________________________________________
4. Final Presentation
`Superstore_Sales_Analysis_All_13_Slides.pdf`

The final presentation summarizes:
- Project Overview and Objectives.
- Data Preparation.
- Data Modeling and DAX.
- The Three Interactive Dashboards.
- Key Analytical Insights.
- Project Results and Recommendations.
___________________________________________________________________________________
5. Project Infographic
`Infographic.pdf`

A visual summary of the project, highlighting:
- Project Overview.
- Data Preparation.
- Interactive Dashboards.
- Key Analytical Metrics.
- Tools and Project Outcome.
___________________________________________________________________________________
 6. Dashboard Screenshots
`Dashboard_Screenshots.pdf`

This file presents the three Power BI dashboard pages:
1. Sales Overview.
2. Product Analysis.
3. Customer & Geographic Analysis.
___________________________________________________________________________________
 7. Tools & Technologies
- Microsoft Excel
- Microsoft Power BI
- DAX
- GitHub
___________________________________________________________________________________
 8. Final Project Outcome
The final project delivers an interactive business intelligence solution that enables users to explore sales trends, analyze product and customer performance, compare geographic sales distribution, and support data-driven business decisions
___________________________________________________________________________________
 9. Conclusion
Phase 4 completes the project testing, documentation, and final delivery process. The project demonstrates how data preparation, data modeling, and interactive Power BI dashboards can transform raw sales data into meaningful business insights.
___________________________________________________________________________________
Project:Superstore Sales Analysis  
Program:DEPI – Digital Egypt Pioneers Initiative  
Track:Data Analysis
