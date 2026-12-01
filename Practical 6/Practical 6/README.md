# Student Performance Analytics Dashboard in Excel

## 1. Project Title
**Student Performance Analytics Dashboard in Excel**

## 2. Project Description
The Student Performance Analytics Dashboard is an Excel-based project designed to analyze and visualize student academic performance.

This project uses Excel formulas, charts, summary reports, and Pivot Table analysis to evaluate students' marks, calculate averages, identify toppers, and compare department-wise performance.

The main purpose of this project is to make student performance analysis easier, faster, and more organized.

## 3. Aim
To create an automated Student Performance Analytics Dashboard using Microsoft Excel formulas, charts, and data analysis techniques to analyze student performance and generate meaningful insights.

## 4. Objectives
- To store and manage student academic records.
- To calculate total marks and average marks automatically.
- To identify students who passed or failed.
- To find the highest and lowest marks.
- To identify the class topper.
- To analyze department-wise student performance.
- To represent student performance using charts.
- To summarize data using Pivot Table analysis.

## 5. Tools and Technologies Used
- **Microsoft Excel:** For data management and analysis.
- **Excel Formulas:** For automatic calculations.
- **Bar Chart:** For comparing students' total marks.
- **Pie Chart:** For visual representation of total marks.
- **Pivot Table Analysis:** For department-wise and gender-wise analysis.
- **GitHub:** For project documentation and sharing.

## 6. Workbook Structure

This project contains four interconnected worksheets.

### Sheet 1: Student Data
This sheet contains the academic records of 40 students.

The following details are included:
- Roll Number
- Student Name
- Department
- Gender
- Mathematics Marks
- DBMS Marks
- Python Marks
- Total Marks
- Average Marks
- Result (Pass/Fail)

### Sheet 2: Student Data Analysis Summary
This sheet provides an overall summary of student performance.

It includes:
- Total Number of Students
- Highest Total Marks
- Lowest Total Marks
- Class Average
- Number of Passed Students
- CSE Student Count
- Topper Name
- Department-wise Student Count
- Department-wise Average Marks

### Sheet 3: Chart
This sheet contains graphical representations of student performance.

Charts used:
- Bar Chart – Students' Total Marks
- Pie Chart – Student Total Marks

These charts help to understand and compare student performance visually.

### Sheet 4: Pivot Analysis
This sheet contains Pivot Table-based analysis.

It includes:
- Average Marks by Department
- Number of Students in Each Department
- Gender Count by Department

This analysis helps compare academic performance across different departments.

## 7. Excel Formulas Used

The following Excel formulas are used in this project:

| Formula | Purpose |
|---|---|
| SUM() | Calculates total marks |
| AVERAGE() | Calculates average marks |
| IF() | Determines Pass or Fail |
| MIN() | Finds the minimum marks |
| MAX() | Finds the maximum marks |
| COUNTA() | Counts students |
| COUNTIF() | Counts students based on conditions |
| AVERAGEIF() | Calculates department-wise average |
| INDEX() | Returns the topper's name |
| MATCH() | Finds the position of the highest marks |

### Examples of Formulas

**1. Total Marks**
```excel
=SUM(E6:G6)
```

**2. Average Marks**
```excel
=AVERAGE(E6:G6)
```

**3. Pass or Fail**
```excel
=IF(MIN(E6:G6)>=40,"Pass","Fail")
```

**4. Highest Total Marks**
```excel
=MAX('Student Data'!H6:H45)
```

**5. Lowest Total Marks**
```excel
=MIN('Student Data'!H6:H45)
```

**6. Total Students**
```excel
=COUNTA('Student Data'!A6:A45)
```

**7. Find Topper**
```excel
=INDEX('Student Data'!B6:B45,MATCH(MAX('Student Data'!H6:H45),'Student Data'!H6:H45,0))
```

## 8. Working of the Project

1. Enter student information and subject marks in the Student Data sheet.
2. Excel formulas calculate total marks and average marks.
3. The IF function automatically displays the Pass or Fail result.
4. The Summary sheet displays important academic statistics.
5. Charts represent student performance graphically.
6. Pivot Analysis provides department-wise and gender-wise information.

## 9. Expected Output

The project generates:
- Complete student performance records.
- Automatic calculation of total and average marks.
- Pass/Fail status of students.
- Overall performance summary.
- Department-wise performance analysis.
- Graphical representation using charts.
- Pivot Table-based data analysis.

## 10. Advantages
- Saves time and reduces manual calculations.
- Makes student records easier to manage.
- Provides quick academic performance analysis.
- Helps identify toppers and weak-performing students.
- Provides clear graphical representations.
- Improves data organization and decision-making.

## 11. Conclusion

The Student Performance Analytics Dashboard in Excel successfully demonstrates how Microsoft Excel can be used for student data management and academic performance analysis.

By using different Excel formulas, charts, and Pivot Table analysis, the project makes it easier to calculate marks, identify toppers, analyze results, and compare department-wise performance.

This project improves practical knowledge of Excel and demonstrates the importance of data analysis in educational institutions.

## 12. Project Author

**Name:** Jiya Bhiwagade  
**PRN:** 26070521305  
**College:** SIT Nagpur  
**University:** Symbiosis International University  
**Course:** Computer Science

---

**Project Status:** Completed  
**Project Type:** Excel Data Analysis and Dashboard
