Project Requirement – Real Estate Management System
1. Introduction

The Real Estate Management System is a database-driven project developed using Oracle SQL and PL/SQL.
The system is designed to manage real estate business operations such as property listing, customer registration, agent handling, bookings, payments, maintenance tracking, and ownership transfer in an organized and efficient manner.

2. Problem Statement

Manual handling of real estate data leads to:

Data inconsistency
Duplicate records
Slow data retrieval
Poor tracking of bookings and payments

This project aims to automate these operations using a structured relational database and PL/SQL business logic.

3. Objectives

To store and manage property details securely
To maintain customer and agent information
To automate property booking and cancellation
To track payments and prevent over-payment
To manage maintenance issues
To handle ownership transfer after full payment
To maintain audit logs for critical operations

4. Scope of the Project

The system covers:

Property management (Flat, Villa, Plot)
Customer registration and profile tracking
Agent performance monitoring
Booking and payment management
Maintenance request handling
Ownership transfer process

This project focuses only on database-level implementation.

5. System Requirements

# Hardware Requirements

Processor: Intel i3 or above
RAM: 4 GB minimum
Hard Disk: 20 GB free space

# Software Requirements

Oracle Database (11g / 12c / 19c)
SQL*Plus or Oracle SQL Developer
Windows / Linux Operating System

6. Database Design

The system uses 8 relational tables:

PROPERTY_MASTER
CUSTOMER_MASTER
AGENT_MASTER
BOOKING_MASTER
PAYMENT_MASTER
AINTENANCE_MASTER
OWNERSHIP_MASTER
AUDIT_LOG

Relationships are implemented using primary keys and foreign keys to maintain data integrity.

7. Functional Requirements

Add, update, and view properties
Register customers and agents
Book and cancel properties
Record payments with validation
Raise and close maintenance requests
Transfer property ownership
Generate audit logs automatically

8. Non-Functional Requirements

Data accuracy and consistency
Fast query performance using indexes
Secure data handling
Scalability for future enhancements

9. Conclusion

The Real Estate Management System provides a robust, automated, and efficient database solution for managing real estate operations using SQL and PL/SQL.
It ensures data integrity, automation, and improved performance.
