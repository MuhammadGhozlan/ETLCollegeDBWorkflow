## SSIS ETL Showcase Agenda

**Project Overview:** Demonstrating a robust ETL (Extract, Transform, Load) pipeline using SSIS to consolidate departmental, student, and course data from SQL Server, Excel, and CSV sources into a unified SQL Server destination.

- **Introduction to ETL & SSIS:** Core concepts and the role of SQL Server Integration Services.
- **Environment Setup:** Overview of Visual Studio 2026 (Integration Services Project), SSMS, Excel, and Flat Files.
- **Source Data Analysis:**
  - **SQL Server:** Department, Student, and Course relational data.
  - **Excel:** Supplemental Course information.
  - **CSV (Flat File):** Detailed Student records.
- **Control Flow:** Organizing the workflow and task execution order.
- **Data Flow Task:**
  - **Extraction:** Connecting to OLE DB, Excel, and Flat File sources.
  - **Transformation:** Implementing Data Conversion to ensure data type compatibility across sources.
  - **Loading:** Mapping and inserting data into destination SQL Server tables.
- **Execution & Validation:** Running the package and verifying results in SSMS.
- **Q&A and Best Practices**


# SQL Scripts for SSIS ETL Showcase

## Source Database: `University_Source`

This database contains the initial relational data for departments, internal student records, and courses.

```sql
CREATE DATABASE University_Source;
GO

USE University_Source;
GO

-- Departments Table
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName NVARCHAR(100) NOT NULL
);

-- Students_Internal Table
CREATE TABLE Students_Internal (
    StudentID INT PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    DeptID INT FOREIGN KEY REFERENCES Departments(DeptID)
);

-- Courses_Internal Table
CREATE TABLE Courses_Internal (
    CourseID NVARCHAR(10) PRIMARY KEY,
    CourseName NVARCHAR(100) NOT NULL
);

-- Insert Hypothetical Data
INSERT INTO Departments (DeptID, DeptName)
VALUES
    (101, 'Computer Science'),
    (102, 'Mathematics');

INSERT INTO Students_Internal (StudentID, Name, DeptID)
VALUES
    (501, 'Alice Johnson', 101),
    (502, 'Bob Smith', 102);

INSERT INTO Courses_Internal (CourseID, CourseName)
VALUES
    ('CS101', 'Intro to Programming'),
    ('MA101', 'Calculus I');

GO
```
## Destination Database: `University_Warehouse`

This is the target database where data from SQL Server, Excel, and CSV will be consolidated after the ETL process.

```sql
CREATE DATABASE University_Warehouse;
GO

USE University_Warehouse;
GO

-- Target Table for Consolidated Student Data
CREATE TABLE Dim_Student_Master (
    StudentID INT PRIMARY KEY,
    Name NVARCHAR(100),
    Email NVARCHAR(150),
    DeptName NVARCHAR(100),
    EnrollmentDate DATE
);

-- Target Table for Consolidated Course Data
CREATE TABLE Dim_Course_Master (
    CourseID NVARCHAR(10) PRIMARY KEY,
    CourseName NVARCHAR(100),
    Credits INT,
    Semester NVARCHAR(20)
);

GO
```
## Flat File Structure (`Students_External.csv`)

Use this structure for the CSV file:

```csv
StudentID,Email,EnrollmentDate
501,alice.j@univ.edu,2026-01-15
502,b.smith@univ.edu,2026-01-16
```
## Excel Data Structure (`Courses_Extra.xlsx`)

Create a sheet named `Course_Details` with the following data:

| CourseID | Credits | Semester  |
|----------|---------|-----------|
| CS101    | 4       | Fall 2026 |
| MA101    | 3       | Fall 2026 |
