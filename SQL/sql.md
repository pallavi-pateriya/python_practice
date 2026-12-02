A database is a structured collection of data stored on a computer. It is a powerful tool for storing and organizing data efficiently.

There are common two type of database:
1. RDBMS- This is the most common database type, organizing data into table with rows and columns. The popular RDBMS are Postgrsql, MySql, Oracle database.
2. Documnet Databse (NoSql database)- These types of databse stores data as documents. The popular document databases are mongodb, databricks.

TO interact with data in rdbms, you need to use sql.

Overview of SQL
SQL Stand for structured query language. It is an standard language for interacting with RDBMS. It allows you to:
* Create and maintain database structure such as tables.
* Insert update and delete data.
* Retrieve data from tables.

SQL consists of three main parts:
1. *** Data definition language(DDL) *** deals with database structure creation and modification. For example CREATE TABLE, ALTER TABLE, DROP TABLE.
Behaviour: DDL commands are auto committed. Once executed the changes are permanent and can not be undone using standard ROLLBACK.
Core Commands: 
* Create builds a new database object such as a table or database.
* Alter modifies an existing object's structure, such as adding column or changing datatype
* Drop permanently deletes an entire object along with all its data and structure.
* TRUNCATE removes all rows from a table instantly while preserving the table's column structure for future use.
* RENAME changes the name of an existing database object.

2. *** Data manipulation language(DML) *** DML commands manage and modify the actual records (rows) stored inside database tables. Once DDL builds the container, DML fills and updates it. it provides statements to query data, such as the SELECT statement and modify data like INSERT, UPDATE, and DELETE statements.
Behavior: DML operations are not auto-committed by default inside explicit transactions. You can undo changes with ROLLBACK or save them permanently with COMMIT
Core Commands.
INSERT adds new rows of data into a table.
UPDATE modifies existing values in one or more rows, usually filtered by a WHERE clause.
DELETE removes specific rows from a table based on a condition (or all rows if no condition is specified, though slower than TRUNCATE because it logs each row deletion).
SELECT retrieves data from one or more tables.

3. *** Data control language(DCL) *** includes statements, working with user authorization and security, such as GRANT and REVOKE statements. DCL commands manage security, privileges, and access control across the database. Database administrators (DBAs) use DCL to decide which users or roles can read, modify, or administer specific objects.
Behavior: Like DDL, DCL statements generally take effect immediately and are auto-committed in most database engines.
Core Commands.
GRANT gives specific privileges (e.g., SELECT, INSERT, ALL) on a database object to a user or role.
REVOKE withdraws previously granted privileges from a user or role
The core of an RDBMS is tables. Tables allow you to organize data in rows and columns:
Columns: represent specific fields
Rows: stores individual records.
SQL is a declarative language. It means you tell the database what you want, not how to get it. This feature makes SQL very easy to learn compared to other programming languages.
Most SQL statements follow a pattern:

* Verb (Action): is the action you want the database to do, such as SELECT, INSERT, UPDATE, and DELETE.
* Subject (Target): is the database object you work with, such as a table.
* Condition (Filter): choose which data you’re interested in.

-- Comments 
Comments are notes you add to your SQL code to explain why it does a specific task.
The database ignores comments, but they’re helpful for you and others to understand and troubleshoot later.
SQL supports two types of comments:
Single-line comments start with two hyphens (--) and is followed by a comment.
Multi-line comments start with /* and end with */. The text between these is a comment.

*** SELECT Statement ***
The SELECT statement allows you to retrieve data from one or more tables.
Here’s the basic syntax of the SELECT statement that retrieves data from a single table:
SELECT
  select_list
FROM
  table_name;

In this syntax:

First, specify a comma-separated list of columns from the table you want to retrieve data in the SELECT clause.
Then, provide the table name in the FROM clause.
When evaluating the SELECT statement, the database system evaluates the FROM clause first and then the SELECT clause.
The semicolon (;) is not part of a query. The database server uses the semicolon to separate two SQL statements.
For example, if you execute two SELECT statements, you need to separate them using a semicolon (;). 
A column alias is a temporary name you assign to a column during the execution of a query. 
Here’s the syntax for using a column alias:
|expression AS column_alias|
In this syntax, the AS keyword is optional. Therefore, you can omit it to make the query more concise:
___expression column_alias___

