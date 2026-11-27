
# University Performance Analytics

## Project Overview
An interactive Power BI dashboard designed to support university management in monitoring student enrollment, faculty performance, budget allocation, and financial performance.

## Dashboard Preview
![University Performance Dashboard](Dashboard-uni.png)

## Business Objectives
- Monitor student enrollment and year-over-year growth.
- Analyze student status distribution.
- Compare and rank faculties by enrollment.
- Monitor budget utilization and spending variances.
- Identify data quality issues and financial risks.

## Tools & Technologies
- Power BI Desktop
- Power Query
- DAX
- Dimensional Data Modeling

## Technical Implementation

### Data Cleaning & Transformation
- Data profiling and validation
- Duplicate detection and removal
- Missing-value handling
- Data standardization
- Conditional columns
- Merge, Append, and Reference queries

### Data Modeling
- Fact and dimension tables
- One-to-many relationships
- Calendar table
- Dynamic filtering

### DAX & Business Intelligence
- CALCULATE and filter context
- COUNTROWS and DISTINCTCOUNT
- SUM and AVERAGE
- DIVIDE and COALESCE
- SWITCH and conditional logic
- RANKX and faculty ranking
- Time intelligence and YoY growth
- Budget variance and utilization

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Students | 28 |
| Active Students | 75% |
| Total Budget | 2,500,000 |
| Actual Spending | 2,370,000 |
| Budget Variance | 130,000 |
| Budget Utilization | 94.8% |

## Key Insights
- Dentistry exceeded its allocated budget by 20,000 despite overall university spending remaining below budget.
- Computer Science, Engineering, and Pharmacy recorded the highest student counts.
- One student record contained a missing enrollment date.
- Overall budget performance can conceal faculty-level overspending.

## Business Recommendations
- Investigate faculty-level budget overruns.
- Monitor enrollment trends and investigate significant changes.
- Strengthen data validation and completeness procedures.
- Evaluate budget utilization alongside operational performance.

## Repository Contents
- University_Performance_Analytics2.pbix — Power BI report
- University_Students_Practice.csv — Original student dataset
- Dashboard-uni.png — Dashboard preview

## Dataset & Limitations
This project uses a small synthetic dataset for educational and portfolio purposes. It does not represent actual university performance.

Additional student and budget records were created within Power Query. Refreshing the report may require updating the CSV source path.

Faculty ranking totals and blank-category handling require further validation.

## Author
Youmna Yasser | Data Analyst
