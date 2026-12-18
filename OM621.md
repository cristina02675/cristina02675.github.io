# OM-621-Assignments-
OM 621 assignments. 

OM 621: Advanced Visual Analytics

## Executive Summary
The purpose of these three assignments was to explore how data storytelling, Python visualizations, and interactive Power BI dashboards can support transportation cost estimation and forecasting.

 I selected Abbott Vascular Laboratories and identified the Director of Supply Chain as my intended audience. The business problem focuses on delays between shipping dates and invoice dates, which can make transportation budgeting and financial planning difficult.
 
For Assignment 1, I developed a communication strategy, a three-minute story, and a storyboard to establish the business problem and identify potential solutions.

In Assignment 2, I used Python, Pandas, and Plotnine to analyze 208,799 transportation transactions. I explored transportation activity, invoice delays, transportation modes, and historical invoice patterns while refining visualizations to improve readability.

In Assignment 3, I developed an interactive Power BI dashboard to show transportation costs, analyze invoice delays, and forecast future transportation expenses.

These assignments demonstrate how data analytics and effective visualizations can lead to better supply chain decisions. 

## Assignments Overview

Assignment: 

Assignment 1	/ Data storytelling / Three-minute story and storyboard
Assignment 2	/ Exploratory data analysis and visualization	/ Python, Pandas, Plotnine, and Jupyter Notebook
Assignment 3/ 	Interactive dashboards and forecasting	/ Microsoft Power BI

## Assignment 1: Data Storytelling and Storyboarding

Problem
Transportation invoices may arrive weeks or months after shipments occur. These delays create challenges when estimating transportation expenses and preparing accurate budgets. For this case study we have to identify how historical transportation data can help anticipate future expenses before invoices are received.

Who, What, and How

•	Who: The Director of Supply Chain at Abbott Vascular Laboratories.

•	What: Improve the company's ability to anticipate transportation expenses and address challenges associated with delayed invoices.

•	How: Develop forecasting visualizations that communicate historical transportation cost patterns and support financial planning.

Our Audience: 

To better understand my intended audience, I explained how it is crucial that I  meet with the Director of Supply Chain, understanding existing transportation and invoicing processes, and learning how transportation expenses affect different departments.

## Data Requirements

The initial data requirements included:
•	Transportation costs

•	Invoice information

•	Transportation carriers

•	Shipping destinations

•	Transportation activity


## Three-Minute Story

For a company as important as Abbott who strives on having a strong vision and mission statement. From their website Abbott (n.d.) states “At Abbott, we’re driven by a shared mission: to help you live a healthier, fuller life.”
The result of Abbott’s supply chain cycle is to satisfy the final customer, the users of their devices and how their products can change their lives or help them live a more comfortable life. To do so we need a facility that can work efficiently.

Creating a budget that is accurate and detailed is of the upmost importance. Everyone is working towards the same goal which is being able to get our products to where they need to go. For our specific manufacturing plant, where we produce medical devices, people rely on these devices for their health and safety.

Our employees should not have to deal with the frustration of delayed invoices and the confusion it can create to an already complex budget. These errors are fixable and allow us to have a smoother process and a mistake as big as miscalculating the transportation budget can cost us major issues down the road.
By analyzing the data that Abbott will provide, we will be able to create systems to anticipate those costs and be proactive about this problem.

## Storyboard
The following storyboard was developed to organize the communication strategy and identify the steps needed to address the transportation invoicing problem.
<img width="901" height="676" alt="assignment1_storyboard" src="https://github.com/user-attachments/assets/0aaa0349-6d82-46f3-ac38-8e16c5eab511" />

 
## Solution
The proposed reccomendation was to develop a forecasting line chart that illustrates transportation costs over time and identifies patterns that can support more accurate budgeting.

[View the complete Assignment 1 report](Assignment%201%20%282%29.pdf)

## Assignment 2: Python Data Analysis and Visualization
Overview
Assignment 2 focused on exploring transportation data from 2022 through 2024 using Python. The dataset contained 208,799 transportation transactions and eight variables.

## Data Preparation
The initial data exploration included:
•	Reviewing dataset structure and descriptive statistics.
•	Identifying missing values in manufacturing site, transportation mode, and division.
•	Converting shipping and invoice dates into datetime formats.
•	Creating a delay variable to measure the number of days between shipping and invoicing.
•	Aggregating invoice amounts by month to identify historical trends.

## Manufacturing Site Analysis
Manufacturing site US77 had the highest number of transportation tasks, followed by US62.
Color was used to highlight the manufacturing site with the highest transportation activity.
 