Summary 
Use the SELECT statement to retrieve data from a table.
Use the SELECT star to retrieve data from all columns of a table.
A column alias is a temporary name of a column in a query.
1. Always put text values in 'single quotes'.
2. Combine WHERE conditions with AND / OR (never commas).
3. Use ORDER BY ColumnName DESC to sort.
4. Use LIKE '%pattern' for wildcard text searches.
5. Pair COUNT() with GROUP BY when selecting another column.

*** ORDER BY ***
The ORDER BY is an optional clause of the SELECT statement. The ORDER BY clause allows you to sort the result set by one or more sort expressions in ascending and/or descending order.
The ORDER BY clause uses the ASC option by default. It means that the ORDER BY clause sorts the rows in the result set by the sort_expression in ascending order if you don’t specify either ASC or DESC.
Note that if you don’t specify the ORDER BY clause, the SELECT statement will not sort the result set. It means the rows in the result set don’t have a specific order.
The database system evaluates the SELECT statement with the ORDER BY clause in the following order:
FROM
SELECT
ORDER BY

Summary 
Use the ORDER BY clause to sort rows in a result set.
Use the ASC option to sort rows in ascending order and DESC option to sort rows in descending order.
Use NULLS FIRST to place NULLs before and NULLS LAST to place NULLs after other non-NULL values.

*** DISTINCT Operator ***
To select the distinct values from a column of a table, you use the DISTINCT operator in the SELECT clause as follows:
SELECT DISTINCT
  column1
FROM
  table_name;
In this syntax, the SELECT statement returns a result set that contains unique values from the column1 of the table.
Use DISTINCT operator in the SELECT clause to select unique values from one or more columns of a table.
Always place DISTINCT immediately after SELECT (never SELECT Department, DISTINCT City—that throws a syntax error because DISTINCT deduplicates the entire row, not a single column in the middle).

*** LIMIT ***
To limit the number of rows returned by a SELECT statement, you use the LIMIT and OFFSET clauses.

Here’s the syntax of LIMIT & OFFSET clauses:

SELECT
  column_list
FROM
  table1
ORDER BY
  column_list
LIMIT
  row_count
OFFSET
  row_to_skip;
In this syntax:

The LIMIT row_count determines the number of rows (row_count) returned by the query.
The OFFSET row_to_skip clause skips the row_to_skip rows before beginning to return the rows.
The OFFSET clause is optional. If you omit it, the query will return the row_count rows from the first row returned by the SELECT clause.
When you use the LIMIT clause, it is important to use an ORDER BY clause to ensure the order of rows in the result set.
Suppose you have to get employees who have the 2nd highest salary in the company. To do so, you use the LIMIT OFFSET clauses as follows.

SELECT
  employee_id,
  first_name,
  last_name,
  salary
FROM
  employees
ORDER BY
  salary DESC
LIMIT
  1
OFFSET
  1;
Summary 
Use the LIMIT clause to limit the number of rows returned by a query.
Use the OFFSET clause to skip some rows before returning the number of rows specified by the LIMIT clause.

*** FETCH ***
The OFFSET FETCH clause allows you to skip the first N rows in a result set before starting to return rows.
Here’s the syntax of the FETCH clause:
OFFSET rows_to_skip { ROW | ROWS }
FETCH { FIRST | NEXT } [ row_count ] { ROW | ROWS } ONLY
How the query works:
First, the ORDER BY clause sorts the employees by first and last names in alphabetical order.
Second, the OFFSET clause skips the first five rows.
Third, the FETCH clause returns the next five rows.
Summary 
Use the FETCH clause to limit the number of rows returned by a query.
Use the OFFSET clause to skip N rows before starting to return the number of rows specified in the FETCH clause.

*** WHERE CLAUSE ***
To select specific rows from a table based on one or more conditions, you use the WHERE clause in the SELECT statement.
Here’s the syntax of the WHERE clause:
SELECT 
    column1, column2, ...
FROM
    table_name
WHERE
    condition;
Use the WHERE clause to filter rows based on one or more conditions.

*** AND Operator ***
The AND operator is a logical operator that combines two Boolean expressions in the WHERE clause of the SELECT, UPDATE, or DELETE statement.
expression1 AND expression2;
• SQL evaluates AND before OR (just like multiplication before addition). Parentheses are required to group OR conditions properly.

*** OR Operator ***
The OR is a logical operator that combines two Boolean expressions. The OR operator returns false if and only if both expressions are false.
The OR operator is typically used in the WHERE clause of the SELECT, UPDATE, or DELETE statement to form a flexible condition.
Use the OR operator to combine two Boolean expressions.
The OR operator returns true if one of the expressions is true.

