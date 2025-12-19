# DDL – Table Creation Scripts

# Overview

This folder contains Data Definition Language (DDL) scripts used to create all database tables required for the Real Estate Management System project.

Each SQL file in this directory defines a single table, making the database structure modular, readable, and easy to maintain.

# Tables Included

The following tables are created in this folder:

# PROPERTY_MASTER
Stores property details such as name, type, location, price, and status.

# CUSTOMER_MASTER
Maintains customer information including contact details and address.

# AGENT_MASTER
Stores real estate agent details and commission percentage.

# BOOKING_MASTER
Manages property booking records and booking status.

# PAYMENT_MASTER
Records payment transactions linked to bookings.

# MAINTENANCE_MASTER
Tracks maintenance issues raised for properties.

# OWNERSHIP_MASTER
Stores ownership transfer details after successful payment.

# AUDIT_LOG
Maintains logs of critical database operations for auditing purposes.

# Key Features

Primary keys uniquely identify each record
Foreign keys enforce relationships between tables
CHECK constraints validate allowed values
Supports triggers, views, and stored procedures

# Execution Instructions

Execute these scripts before running any DML, indexes, views, procedures, or triggers
Follow the order mentioned in EXECUTION-ORDER.md