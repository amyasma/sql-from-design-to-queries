# SQL From Design to Queries

## Overview
This repository provides a practical, step-by-step guide to designing and implementing a relational database using SQL. It walks through the full lifecycle of database development, including conceptual modeling, logical design, physical schema implementation, and query construction.

The goal is to help beginners understand how relational databases are structured and how SQL is used to store, manage, and retrieve data effectively.

---

## What You Will Learn
- How to design a relational database from a real-world scenario
- How to create ER (Entity Relationship) models
- How to convert conceptual models into logical schemas
- How to implement physical database structures using SQL
- How to write and execute SQL queries ranging from basic to advanced
- How to use joins, subqueries, aggregation, and conditional logic

---

## Database Scenario
The project models a simplified academic system that manages:

- Students
- Departments
- Instructors
- Courses
- Semester enrollments

It also resolves many-to-many relationships using junction tables:
- CoursesTaken
- SemestersTaken

---

## Project Structure
sql-database-project/
│
├── report/ Full project documentation
├── conceptual_model/ ER diagrams and conceptual design
├── logical_model/ Relational schema design
├── physical_model/ Crow’s Foot diagram
├── database_schema/ SQL CREATE TABLE statements
├── data/ INSERT statements and dataset
├── queries/ SQL queries (basic to advanced)
└── results/ Query output screenshots


---

## Key Features

### Database Design
- Normalized relational schema
- Primary and foreign key constraints
- Proper handling of many-to-many relationships

### SQL Implementation
- Table creation using DDL (CREATE TABLE)
- Data insertion using INSERT statements
- Referential integrity using foreign keys

### Query Techniques
- SELECT with ORDER BY
- INNER JOIN across multiple tables
- LEFT OUTER JOIN comparisons
- Single-row and multi-row subqueries
- Aggregation using GROUP BY
- CASE statements for conditional logic
- NOT IN and NOT EXISTS filtering

---

## Example Queries Covered
- Retrieve full table data ordered by primary key
- Join students, courses, and instructors
- Compare INNER JOIN vs LEFT JOIN behavior
- Identify missing or null values
- Aggregate instructor workload
- Filter using subqueries and conditional logic

---

## How to Use This Repository

1. Create a database in your SQL environment:
   CREATE DATABASE Student;
   USE Student;
2. Run the schema file:
   database_schema/schema.sql
3. Insert sample data:
   data/insert_data.sql
4. Run queries from:
   queries/
5. View results in:
   results/

## Purpose
This project is intended as a learning resource for beginners who want to understand how relational databases are designed and implemented in practice using SQL. It demonstrates how theoretical design concepts translate into real database systems.

## Summary
This guide demonstrates the complete workflow of relational database development. It begins with conceptual modeling, progresses through logical and physical design, and ends with SQL implementation and data querying.

By following this structure, beginners can understand how real-world database systems are built and how SQL is used to manage structured data efficiently.