Transportation Activity by Region
Breaking down transportation activity by region showed that US77 continued to have the highest transportation activity.
Grouped bar charts were used to improve comparisons between regions.
 
Transportation Mode Analysis
Less Than Truckload was the most frequently used transportation mode, with 41,413 transactions, followed by Truckload with 41,175 transactions.
Horizontal bar charts improved readability and allowed transportation mode labels to be displayed more clearly.
 
Invoice Delay Analysis
The delay variable was used to investigate the relationship between invoice amounts and the time between shipping and invoicing. Scatterplots and trend lines were developed to examine this relationship.The analysis was also separated by manufacturing site to examine whether the relationship differed across locations.
 
Delay Distribution by Transportation Mode
Histograms were used to compare invoice delay distributions across transportation modes.
Air transportation generally demonstrated shorter invoice delays, while container transportation demonstrated longer delay periods.
 
Invoice Time-Series Analysis
Individual transportation transactions were aggregated into monthly invoice totals to improve readability and identify historical patterns. The analysis demonstrated recurring seasonal patterns and an upward trend in transportation expenses across the years examined. These patterns can support transportation budgeting by helping managers anticipate periods of higher expenses.
 
Assignment 2 Deliverables
- [Python Notebook](notebook/assignment_2.ipynb)
- [Transportation Dataset](data/tr_data_22_24.csv)
- [Python Visualizations](plots/)

## Assignment 3: Power BI Dashboard
Overview
Assignment 3 expanded on the previous analysis by developing an interactive Power BI dashboard for transportation cost estimation and forecasting.The dashboard will allow the user to explore transportation costs and invoice delays across transportation modes, manufacturing sites, regions, and divisions.

## Data Sources
The dashboard uses course-provided datasets containing transportation transactions, manufacturing site information, and division information.
•	Transportation Data

•	Manufacturing Site Data

•	Division Data

## Page 1: Overview Analysis
The overview page provides a comparison of transportation expenses by transportation mode and region, along with total transportation costs and average invoice delays by manufacturing city.
<img width="828" height="467" alt="overview_analysis" src="https://github.com/user-attachments/assets/205a43e0-7457-4c0c-86cc-0040ccbee61b" />


Key findings:
•	Louisville recorded approximately $1.24 billion in transportation costs.
•	Less Than Container Load represented a major transportation expense.
•	The Americas recorded the highest transportation expenses across the major transportation modes.
 
## Page 2: Delay Analysis
This page examines average invoice delays and their distributions across transportation modes.
Less Than Container Load demonstrated the longest average delay, at approximately 60 days.
The dashboard includes filters for year, manufacturing city, and division.
<img width="828" height="463" alt="delay_analysis" src="https://github.com/user-attachments/assets/a91c8b84-c282-4a9b-acb0-ce03a44082a6" />

 
## Page 3: Forecasting by Mode
The forecasting page displays historical monthly transportation costs and estimated future expenses.
Users can select transportation modes, manufacturing cities, and divisions to explore different forecasting scenarios.
The forecast includes a confidence interval to communicate uncertainty around future transportation expenses.
The example below demonstrates the forecast for Express Air transportation.

<img width="828" height="464" alt="forecasting_by_mode" src="https://github.com/user-attachments/assets/886ecbea-b45e-4c0b-afda-290ed78104b7" />

 
## Page 4: Data, Terms and Definitions
This page provides an overview of the business problem, data sources, and definitions of important transportation and forecasting terminology.

<img width="826" height="464" alt="data_terms_definitions" src="https://github.com/user-attachments/assets/91229854-0f19-4e1d-a588-8dd4ec8d8800" />

 
## Assignment 3 Deliverables
[View the Power BI Dashboard](pbi/assignment_3.pbix)

The dashboard can be opened using Microsoft Power BI Desktop.

## Conclusion 
These three assignments demonstrate how data storytelling, exploratory analysis, and interactive dashboards can be combined to address a supply chain business problem. Understanding transportation costs, invoice delays, and seasonal patterns can help supply chain managers improve budgeting and anticipate future expenses.

The visualizations developed throughout these assignments demonstrate the importance of selecting appropriate chart types, using color intentionally, and communicating analytical findings in a way that supports managerial decision-making.


## References
•	Abbott. (n.d.). About Abbott. https://www.abbott.com/

•	California State University San Marcos. (2026). OM 621: Advanced Visual Analytics course materials and datasets.

•	Pandas Development Team. (n.d.). pandas.Grouper. https://pandas.pydata.org/docs/reference/api/pandas.Grouper.html

•	Pandas Development Team. (n.d.). pandas.Series.dt.days. https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.days.html




