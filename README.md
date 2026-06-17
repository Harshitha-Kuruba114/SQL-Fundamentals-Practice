# SQL Fundamentals Practice

This repository contains my hands-on SQL practice while learning database fundamentals.

## Topics Covered

- Database Concepts
- Tables, Rows, and Columns
- Primary Keys
- Foreign Keys
- SELECT Statements
- INSERT Statements
- Aggregate Functions
- SQL JOINS

## Practice Queries

### View Students Table

```sql
SELECT * FROM students;
View Marks Table
SELECT * FROM marks;
INNER JOIN Example
SELECT s.id,
       s.name,
       s.age,
       m.marks
FROM students s
INNER JOIN marks m
ON s.id = m.student_id;
