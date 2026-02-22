# Library-Management-system-SQL

**Project Title**: Library Management System

**Level**: Intermediate

This project demonstrates the implementation of a Library Management System using SQL. It includes creating and managing tables, performing CRUD operations, and executing SQL queries. The goal is to showcase skills in database design, manipulation, and querying.

# Objectives

1.Set up the Library Management System Database: Create and populate the database with tables for branches, employees, members, books, issued status, and return status.

2.CRUD Operations: Perform Create, Read, Update, and Delete operations on the data.

3.CTAS (Create Table As Select): Utilize CTAS to create new tables based on query results.

# Project Structure 
**1) Database Setup**

![image alt](https://github.com/snehamuthurajsditc-debug/Library-Management-system-SQL/blob/29e44711872355fd80016db02bda1138bfafb3fb/erd.png)

**.Database Creation:** Created a database named library_management.db

**.Table Creation:** Created tables for branches, employees, members, books, issued status, and return status. Each table includes relevant columns and relationships.

# 2) CRUD Operations

**.Create:** Inserted sample records into the books table.

**.Read:** Retrieved and displayed data from various tables.

**.Update:** Updated records in the employees table.

**.Delete:** Removed records from the members table as needed.

# Basic Tasks

**Task 1**- CREATE A NEW BOOK RECORD

**Task 2** - UPDATE AN EXISTING MEMBER'S ADDRESS

**Task 3** - DELETE A RECORD FROM THE ISSUED STATUS TABLE
Objective: DELETE RECORD ISSUED_ID ='IS140' FROM THE ISSUED_STATUS TABLE.

**Task 4** -  RETRIEVE ALL BOOKS ISSUED BY A SPECIFIC EMPLOYEE
Objective: SELECT ALL BOOKS ISSUED BY THE EMPLOYEE WITH EMP_ID='E101'

**Task 5** - LIST MEMBERS WHO HAVE ISSUED MORE THAN ONE BOOKS
Objective: USE GROUP BY TO FIND MEMBERS WHO HAVE ISSUED MORE THAN ONE BOOK

# 3. CTAS (Create Table As Select)

**Task 6** - CREATE SUMMARY TABLES: USED CTAS TO GENERATE NEW TABLES BASED ON QUERY RESULTS-EACH BOOK & TOTAL_ISSUED_COUNT

# 4. Data Analysis & Findings

**Task 7** - RETRIEVE ALL BOOKS IN A SPECIFIC CATEGORY

**Task 8** - FIND TOTAL RENTAL INCOME BY CATEGORY

**Task 9** - LIST MEMBERS WHO REGISTERED IN THE LAST 180 DAYS IF NOT INSERT NEW DATA 

**Task 10** - LIST EMPLOYEES WITH THEIR BRANCH MANAGER'S NAME AND THEIR BRANCH DETAILS

**Task 11** - CREATE A TABLE OF BOOKS WITH RENTAL PRICE ABOOVE A CERTAIN THRESHOLD 7USD

**Task 12** - RETRIEVE THE LIST OF BOOKS NOT YET RETURNED 

# Reports
**Database Schema:** Detailed table structures and relationships.

**Data Analysis:** Insights into book categories, employee salaries, member registration trends, and issued books.

**Summary Reports:** Aggregated data on high-demand books and employee performance.

# Conclusion
This project demonstrates the application of SQL skills in creating and managing a library management system. It includes database setup, data manipulation, providing a solid foundation for data management and analysis.
