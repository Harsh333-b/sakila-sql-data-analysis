# Sakila Database – SQL Data Analysis Project

## Project Overview

This project focuses on exploring and analyzing the **MySQL Sakila Sample Database** using SQL. Sakila represents a DVD rental business and contains relational data about customers, films, actors, categories, inventory, rentals, payments, staff, stores, and geographical locations.

The project is designed to develop practical SQL and Data Analyst skills by solving business-oriented questions, performing relational data analysis, and extracting meaningful insights from a structured database.

It covers the complete analytical workflow, starting with database understanding and basic queries and progressing to customer segmentation, revenue analysis, time-based analysis, window functions, and advanced business case studies.

## Project Objectives

- Understand the structure of a normalized relational database.
- Explore tables, columns, records, and relationships.
- Retrieve and analyze data using SQL queries.
- Perform customer, film, rental, and revenue analysis.
- Evaluate store and staff performance.
- Apply aggregate functions, joins, subqueries, and CTEs.
- Use window functions for ranking and time-based analysis.
- Convert business problems into SQL-based analytical solutions.
- Strengthen practical SQL skills for Data Analyst interviews.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| MySQL | Database management and querying |
| MySQL Workbench | SQL development and database visualization |
| SQL | Data exploration and analysis |
| Sakila Sample Database | Relational dataset for analysis |
| MySQL Workbench Model (.mwb) | Visual representation of database relationships |

## Database Information

The Sakila database models a DVD rental business. It contains interconnected tables that represent the company's customers, products, transactions, operations, and geographical information.

### Main Database Tables

The database includes 16 base tables:

| Category | Tables |
|---|---|
| People | actor, customer, staff |
| Film / Product | film, category, language, film_actor, film_category, film_text |
| Operations | inventory, rental, payment |
| Stores | store |
| Geography | address, city, country |

### Important Table Relationships

Some important relationships used during analysis include:

- `customer` → `rental`: Customer rental activity.
- `rental` → `inventory`: Physical film copies rented.
- `inventory` → `film`: Film information.
- `rental` → `payment`: Payment transactions.
- `film` → `film_category` → `category`: Film category information.
- `customer` → `address` → `city` → `country`: Customer geographical information.
- `payment` → `staff`: Staff members who processed payments.
- `staff` → `store`: Store-level staff information.

These relationships allow analysis across multiple business dimensions.

## Project Folder Structure

```text
sakila-sql-data-analysis/
│
├── Dataset/
│   ├── sakila-schema.sql
│   └── sakila-data.sql
│
├── SQL_Analysis/
│   └── sakila_Project_Solution.sql
│
├── Question_Bank/
│   └── Sakila_SQL_Data_Analysis_Question_Bank.pdf
│
├── Database_Model/
│   └── sakila.mwb
│
└── README.md
```

**Folder descriptions:**

- **Dataset:** Original Sakila database schema and sample data scripts.
- **SQL_Analysis:** SQL queries and solutions developed for analytical questions.
- **Question_Bank:** Structured SQL practice questions, business problems, and case studies.
- **Database_Model:** MySQL Workbench database model for understanding table relationships.

## Project Workflow

1. **Database Setup:** Created the Sakila database using the schema and data SQL scripts.
2. **Database Exploration:** Examined tables, columns, records, and relationships.
3. **Data Understanding:** Explored customer, film, rental, payment, and store information.
4. **Business Question Identification:** Used the question bank to define analytical problems.
5. **SQL Query Development:** Wrote queries using filtering, grouping, joins, and aggregations.
6. **Advanced SQL Analysis:** Applied CTEs, subqueries, ranking, and window functions.
7. **Result Interpretation:** Used query outputs to understand business performance and customer behavior.

## Business Analysis Areas

The project covers the following analytical areas:

### 1. Data Understanding and Exploration
- Customer and film counts.
- Active and inactive customer distribution.
- Film ratings and categories.
- Rental and payment date ranges.
- Daily and monthly rental activity.

### 2. Customer Analysis
- Total spending by customer.
- Top customers based on spending.
- Customer rental frequency.
- Customers with no rental or payment activity.
- Customer revenue contribution.
- Customer segmentation based on spending.

### 3. Film and Product Analysis
- Most rented films.
- Films generating the highest revenue.
- Films that have never been rented.
- Film performance by category.
- Rental rate and replacement cost analysis.
- Most popular films in each category.

### 4. Rental and Inventory Analysis
- Number of rentals by film.
- Rental activity by customer.
- Staff-wise rental performance.
- Average rental duration.
- Repeated film rentals.
- Inventory availability and rental demand.

### 5. Revenue and Financial Analysis
- Total revenue.
- Monthly revenue trends.
- Revenue by store and staff member.
- Revenue by film category.
- Revenue by customer country.
- Average transaction value.
- Revenue contribution analysis.