*** BETWEEN And NOT BETWEEN ***
The BETWEEN operator is one of the logical operators in SQL. The BETWEEN operator checks if a value is within a range of values.
Here’s the syntax of the BETWEEN operator:

expression BETWEEN low AND high; 

To negate the result of the BETWEEN operator, you use the NOT operator:
expression NOT BETWEEN low AND high

Summary 
Use the BETWEEN operator to check if a value is within a specific range.
Use the NOT operator to negate the BETWEEN operator.

*** IN And NOT IN ***
The IN is one of the logical operators in SQL. The IN operator returns true if a value is in a set of values or false otherwise.Here’s the syntax of the IN operator:
expression IN (value1, value2,...)

The NOT IN operator negates the result of the IN operator. Here’s the syntax of the NOT IN operator:
expression NOT IN (value1, value2,...)

Summary 
Use the IN operator to check if a value is in a set of values.
Use the NOT operator to negate the IN operator.

*** LIKE And NOT LIKE ***
The LIKE operator is one of the SQL logical operators. The LIKE operator returns true if a value matches a pattern or false otherwise. Here’s the syntax of the LIKE operator:
expression LIKE pattern
In this syntax, the LIKE operator tests whether the expression matches the pattern.
SQL provides you with two wildcard characters to construct a pattern:

 % percent wildcard matches zero, one, or more characters
 _ underscore wildcard matches a single character.

To negate the result of a LIKE operator, you use the NOT operator:
expression NOT LIKE pattern
The NOT LIKE operator returns true if the expression doesn’t match the pattern or false otherwise.

*** NULL And NOT NULL ***
In the database world, NULL is a marker that indicates unknown or missing data in the database.
For example, if you don’t know the phone numbers of employees when you save the employee’s records, you can use NULL to represent unknown phone numbers.
The NULL is special because you cannot compare it with any value even with the NULL itself.
The IS NULL operator returns true if the result of the expression is NULL. Otherwise, it returns false.
The IS NOT NULL negates the result of the IS NULL operator:
expression IS NOT NULL
The IS NOT NULL returns false if the expression is NULL or true otherwise.

Summary 
NULL represents unknown or missing data in the database.
Use the IS NULL to check if a value is NULL or not.
Use the IS NOT NULL operator to negate the IS NULL operator.

*** NOT Operator ***
The NOT operator allows you to negate a condition. It returns the opposite of the condition’s result:
NOT condition
If the condition is true, the NOT operator makes it false and vice versa. However, if the condition is NULL, the NOT operator returns NULL

______________JOIN IN SQL______________
*** INNER JOIN ***
The INNER JOIN is an optional clause of the SELECT statement. The INNER JOIN clause allows you to merge rows from two related tables. Here’s the syntax of the INNER JOIN clause:
SELECT
  column1,
  column2
FROM
  table1
  INNER JOIN table2 ON condition;
In this syntax:

First, specify the first table in the FROM clause (table1). Second, provide the second table you want to merge rows with the first table in the INNER JOIN clause (table2). Third, define a condition for matching rows between two tables after the ON keyword. This condition is known as a join condition.
For each row in the table1, the INNER JOIN clause examines each row in the table2 and checks the condition.
If the condition is true, the INNER JOIN merges the rows from both tables to form a single row and includes it in the final result set.
Summary 
Use SQL INNER JOIN clause to merge rows from two tables based on a condition.

1. *** LEFT JOIN (or LEFT OUTER JOIN) ***
* **Definition:** Returns all records from the **left table** (table1), and the matching records from the **right table** (table2).
* **Unmatched Rows:** If there is no match in the right table, the result will contain `NULL` values for the right table's columns.

2. *** RIGHT JOIN (or RIGHT OUTER JOIN) ***
* **Definition:** Returns all records from the **right table** (table2), and the matching records from the **left table** (table1).
* **Unmatched Rows:** If there is no match in the left table, the result will contain `NULL` values for the left table's columns.

3. *** FULL JOIN (or FULL OUTER JOIN) ***
* **Definition:** Returns all records when there is a match in either the **left** (table1) or **right** (table2) table.
* **Unmatched Rows:** Combines the results of both `LEFT` and `RIGHT` joins. Any unmatched rows from either side will display `NULL` values for the missing table's columns.
4. *** CROSS JOIN *** The CROSS JOIN clause is an optional clause of the SELECT statement. The CROSS JOIN clause allows you to create combinations of all rows from two tables.
Here’s the syntax of the CROSS JOIN clause:
SELECT
  select_list
