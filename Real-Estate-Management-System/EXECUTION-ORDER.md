# Execution Order – Real Estate Management System

This document explains the correct sequence for executing SQL and PL/SQL scripts in the Real 
Estate Management System project.
Following this order ensures that dependencies, constraints, and validations work correctly.


# Create Tables (DDL)

Run all table creation scripts first to create the database structure.

# Folder: 01-DDL-Tables

Execution order:

01-Create-Property-Master.sql
02-Create-Customer-Master.sql
03-Create-Agent-Master.sql
04-Create-Booking-Master.sql
05-Create-Payment-Master.sql
06-Create-Maintenance-Master.sql
07-Create-Ownership-Master.sql
08-Create-Audit-Log.sql
09-Create-All-Constraints.sql (if separate)

✔ Creates all base tables with primary and foreign keys.

# Insert Sample Data (DML)

Insert initial data for testing and demonstration.

# Folder: 02-DML-Sample-Data

Execution order:

01-Insert-Property-Data.sql
02-Insert-Customer-Data.sql
03-Insert-Agent-Data.sql
04-Insert-Booking-Data.sql
05-Insert-Payment-Data.sql
06-Insert-Maintenance-Data.sql
07-Insert-Ownership-Data.sql
08-Seed-Data-Complete.sql

✔ Ensures parent tables are populated before child tables.

# Create Indexes

Improve query performance on frequently accessed columns.

# Folder: 03-Indexes

Run all index scripts after data insertion.

✔ Speeds up search, join, and filtering operations.

# Create Views

Create read-only views for simplified data access.

# Folder: 04-Views

✔ Used for reporting, dashboards, and front-end queries.

# Create Stored Procedures

Add business logic using PL/SQL procedures.

# Folder: 05-Stored-Procedures

✔ Handles booking, payment, maintenance, and ownership operations.

# Create Triggers

Add automatic validations and audit logic.

# Folder: 06-Triggers

✔ Enforces business rules like:

# Prevent invalid bookings
# Avoid over-payment
# Block updates on sold properties
# Maintain audit logs