### 6. Customer Segmentation and Value
- Low-, medium-, and high-spending customers.
- High-frequency and high-value customers.
- Top 10% customers by revenue.
- Customer spending distribution.
- Average revenue per customer by store.

### 7. Time-Based Analysis
- Monthly revenue trends.
- Previous month's revenue.
- Month-over-month growth.
- Cumulative revenue.
- First and most recent rental dates.
- Customer rental activity over time.

### 8. Window Function Analysis
- `ROW_NUMBER()` for sequential numbering.
- `RANK()` and `DENSE_RANK()` for ranking.
- `LAG()` for previous-period comparisons.
- `LEAD()` for next-event analysis.
- Top customers by store.
- Top films by category.

### 9. Advanced Business Analysis
- Customer inactivity and rental behavior.
- High inventory versus low rental demand.
- Underperforming films.
- Revenue and rental performance comparisons.
- Store performance evaluation.
- Customer category preferences.

### 10. Interview and Advanced SQL Challenges
- Second-highest spending customer.
- Top customers from each country.
- Monthly revenue growth calculations.
- Cumulative revenue analysis.
- Customers renting across all film categories.
- Top 10% customer identification.

## SQL Concepts Practiced

The project provides practical experience with:

| SQL Concept | Application |
|---|---|
| SELECT and DISTINCT | Data retrieval and unique values |
| WHERE | Filtering records |
| ORDER BY and LIMIT | Sorting and top-N analysis |
| GROUP BY | Aggregation by business dimensions |
| HAVING | Filtering aggregated results |
| INNER JOIN | Combining related tables |
| LEFT JOIN | Retaining records without matching activity |
| Aggregate Functions | COUNT, SUM, AVG, MIN, MAX |
| CASE WHEN | Conditional classification |
| Subqueries | Nested analytical calculations |
| Common Table Expressions | Organizing complex queries |
| Date Functions | Rental and payment date analysis |
| Window Functions | Ranking and sequential analysis |
| ROW_NUMBER() | Identifying first and latest records |
| RANK() and DENSE_RANK() | Business rankings |
| LAG() and LEAD() | Comparing previous and next records |
| NTILE() | Customer segmentation |

## Database Installation and Execution

Follow these steps to run the project locally.

### Step 1: Install MySQL

Install MySQL Server and MySQL Workbench on your system.

### Step 2: Create the Sakila Database

Download or use the provided Sakila database scripts:

- `sakila-schema.sql`
- `sakila-data.sql`

### Step 3: Execute the Schema Script

Open MySQL Workbench, connect to your MySQL Server, open `sakila-schema.sql`, and execute the script.

This creates the database structure and related database objects.

### Step 4: Load the Sample Data

Open and execute `sakila-data.sql` to populate the database.

### Step 5: Select the Database

```sql
USE sakila;
```

### Step 6: Verify the Database

```sql
SHOW TABLES;

SELECT COUNT(*) FROM customer;
SELECT COUNT(*) FROM film;
SELECT COUNT(*) FROM rental;
SELECT COUNT(*) FROM payment;
```

### Step 7: Run the Analysis Queries

Open `SQL_Analysis/sakila_Project_Solution.sql` and execute the queries after setting the Sakila database as the active schema.

**Note:** The analysis script may need to be executed in sections rather than all at once, depending on the query structure and database version.

## Learning Outcomes

Through this project, I practiced:

- Working with a real-world-style relational database.
- Understanding primary keys, foreign keys, and table relationships.
- Writing SQL queries involving multiple table joins.
- Performing business-oriented data analysis.
- Calculating customer spending and revenue metrics.
- Analyzing rental patterns and product performance.
- Using advanced SQL techniques such as CTEs and window functions.
- Solving analytical problems commonly encountered in Data Analyst roles and SQL interviews.

## Future Improvements

- Validate and optimize all analytical queries.
- Add query outputs and key business insights.
- Develop an interactive dashboard using Power BI.
- Document important findings and recommendations.
- Expand the project with additional business case studies.

## References and Learning Resources

- [Official MySQL Sakila Documentation](https://dev.mysql.com/doc/sakila/en/)
- [Sakila Database Installation Guide](https://dev.mysql.com/doc/sakila/en/sakila-installation.html)
- [Sakila Database Structure](https://dev.mysql.com/doc/sakila/en/sakila-structure.html)
- [MySQL Documentation](https://dev.mysql.com/doc/)

## Conclusion

The Sakila SQL Data Analysis Project provides practical experience in relational database exploration, business problem-solving, and analytical query development.

By working through customer, film, rental, revenue, inventory, and store-related questions, this project helped strengthen my understanding of SQL fundamentals and advanced analytical techniques required for Data Analyst roles.

---

**Project Type:** SQL Data Analysis  
**Database:** MySQL Sakila Sample Database  
**Tools:** MySQL, MySQL Workbench, SQL  
**Focus Areas:** Data Exploration, Business Analysis, Customer Analytics, Revenue Analysis, Advanced SQL
