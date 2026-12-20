HR-Analytics-Power-BI
<img width="1693" height="929" alt="d2a971ee-57e3-48cb-833d-f112c9ae13a7" src="https://github.com/user-attachments/assets/8edbc89e-7f12-4dce-b5b7-790a29a55ff4" />


Description

End-to-end HR Analytics dashboard in Power BI: attrition, hiring funnel, performance. Power Query, star schema, DAX.

Baaki settings:

Visibility: Public (portfolio ke liye, recruiter dekh sake)
Add README: On karo
.gitignore: No .gitignore rehne do
License: None rehne do

Neeche Create repository dabao.

Repo banne ke baad ye files upload karna (Add file, Upload files):

HR_Dashboard.pbix (Power BI file)
HR_Analytics_Data.xlsx (dataset)
Dashboard ka screenshot (PNG)

Ye banne ke baad bolo sir, README ka text bana ke dunga (project ka overview, tables, measures aur insights ke saath).

read me add karna hai

Sir, repo mein README.md pe click karo, pencil (edit) icon dabao, ye paste karo, phir Commit changes.

# HR Analytics Dashboard | Power BI

An end-to-end HR Analytics dashboard built in Power BI to answer one question: **who is leaving the company, and why?**

![Dashboard](HR_Dashboard.png)

## Business Questions
- How big is the workforce and how fast is it changing?
- Which departments and job levels have the highest attrition?
- Why are employees leaving?
- How is the hiring funnel performing?
- How are employees rated?

## Dashboard
**5 KPIs:** Total Headcount, Attrition %, Voluntary Exit %, Avg Tenure (Years), Avg Rating

**6 Charts:** Attrition % by Department, Attrition % by Job Level, Top 6 Exit Reasons, Headcount vs Exits Trend, Hiring Funnel, Rating Distribution

**Slicers:** Department, City, Gender

## Key Insights
- Overall attrition is **28.5%**
- **Customer Support** has the highest attrition (39%)
- **Junior** employees leave the most (33%) vs Seniors (16%)
- **Higher Salary** and **Better Opportunity** are the top exit reasons
- Hiring funnel: 400 applied, 193 joined

## Data Model
Star schema with 7 tables plus a DAX Date table.

| Type | Tables |
|---|---|
| Dimension | Employee, Department, JobRole, Location, Date |
| Fact | Exits, Recruitment, Performance |

## Data Cleaning (Power Query)
- Removed duplicate rows
- Fixed mixed date formats and data types
- Trimmed spaces and standardised text (Gender, Exit Reason, Source)
- Handled blanks (Gender set to Unknown, others kept as null)

## Key DAX Measures
```
Total Headcount = CALCULATE(DISTINCTCOUNT(Employee[Employee_ID]), Employee[Employment_Status] = "Active")

Attrition % = DIVIDE(DISTINCTCOUNT(Exits[Employee_ID]), DISTINCTCOUNT(Employee[Employee_ID]))

Voluntary Exit % = DIVIDE(CALCULATE(COUNTROWS(Exits), Exits[Exit_Type] = "Voluntary"), COUNTROWS(Exits))

Avg Rating = AVERAGE(Performance[Rating])

Headcount Trend =
VAR d = MAX('Date'[Date])
VAR Joined = CALCULATE(COUNTROWS(Employee), USERELATIONSHIP('Date'[Date], Employee[Join_Date]), FILTER(ALL('Date'), 'Date'[Date] <= d))
VAR Left = CALCULATE(COUNTROWS(Exits), FILTER(ALL('Date'), 'Date'[Date] <= d))
RETURN Joined - Left
```

## Files
- `HR_Dashboard.pbix`: Power BI report
- `HR_Analytics_Data.xlsx`: dataset
- `HR_Dashboard.png`: dashboard screenshot

## Tools
Power BI, Power Query, DAX, Excel

## Note
This project uses a **sample dataset created for practice**. It does not represent any real company.

## Author
**Kaiwalya Sakpal**: [LinkedIn](https://www.linkedin.com/in/kaiwalyasakpal)
