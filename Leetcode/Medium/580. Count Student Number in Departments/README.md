---
Difficulty: Medium
Date: 2025-07-29
---

# 580. Count Student Number in Departments

## SQL Insert Statements for Student and Department Tables

Here are the PostgreSQL-compatible commands to create and populate both tables with the provided data:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results.

### Reference SQL Solution

```sql
-- Create Department table
CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

-- Create Student table with foreign key
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    gender VARCHAR(1),
    dept_id INT REFERENCES Department(dept_id)
);

-- Insert data into Department table
INSERT INTO Department (dept_id, dept_name) VALUES
(1, 'Engineering'),
(2, 'Science'),
(3, 'Law');

-- Insert data into Student table
INSERT INTO Student (student_id, student_name, gender, dept_id) VALUES
(1, 'Jack', 'M', 1),
(2, 'Jane', 'F', 1),
(3, 'Mark', 'M', 2);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
