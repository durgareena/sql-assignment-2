# MySQL Assignment 2 – Querying Data

## Project Overview
This project focuses on practising SQL queries using MySQL. It covers data retrieval, filtering, sorting, grouping, aggregate functions, different types of JOINs, and window functions.

## Database Structure

**Database Tables:**

1. **Departments** – Stores department IDs and department names.
2. **Location** – Stores location IDs and location names.
3. **Employees** – Stores employee details, including employee ID, name, gender, age, hire date, designation, salary, department ID, and location ID.

## SQL Concepts Covered

### 1. Clauses & Operators
- DISTINCT – Retrieve unique salary values.
- ALIAS (AS) – Rename columns in query results.
- WHERE – Filter records based on conditions.
- AND – Apply multiple conditions.
- LIKE – Search for matching patterns.

### 2. Sorting and Grouping Data
- ORDER BY – Sort employees by department ID and salary.
- LIMIT – Retrieve the first five employees hired in 2018.

### 3. Aggregate Functions
- SUM() – Calculate the total salary in the Finance department.
- MIN() – Find the minimum employee age.

### 4. GROUP BY
- Find the maximum salary for each location.
- Calculate the average salary for designations containing 'Analyst'.

### 5. HAVING
- Find departments with fewer than three employees.
- Find locations where female employees have an average age below 30.

### 6. JOINS
- **INNER JOIN** – Retrieve employee names, designations, and department names.
- **LEFT JOIN** – Display all departments with their employee counts, including departments without employees.
- **RIGHT JOIN** – Display all locations with their assigned employees.
- **CROSS JOIN** – Generate all possible combinations of departments and locations.
- **SELF JOIN** – Find pairs of employees working in the same department, excluding self-pairs.

### 7. Window Functions
- **RANK()** – Rank employees based on salary.
- **DENSE_RANK()** – Rank employees by salary within each department.
- **SUM() OVER()** – Calculate the running total of salaries within each department.

## Technologies Used
- MySQL
- MySQL Workbench
- SQL

## Key Learning Outcomes
- Understanding SQL queries and data manipulation.
- Applying filtering, sorting, and grouping techniques.
- Working with aggregate functions.
- Understanding relationships between multiple tables.
- Implementing different types of JOINs.
- Using window functions for ranking and cumulative calculations.

## Conclusion
This assignment provides practical experience with MySQL querying techniques and helps build a strong foundation in SQL for data analysis and database management.
