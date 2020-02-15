# [Database Normalization Intro](https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/)

DB normalization is the process of organizing a db into specific sets of tables and columns such that each table is about a specific topic with only supporting data included. You want to make tables handle very specific sets of data such that they reduce the number of duplicate data within the database. This should also protect against issues that may step from database modifications.

## Why normalize a database?

1. minimize duplicate data
2. minimize data modification issues
3. simplify queries

## Possible anomalies & issues

* **Insert anomaly**: Occurs when you are unable to add a record unless you have info for the entire row.
* **Update anomaly**: Occurs when you have dupe info in several rows. Then, when you need to update that info, you must do so for all rows or inconsistencies will show up
* **Deletion anomaly**: Occurs when deletion of a row causes removal of more than one set of related data, so trying to delete data related to A will cause issues when retrieving data related to B, since A and B are on the same row because you didn't normalize your data!
* **Search and sort issues**: Occurs when you have related data organized poorly, making it more difficult to search for or sort to specific data points.

## Definition of database normalization

There are 3 common forms of db normalization: 1st, 2nd, and 3rd normal form. Abbreviated as 1NF, 2NF, and 3NF. Forms are progressive in the sense that they build upon one another.

* **[First Normal Form](https://www.essentialsql.com/get-ready-to-learn-sql-8-database-first-normal-form-explained-in-simple-english/)**: Info is stored in a relational table with each column containing atomic values. There are no repeating groups of columns. 
* **[Second Normal Form](https://www.essentialsql.com/get-ready-to-learn-sql-10-database-second-normal-form-explained-in-simple-english/)**: The table is in 1NF and all columns depend on the table's primary key.
* **[Third Normal Form](https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/)**: The table is in 2NF and all columns are not transitively dependent on the primary key.






