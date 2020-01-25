# Reading 08 Notes - SQL

## SQL - Structured Query Language
Lessons 1-4, 13-18
http://www.cheat-sheets.org/sites/sql.su/

SQL lets you query, manipulate, and transform data from a relational database.

Learning to use SQL will allow you to answer specific questions about the data set you are workin on.

Tables in SQL can be thought of as an entity (ex dogs) and each row is a specific instance of that type (pug, beagle). Columns represent common properties shared by all instances of that entity (color, fur, height).

Relational databases:
A collection of related (2 dimensional) tables similar to an excel spreadsheet.
A fixed number of named columns and any number of rows of data

### Lesson 1 - Writing SQL Queries

**SELECT statements aka Queries**

A query declares what data we are looking for, where to find it, and how to transform it before it is returned

Basic query selects for a couple columns (properties) of a table with all the rows(instances).

**Select query for a specific column**

`
SELECT column, another_column, ...
FROM mytable;
`

This produces a 2D set of rows/columns, a copy of the table, but only with the requested columns. To select all columns, you can use the asterisk (*) in place of listing all names individually.

**Select query for all columns**

`
SELECT *
FROM mytable;
`

This query is a simple way to inspect a table by dumping all data at once

### Lesson 2 - Queries w constraints Pt.1

When data tables get crazy big, it becomes impractical to read through all the rows. So it can be hard to know which specific columns you need. This is when you would use a WHERE clause in the query. This clause applies to each row of data and checks specific column data to determine if it should be returned in results.

**Select query with constraints**

`
SELECT column, another_column, …
FROM mytable
WHERE *condition*
	AND/OR *another_condition*
	AND/OR …;
`

You can create complex clauses by joining AND or OR logical keywords (ex num_wheels >= AND doors <= 2). There are many operators and keywords.

Writing clauses to constrain the set of rows returned allows the query to run faster as well as making it easier to understand. 

### Lesson 3 - Queries w constraints Pt.2

**Select query with constraints**

`
SELECT column, another_column,…
FROM mytable
	WHERE *condition*
	AND/OR *another_condition*
	AND/OR …;
`

### Lesson 4 - Filtering & sorting query results

Sometimes results of a query may not be unique enough. SQL provides a way to discard rows that have duplicate column value by using the DISTINCT keyword. DISTINCT will blindly remove duplicate rows. 

**Select query with unique results**

`
SELECT DISTINCT column, another_column,
FROM mytable
WHERE *conditions*;
`

**ORDERING RESULTS**

Most data in real databases are added in no particular order. Thus, it can be tough to read and understand results of a query as the size of a table increases to thousands or millions of rows.

To help, we use ORDER BY to sort by ascending or descending order

**Select query with ordered results**

`
SELECT column, another_column,
FROM mytable,
WHERE *conditions*
ORDER BY column ASC/DESC;
`

**LIMITING RESULTS TO A SUBSET**

LIMIT AND OFFSET clauses are often used with ORDER BY. LIMIT will reduce number of rows to return and optional OFFSET will specify where to being counting the rows from.

**Select query with limited rows**

`
SELECT column, another_column,
FROM mytable;
WHERE *conditions
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
`

### Lesson 13 - Inserting rows

In SQL, the database schema is what describes the structure of each table and the datatypes that each column of the table can contain. (Ex: some data columns must be integers or strings). The fixed structure of a schema is what allows a database to be efficient and consistent regardless of size. 

Inserting new data requires an INSERT statement. It declares which table to write to, the columns we are filling, and one ore more rows of data to insert. Each row of data inserted should contain values for every corresponding column in the table. You can insert multiple rows, listed sequentially.

**Insert statement w values for all columns**

`
INSERT INTO mytable
VALUES (value_or_expr, another_value,..),
	(value2, another value2,…);
`

Sometimes, w incomplete data, you can insert rows w only the columns of data you have by specifying them.

**Insert statement w specific columns**

`
INSERT INTO mytable
(Column, another column,…)
VALUES (value, another value,…),
	(value2, anothervalue2,…);
`

**Example insert statement w expressions**

`
INSERT INTO boxoffice
(Movie_id, rating, sales)
VALUES (1, 9.9, 283742034 / 1000000);
`

### Lesson 14 - Updating rows

**Update statement w values**

`
UPDATE mytable
SET column = value,
	otherColumn = otherValue,
WHERE condition;
`

You can update data with the UPDATE statement. Similar to INSERT, you need to specify table, columns, and rows to update. Data you are updating must match table schema.

The statement takes multiple column/value pairs and applies the changes to each row that satisfies the constraint in the WHERE clause.

*Be Careful*. Mistakes will happen. You may update the wrong rows or accidentally leave out the WHERE clause, updating *ALL* your data. Be careful with UPDATE statements. TIP: always write the constraint first and test it in a SELECT query to make sure you don’tbungle things up.

### Lesson 15 - Deleting rows

**Delete statement w condition**

`
DELETE FROM mytable
WHERE condition;
`

DELETE statements describe the table to act on and the rows of the table to delete via the WHERE clause. If you decide to leave out the WHERE constraint, *all* rows will be deleted. This is a good way to clear out tables if you need to. You should also be super careful with this query.

### Lesson 16 - Creating tables

**Create table statement w optional table constraint and default value**

`
CREATE TABLE IF NOT EXISTS mytable (
	column *DataType TableConstraint* DEFAULT *default_value*,
	anotherColumn *DataType TableConstraint* DEFAULT *default_value*
);
`

The structure of the new table is defined by table schema - a series of columns. Each column has a name, type of data allowed, an optional table constraint on values, and an optional default value. There are many different data types to consider.

### Lesson 17 - Altering tables

ALTER TABLE lets you update table schema to add, remove, or modify columns and other table constraints.

**ADDING COLUMNS**
Syntax is similar to the CREATE TABLE statement. You specify data type of column and table constraints plus default values to be applied to both existing and new rows.

**Altering table to add new columns**

`
ALTER TABLE mytable
ADD column *DataType OptionalTableConstraint*
	DEFAULT default_value;
`

**REMOVING COLUMNS**
Not every database supports this feature.

**Altering data to remove columns**

`
ALTER TABLE mytable
DROP column_to_be_deleted;
`

**RENAMING TABLES**

**Altering table name**

`
ALTER TABLE mytable
RENAME TO new_table_name;
`
### Lesson 18 - Dropping tables

**Drop table statement**
This will delete a table entirely. We use IF EXISTS clause because db may throw error if specified table does not exist. You may also get an error if the table to delete has columns that other tables depend on.

`
DROP TABLE IF EXISTS mytable;
`






 