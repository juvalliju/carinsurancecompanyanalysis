# Car Sales Database

A MySQL database project for a synthetic car dealership. The setup
script creates a relational database structure and populates it with
sample data covering vehicle inventory, customers, fuel types, customer
statuses, and completed sales.

## Project contents

-   `carsales_setup (1).sql` --- creates the database tables,
    constraints, relationships, and sample records.
-   `README.md` --- project overview and setup instructions.

## Technology

-   **Database:** MySQL 8.0.16 or later
-   **Storage engine:** InnoDB
-   **Character set:** `utf8mb4`
-   **Collation:** `utf8mb4_unicode_ci`
-   **Currency:** GBP (£)

MySQL 8.0.16 or later is required because the script uses enforced
`CHECK` constraints.

## Database structure

The project contains five tables:

  -----------------------------------------------------------------------
  Table                   Purpose                 Main information
  ----------------------- ----------------------- -----------------------
  `fuel`                  Stores fuel categories  Fuel ID and fuel type

  `status`                Stores customer         Status ID and status
                          statuses                name

  `car`                   Stores dealership       VIN, registration,
                          inventory               make, model, year,
                                                  mileage, fuel type,
                                                  colour, prices, and
                                                  acquisition date

  `customer`              Stores customer details Name, email, phone,
                                                  city, postcode, and
                                                  status

  `sale`                  Stores completed sales  Car sold, customer,
                                                  sale date, and sale
                                                  price
  -----------------------------------------------------------------------

### Relationships

-   One fuel type can be associated with many cars.
-   One customer status can be associated with many customers.
-   One car can appear in at most one sale.
-   A customer can be associated with multiple sales.
-   Each sale references one car and one customer.

Foreign keys enforce these relationships. Updates and deletions that
would violate the relationships are restricted.

## Sample data

The SQL setup script inserts the following synthetic records:

  Table          Records
  ------------ ---------
  `fuel`               5
  `status`             3
  `car`               84
  `customer`          66
  `sale`              48

Fuel categories include Petrol, Diesel, Electric, Hybrid, and Plug-in
Hybrid. Customer statuses include Potential, Active, and Inactive.

All sample information is fictional and intended for learning and
database exercises.

## Setup and installation

1.  Open your MySQL client (for example, MySQL Workbench).
2.  Select an **empty, student-owned teaching database/schema**. The
    script does not create a database.
3.  Open `carsales_setup (1).sql`.
4.  Execute the complete script.
5.  Check the final `carsales_result` message and verify the table
    counts.

Example verification queries:

``` sql
SHOW TABLES;

SELECT 'fuel' AS table_name, COUNT(*) AS record_count FROM fuel
UNION ALL
SELECT 'status', COUNT(*) FROM status
UNION ALL
SELECT 'car', COUNT(*) FROM car
UNION ALL
SELECT 'customer', COUNT(*) FROM customer
UNION ALL
SELECT 'sale', COUNT(*) FROM sale;
```

## Installation safeguards

The setup script includes safeguards to reduce the risk of overwriting
existing work:

-   A database/schema must already be selected.
-   If any of the target tables or views (`fuel`, `status`, `car`,
    `customer`, or `sale`) already exists in the selected schema,
    installation is blocked before the script creates or inserts
    anything.
-   The script does not create or delete databases, automatically reset
    tables, or disable foreign-key checks.
-   Table creation follows dependency order so referenced tables exist
    before their dependent tables.
-   The sample-data inserts are grouped in a transaction. If an insert
    fails, stop execution and roll back the transaction rather than
    committing partial data.
-   MySQL DDL statements can auto-commit, so the table-creation phase is
    not covered by the data transaction.
-   Rerunning the script in a schema where the target tables now exist
    is deliberately blocked.

**Important:** Run this script only in a suitable empty teaching schema.
Do not run it in a schema containing existing project tables or data.

## Data integrity rules

The schema applies primary keys, unique constraints, foreign keys, and
`CHECK` constraints. Examples include:

-   Each car has a unique VIN and registration.
-   Each customer has a unique email address.
-   Car years must be between 2000 and 2100.
-   Car mileage must be between 0 and 300,000.
-   Purchase prices must be greater than zero.
-   Asking prices must be at least the purchase price.
-   Sale prices must be greater than zero.
-   A car and customer referenced by a sale must exist.

## Scope

This repository contains the SQL database setup and synthetic seed data.
The supplied script does not define a front-end application, API,
reporting dashboard, or a set of business-analysis queries.