FROM
  table1
  CROSS JOIN table2;
In this syntax:
First, provide the first table in the FROM clause.
Second, specify the second table you want to merge the rows of the first table in the CROSS JOIN clause.
Unlike a left join, right join, inner join, and full join, the cross join does not have a condition.
The CROSS JOIN clause merges every row from the first table (table1) with every row in the second table (table2). It returns a result set that includes all possible combinations of the rows in both tables.

*** HAVING CLAUSE ***
The GROUP BY clause groups rows of a result set into groups. To specify a condition for filtering groups, you use a HAVING clause.
# HAVING vs. WHERE 
The WHERE clause applies a condition to rows before the rows are summarized into groups by the GROUP BY clause. However, the HAVING clause applies a condition to the groups after the rows are grouped into groups.

Therefore, it is important to note that the HAVING clause is applied after whereas the WHERE clause is applied before the GROUP BY clause.



*** ACID PROPERTY ***
Transactions are fundamental operations that allow us to modify and retrieve data. However, to ensure the integrity of a database, it is important that these transactions are executed in a way that maintains consistency, correctness, and reliability even in the case of failures/errors. This is where the ACID properties come into play.
ilures/errors. This is where the ACID properties come into play.
1. # Atomicity
Atomicity means a transaction is all-or-nothing either all its operations succeed, or none are applied. If any part fails, the entire transaction is rolled back to keep the database consistent.

Commit: If the transaction is successful, the changes are permanently applied.
Abort/Rollback: If the transaction fails, any changes made during the transaction are discarded.
*** With Atomicity, if any part of the transaction fails, the entire process is rolled back to its original state, and no partial changes are made. ***

2. # Consistency 
Consistency in transactions means that the database must remain in a valid state before and after a transaction.
A valid state follows all defined rules, constraints, and relationships (like primary keys, foreign keys, etc.).
If a transaction violates any of these rules, it is rolled back to prevent corrupt or invalid data.
If a transaction deducts money from one account but doesn't add it to another (in a transfer), it violates consistency.
Example: Suppose the sum of all balances in a bank system should always be constant. Before a transfer, the total balance is $700. After the transaction, the total balance should remain $700. If the transaction fails in the middle (like updating one account but not the other), the system should maintain its consistency by rolling back the transaction.
Total before T occurs = 500 + 200 = 700 .
Total after T occurs = 400 + 300 = 700 .

3. # Isolation 
Isolation ensures that transactions run independently without affecting each other. Changes made by one transaction are not visible to others until they are committed.
It ensures that the result of concurrent transactions is the same as if they were run one after another, preventing issues like:
Dirty reads: reading uncommitted data
Non-repeatable reads: data changes between two reads
Phantom reads: new rows appear during a transaction
Example: Consider two transactions T and T''.
X = 500, Y = 500
Explanation:
1. Transaction T:
T wants to transfer $50 from X to Y.
T reads Y (value: 500), deducts $50 from X (new X = 450), and adds $50 to Y (new Y = 550).
2. Transaction T'':
T'' starts and reads X (500) and Y (500).
It calculates the sum: 500 + 500 = 1000.
Meanwhile, values of X and Y change to 450 and 550 respectively.
So, the correct sum should be 450 + 550 = 1000.
Isolation ensures that T'' does not read outdated values while another transaction (T) is still in progress.
Transactions should be independent, and T'' should access the final values only after T commits.
This avoids inconsistent results, like the incorrect sum calculated by T''.

4. # Durability
Durability ensures that once a transaction is committed, its changes are permanently saved, even if the system fails. The data is stored in non-volatile memory, so the database can recover to its last committed state without losing data.
Example: After successfully transferring money from Account A to Account B, the changes are stored on disk. Even if there is a crash immediately after the commit, the transfer details will still be intact when the system recovers, ensuring durability.


*** NOT OPERATOR ***
The NOT operator allows you to negate a condition. It returns the opposite of the condition’s result:
NOT condition
If the condition is true, the NOT operator makes it false and vice versa. However, if the condition is NULL, the NOT operator returns NULL

*** GROUP BY ***
The GROUP BY is an optional clause of the SELECT statement. The GROUP BY clause allows you to group rows based on values of one or more columns. It returns one row for each group.
The following shows the basic syntax of the GROUP BY clause:
In practice, you often use the GROUP BY clause with an aggregate function such as MIN, MAX, AVG, SUM, or COUNT to calculate a measure that provides the information for each group.
If a grouping column contains NULL values, all NULL values are summarized into a single group because the GROUP BY clause considers all NULL values equal.

