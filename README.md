# CREATE-SALARY-IN-SQL
# Faculty Management System (SQL)

## Project Overview
This SQL project demonstrates basic database operations using MySQL.

use college;
CREATE TABLE Faculty(
    Faculty_ID INT PRIMARY KEY,
    Faculty_Name VARCHAR(50),
    Branch VARCHAR(50),
    Age INT,
    Salary DECIMAL(10,2)
);
INSERT INTO Faculty (Faculty_ID, Faculty_Name, Branch, Age, Salary)
VALUES
(101, 'Atul Mishra', 'Computer Science', 22, 50000.00),
(102, 'Rahul Sharma', 'Information Technology', 30, 55000.00),
(103, 'Priya Singh', 'Electronics', 28, 52000.00),
(104, 'Amit Verma', 'Mechanical', 35, 60000.00),
(105, 'Neha Gupta', 'Civil', 29, 54000.00),
(106, 'Rohit Kumar', 'Electrical', 32, 58000.00),
(107, 'Sneha Patel', 'Computer Science', 27, 53000.00),
(108, 'Vikas Yadav', 'Information Technology', 31, 57000.00),
(109, 'Pooja Mishra', 'Electronics', 26, 51000.00),
(110, 'Arjun Singh', 'Mechanical', 34, 62000.00);
SELECT * FROM Faculty;
