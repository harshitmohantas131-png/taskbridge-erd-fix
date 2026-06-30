# TaskBridge ER Diagram Fix

## Overview

This project redesigns the TaskBridge Entity Relationship Diagram (ERD) and implements the corrected database schema in PostgreSQL.

---

## Problems in the Original ERD

The original ER diagram contained several design issues:

- Missing primary keys in all tables.
- Missing foreign key relationships.
- Project owner stored as `owner_name` instead of referencing a user.
- Tasks stored `project_name` and `assigned_user` as text instead of IDs.
- UserProjects stored names rather than references.
- Invalid SQL data types such as `ID` and `VAR`.
- Lack of normalization, causing redundancy and poor data integrity.

---

## Corrected Design

The database was redesigned by:

- Adding primary keys to every table.
- Adding foreign key constraints between related tables.
- Replacing text-based references with ID-based relationships.
- Introducing proper many-to-many relationships using the `UserProjects` table.
- Adding `NOT NULL` and `UNIQUE` constraints.
- Normalizing the schema to improve scalability and maintainability.

---

## Database Schema

The final schema contains four tables:

- **Users** – stores user information.
- **Projects** – stores project details and references the project owner.
- **Tasks** – stores tasks assigned to users within projects.
- **UserProjects** – manages the many-to-many relationship between users and projects.

The schema enforces referential integrity using primary keys and foreign keys, ensuring consistent and reliable data.

Assignment completed by Harshit Mohanta.