## SQL CASE Statement
The CASE statement goes through conditions and returns a value when the first condition is met (like an if-then-else statement). So, once a condition is true, it will stop reading and return the result. If no conditions are true, it returns the value in the ELSE clause.

If there is no ELSE part and no conditions are true, it returns NULL.

CASE Syntax

CASE
      WHEN condition1 THEN result1
      WHEN condition2 THEN result2
      WHEN conditionN THEN resultN
      ELSE result
  END;

 ## Normal Forms in DBMS
Normal forms are a set of progressive rules (or design checkpoints) for relational schemas that reduce redundancy and prevent data anomalies. Each normal form ( 1NF, 2NF, 3NF, BCNF, 4NF, 5NF ) is stricter than the previous one: meeting a higher normal form implies the lower ones are satisfied. Think of them as layers of cleanliness for your tables: the deeper you go, the fewer redundancy and integrity problems you’ll have.

Benefits of using Normal Forms

Reduce duplicate data and wasted storage.
Prevent insert, update, and delete anomalies.
Improve data consistency and integrity.
Make the schema easier to maintain and evolve.
1. # First Normal Form (1NF): Eliminating Duplicate Records
A table is in 1NF if it satisfies the following conditions:
All columns contain atomic values (i.e., indivisible values).
Each row is unique (i.e., no duplicate rows).
Each column has a unique name.
The order in which data is stored does not matter.

2. # Second Normal Form (2NF): Eliminating Partial Dependency
A relation is in 2NF if it satisfies the conditions of 1NF and additionally, contains no partial dependency exists, meaning every non-prime attribute (non-key attribute) must depend on the entire primary key, not just a part of it.
Example: For a composite key (StudentID, CourseID), if the "StudentName" depends only on "StudentID" and not on the entire key, it violates 2NF. To normalize, move StudentName into a separate table where it depends only on "StudentID".

3. # Third Normal Form (3NF): Eliminating Transitive Dependency
A relation is in 3NF if it satisfies 2NF and additionally, there are no transitive dependencies. In simpler terms, non-prime attributes should not depend on other non-prime attributes.
Example: Consider a table with (StudentID, CourseID, Instructor). If Instructor depends on "CourseID", and "CourseID" depends on "StudentID", then Instructor indirectly depends on "StudentID", which violates 3NF. To resolve this, place Instructor in a separate table linked by "CourseID".
 * Transitive Dependency
If the value of a non-primary attribute can be defined using another non-primary attribute then it is called a transitive dependency.
When any attribute does not require primary key and can easily get value using another non-primary attribute then it is called as Transitive Dependency.
Example
Let's take an example, we have a table where we have columns of student roll number, name, city where student live, and zip-code of city .

4. # Boyce-Codd Normal Form (BCNF): The Strongest Form of 3NF
BCNF is a stricter version of 3NF where for every non-trivial functional dependency (X → Y), X must be a superkey (a unique identifier for a record in the table).
Example: If a table has a dependency (StudentID, CourseID) → Instructor, but neither "StudentID" nor "CourseID" is a superkey, then it violates BCNF. To bring it into BCNF, decompose the table so that each determinant is a candidate key.

The Fourth Normal Form (4NF) is a level of database normalization where there are no non-trivial multivalued dependencies other than a candidate key. It builds on the first three normal forms (1NF, 2NF and 3NF) and the Boyce-Codd Normal Form (BCNF). It states that, in addition to a database meeting the requirements of BCNF, it must not contain more than one multivalued dependency. It is an extension of Boyce-Codd Normal Form (BCNF) and ensures that a relation does not contain multiple independent one-to-many relationships within a single table.
A relation R is in 4NF if and only if the following conditions are satisfied: 

It should be in the Boyce-Codd Normal Form (BCNF).
The table should not have any Multi-valued Dependency.

5. # Fourth Normal Form (4NF): Removing Multi-Valued Dependencies
A table is in 4NF if it is in BCNF and has no multi-valued dependencies. A multi-valued dependency occurs when one attribute determines another, and both attributes are independent of all other attributes in the table.

Example: Consider a table where (StudentID, Language, Hobby) are attributes. If a student can have multiple hobbies and languages, a multi-valued dependency exists. To resolve this, split the table into separate tables for Languages and Hobbies.







