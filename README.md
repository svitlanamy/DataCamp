# Data Engineering Learning Path (DataCamp)

Python notebooks and small projects from my DataCamp Data Engineer track. I am an Oracle SQL and PL/SQL engineer with 8+ years of data migration and integration experience, and this repository covers my move into Python-based data engineering.

- **Certification:** DataCamp Data Engineer Associate (Oct 2026)
- **In progress:** DataCamp Data Engineer certification (Python)

## Projects

### Cleaning Bank Marketing Campaign Data
`Projects/Cleaning Bank Marketing Compaign Data/`

Cleaned and restructured a bank's marketing campaign dataset with pandas, so it could be loaded into a PostgreSQL database and reused for future campaigns.

- Split one raw CSV into three tables: `client`, `campaign` and `economics`, linked by `client_id`
- Standardized text values, converted "unknown" values to nulls, and mapped yes/no fields to booleans
- Built a proper `last_contact_date` from separate day and month columns
- Saved each table as a clean CSV with the data types the target database expects

**Skills:** Python, pandas, NumPy, data cleaning, data type conversion, preparing data for a relational database

### User Registration Validation
`Projects/RegisterAppUsers/`

A small Python module that validates new user sign-ups before registering them.

- Separate functions check the name, the email format and domain, and password strength
- Raises clear errors for invalid input and handles them in the registration function

**Skills:** Python functions, docstrings, input validation, exception handling, splitting code into modules

## Course notebooks

| Notebook | Topics |
| --- | --- |
| Introduction to Data Engineering (parts 1 and 2) | Data pipelines, ETL, databases and data engineering tools |
| Introduction to Importing Data in Python | Reading flat files, Excel and other formats |
| Intermediate Importing Data in Python | Importing data from the web and APIs |
| Streamlined Data Ingestion with pandas | Loading CSV, Excel, databases and JSON into pandas |
| Introduction to APIs in Python | Working with REST APIs and JSON |
| Cleaning Data in Python | Handling missing values, data types, duplicates and inconsistent text |
| Intermediate Python for Developers | Functions, modules and working with packages |
| Writing Efficient Python Code | Faster loops, built-ins, pandas performance and profiling |

## Tools

Python, pandas, NumPy, Jupyter Notebook, Git
