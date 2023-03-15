## SQL 
* SQL stands for Structured Query Language
* SQL lets you access and manipulate databases

**SQL can do**
* SQL can execute queries against a database
* SQL can retrieve data from a database
* SQL can insert records in a database
* SQL can update records in a database
* SQL can delete records from a database
* SQL can create new databases
* SQL can create new tables in a database

## MY SQL

MySQL is a widely used relational database management system (RDBMS).
MySQL is free and open-source.
MySQL is ideal for both small and large applications.

MySQL is a relational database management system based on the Structured Query Language, which is the popular language for accessing and managing the records in the database.  It is supported by Oracle Company.

**MySQL Works**

Here, the clients make requests through a graphical user interface (GUI), and the server will give the desired output as soon as the instructions are matched. The process of MySQL environment is the same as the client-server model.
Here, the clients make requests through a graphical user interface (GUI), and the server will give the desired output as soon as the instructions are matched. The process of MySQL environment is the same as the client-server model.
![image](https://user-images.githubusercontent.com/103531814/224923337-63afdd34-75ed-4d2b-be43-9424016ab7af.png)

## DataTypes in SQL 

1. Numeric Datatype : There are nine subtypes which are given below in the table. The table contains the range of data in a particular type.  
![image](https://user-images.githubusercontent.com/103531814/224924353-9787f6c0-d25b-4539-8ad7-d088dd7a5b41.png)

2. Character String Datatype : The subtypes are given in below table – 
![image](https://user-images.githubusercontent.com/103531814/224924469-9b885ba8-1173-46f9-90e0-2f3b95042f4b.png)

3. Date and Time Datatype : The details are given in below table. 
![image](https://user-images.githubusercontent.com/103531814/224924544-6fea2931-a2a2-46f7-9b77-c6d33fcc09c8.png)

## DATABASE commands

For storing data in tables, first we need to create database

**To create database:**
```
CREATE DATABASE Database_Name;  
```

**List database**
To check names of database in our device:

```
SHOW DATABASE;
```
**Replace database**

If you want to replace the existing oldDB database, then you have to type the following SQL query:

```
CREATE OR REPLACE DATABASE oldDB ;  
```

**Drop Table**
SQL Drop Database statement deletes the existing database permanently from the database system. This statement deletes all the views and tables if stored in the database,
```
DROP DATABASE [IF EXISTS] Student
```
[IF EXISTS] prevents an error if the database doesn't exist.

**Rename Database in MySQL**

Rename Database in SQL is used to change the name of the existing database
```
RENAME DATABASE old_database_name TO new_database_name;
```
## Tables Commands

**Creating tables**
To create a table
```
CREATE TABLE STUDENTS (  
ID INT NOT NULL,  
NAME VARCHAR (20) NOT NULL,  
AGE INT NOT NULL,  
ADDRESS CHAR (25),  
PRIMARY KEY (ID)  
); 
```

**Dropping table**
It will delete entire table
```
DROP TABLE "table_name"; 
``` 

**Delete table**
It is used to delete a particular row from table by given specific condition.

```
DELETE FROM table_name [WHERE condition]; 
```
 
**TRUNCATE table**
It is used to delete all the rows from the table.

```
TRUNCATE TABLE tableName;  
```

**Rename table**

The RENAME and ALTER helps us to rename the table_names
RENAME statement
```
RENAME old_table _name To new_table_name ; 
```
OR
```
ALTER TABLE old_table_name RENAME TO new_table_name; 
```
     
INSERT Command

SQL INSERT statement is a SQL query.
It is used to insert a single or a multiple records in a table.
There are two ways to insert data in a table:

```
INSERT INTO table_name  
VALUES (value1, value2, value3....);
```
OR
```
INSERT INTO table_name (column1, column2, column3....)  
VALUES (value1, value2, value3.....); 
``` 
**UPDATE ROW**
SQL UPDATE statement is used to change the data of the records held by tables.
Which rows is to be update, it is decided by a condition.
To specify condition, we use WHERE clause.

```
UPDATE table_name SET [column_name1= value1,... column_nameN = valueN] [WHERE condition]
```  

**DELETE ROW**
The SQL DELETE statement is used to delete rows from a table.
Generally DELETE statement removes one or more records from a table.

```
DELETE FROM table_name [WHERE condition];  
```

**ALTER Table**
The ALTER TABLE statement in SQL allows you to add, modify, and delete columns of an existing table.
This statement also allows database users to add and remove various SQL constraints on the existing tables.
Any user can also change the name of the table using this statement.

ALTER TABLE ADD Column
```
ALTER TABLE table_name ADD column_name column-definition; 
```
 
ALTER TABLE TO CHANGE DEFINATION OF COLUMN
```
ALTER TABLE table_name MODIFY existing_column_name new_column_definition; 
```
 
ALTER TABLE TO DROP PARTICULAR COLUMN
```
ALTER TABLE table_name DROP Column column_name; 
```

**Copy table**

SELECT INTO statement in Structured Query Language copies the content from one existing table into the new table.
SQL creates the new table by using the structure of the existing table.
```
SELECT * INTO New_table_name FROM old_table_name; 
``` 
OR
```
SELECT * INTO New_table_name FROM old_table_name WHERE [ condition ] ;
```

## Temporary tables
MySQL has a feature to create a special table called a Temporary Table that allows us to keep temporary data. We can reuse this table several times in a particular session. This table is visible and accessible only for the current session. MySQL deletes this table automatically as long as the current session is closed or the user terminates the connection.
* Temporary tables can be created at run-time
* And can do all kinds of operations that a normal table can do.
* These temporary tables are created inside tempdb database.

```
CREATE TEMPORARY TABLE table_name (  
   column_1, column_2, ..., table_constraints  
);  
```
Create Temporary Table From existing table
```
CREATE TEMPORARY TABLE temporary_table_name 
SELECT * FROM original_table_name;
```
Drop temporary Table.
```
DROP TEMPORARY TABLE table_name; 
```
## Views

* A view is a database object that has no values. Its contents are based on the base table.It contains rows and columns similar to the real table. 
* In MySQL, the View is a virtual table created by a query by joining one or more tables. 
* It is operated similarly to the base table but does not contain any data of its own. 
* The View and table have one main difference that the views are definitions built on top of other tables (or views). If any changes occur in the underlying table, the same changes reflected in the View also.
```
  CREATE [OR REPLACE] VIEW view_name AS    
  SELECT columns    
  FROM tables    
  [WHERE conditions];
``` 
**OR REPLACE**: It is optional. It is used when a VIEW already exists. If you do not specify this clause and the VIEW already exists, the CREATE VIEW statement will return an error.

## SQL CLAUSE

**WHERE clauses**

* WHERE used to limit the number of rows affected by a select statement or returned by a query.
* Actually, it filters the records. It returns only those queries which fulfill the specific conditions.
* WHERE clause is used in SELECT, UPDATE, DELETE statement etc.
```
SELECT column1, column 2, ... column n  
FROM    table_name  
WHERE [conditions]  
```
**AND**

* The SQL AND condition is used in SQL query to create two or more conditions to be met.
* It is used in SQL SELECT, INSERT, UPDATE and DELETE
```
SELECT * FROM employee WHERE Department = "IT" AND Location = "Chennai"; 
``` 
**OR**

* The SQL OR condition is used in SQL query to create a SQL statement where records are returned when any one condition met.
* It can be used in a SELECT statement, INSERT statement, UPDATE statement or DELETE statement.
```
SELECT columns FROM tables WHERE condition 1 OR condition 2;  
```
**AS**

The As is used to give alias name to the column or table
```
SELECT Column_Name1 AS New_Column_Name FROM Table_Name; 
```   
**GROUP BY**

* Group By statement is used for organizing similar data into groups.
* The data is further organized with the help of equivalent function.
* It means, if different rows in a precise column have the same values, it will arrange those rows in a group.
* The SELECT statement is used with the GROUP BY clause in the SQL query.
* WHERE clause is placed before the GROUP BY clause in SQL.
* ORDER BY clause is placed after the GROUP BY clause in SQL.
```
SELECT column1, aggregate function(column2)  
FROM table_name  
WHERE condition  
GROUP BY column1, column2  
ORDER BY column1, column2;  
```

**HAVING clause**
The HAVING clause places the condition in the groups defined by the GROUP BY clause in the SELECT statement.
This SQL clause is implemented after the 'GROUP BY' clause in the 'SELECT' statement.
```
SELECT column_Name1, aggregate_function_name(column_Name) 
FROM table_name 
GROUP BY column_Name1 
HAVING condition;  
```
**Order By Clause**
Order by clause is used to order table in an order according to specific column name in ascending or descending order If we are not writing anything with order by then it is considered to be asc.
```
SELECT * FROM table_name ORDER BY column_name; 
OR
SELECT * FROM table_name ORDER BY column_name asc;
```
**Limit Clause**
LIMIT is used to specify the maximum number of records to be returned from a query. The LIMIT clause is used to specify the number of records to return.
```
SELECT first_name, last_name, email
FROM emp
LIMIT 5;
```

**Like Clause**
LIKE is used to search for a specific pattern in a column. The LIKE operator is used in a WHERE clause to search for a specific pattern in a column.
```
SELECT first_name, last_name, email
FROM emp
WHERE first_name LIKE 'J%';
```

## Aggregate Functions
Aggregate functions are used to perform calculations on a set of values. The following table lists the aggregate functions available in MySQL.

Function	Description
AVG()	Returns the average value
COUNT()	Returns the number of rows
MAX()	Returns the largest value
MIN()	Returns the smallest value
SUM()	Returns the sum
SELECT AVG(id) FROM emp;
SELECT COUNT(id) FROM emp;
SELECT MAX(id) FROM emp;
SELECT MIN(id) FROM emp;
SELECT SUM(id) FROM emp;

```
SELECT AVG(id) FROM emp;
SELECT COUNT(id) FROM emp;
SELECT MAX(id) FROM emp;
SELECT MIN(id) FROM emp;
SELECT SUM(id) FROM emp;
```

## JOINS
* The join takes records from two or more tables in a database and combines it together
* If you want to access more than one table through a select statement.
* If you want to combine two or more table then join statement is used .
* It combines rows of that tables in one table and one can retrieve the information by a SELECT statement. 

**Types of joins -**
* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN
![image](https://user-images.githubusercontent.com/103531814/224965380-678e8eca-cb8a-4517-bec7-da3b16758a4f.png)

**INNER JOIN**
The INNER JOIN keyword selects all rows from both the tables as long as the condition is satisfied.
This keyword will create the result-set by combining all rows from both the tables where the condition satisfies
i.e value of the common field will be the same.
```
SELECT table1.column1,table1.column2
FROM table1 
INNER JOIN table2
ON table1.matching_column = table2.matching_column;
```

**LEFT JOIN**
* The left join returns all the values from the left table.
* It also includes matching values from right table.
* If there are no matching join value it returns NULL.

```
SELECT table1.column1, table2.column2....  
FROM table1   
LEFT JOIN table2  
ON table1.column_field = table2.column_field;
```
  
**RIGHT JOIN**
* The right join returns all the values from the rows of right table.
* It also includes the matched values from left table
* But if there is no matching in both tables, it returns NULL.
```
SELECT table1.column1, table2.column2.....  
FROM table1   
RIGHT JOIN table2  
ON table1.column_field = table2.column_field; 
```
 
**FULL JOIN**
* The full join is the result of combination of both left and right outer join
* And the join tables have all the records from both tables.
* It puts NULL on the place of matches not found.
```
SELECT *  
FROM table1  
FULL OUTER JOIN table2  
ON table1.column_name = table2.column_name;  
```

## KEYS
Keys are used to uniquely identify each row in a table. They are used to enforce data integrity, and to improve the performance of queries. Keys are created using the ALTER TABLE statement.

**PRIMARY KEY**
A column or columns is called primary key (PK) that uniquely identifies each row in the table. If you want to create a primary key, you should define a PRIMARY KEY constraint when you create or modify a table. When multiple columns are used as a primary key, it is known as composite primary key.
```
CREATE TABLE students  
(  
S_Id int NOT NULL PRIMARY KEY,  
LastName varchar (255) NOT NULL,  
FirstName varchar (255),  
Address varchar (255),  
City varchar (255),  
)  
```
OR 
```
ALTER TABLE students  
ADD PRIMARY KEY (S_Id) 
```
 
**FOREIGN KEY**
In the relational databases, a foreign key is a field or a column that is used to establish a link between two tables. In simple words you can say that, a foreign key in one table used to point primary key in another table.

```
CREATE TABLE orders  
(  
O_Id int NOT NULL,  
Order_No  int NOT NULL,  
S_Id int,  
PRIMAY KEY (O_Id),  
FOREIGN KEY (S_Id) REFERENCES Persons (S_Id)  
)  
```
OR
```
ALTER TABLE Orders  
ADD CONSTRAINT fk_PerOrders  
FOREIGN KEY(S_Id)  
REFERENCES Students (S_Id) 
```
 
**Composite Key**

* A composite key is a combination of two or more columns in a table
* that can be used to uniquely identify each row in the table
* when the columns are combined uniqueness is guaranteed
* but when it taken individually it does not guarantee uniqueness.
* a primary key that is made by the combination of more than one attribute is known as a composite key.

**Alternate Key**
An alternate key is a column or a combination of columns that can be used to uniquely identify each row in a table. It can contain NULL values, and it can be used to create primary keys and unique keys.

**Candidate Key**
A candidate key is a column or a combination of columns that can be used to uniquely identify each row in a table. It can contain NULL values, and it can be used to create primary keys and unique keys.

**Artificial Key**
An artificial key is a column or a combination of columns that can be used to uniquely identify each row in a table. It can contain NULL values, and it can be used to create primary keys and unique keys.

## **Normalization**

* Normalization is the process of organizing data in a relational database to reduce redundancy and dependency.
* It is a technique used to eliminate data anomalies and improve database efficiency.
* Normalization helps to ensure data consistency and integrity in a database, as well as improving database performance and reducing storage requirements.
* However, excessive normalization can lead to increased complexity and decreased performance, so it is important to
* find the right balance between normalization and denormalization for each specific use case.
* There are several levels of normalization, with each level having a set of rules that define the requirements for a table to be considered normalized.
* The most commonly used levels of normalization are:
![image](https://user-images.githubusercontent.com/103531814/224967266-0bef6cd1-9835-4c69-88b6-607076acf4c9.png)

**First Normal Form (1NF):**
A table is in 1NF if it has a primary key and every column contains atomic (indivisible) values.
This eliminates repeating groups of data in a single row and ensures that every row has a unique identifier.

**Second Normal Form (2NF):**
A table is in 2NF if it is in 1NF and every non-key column is fully dependent on the primary key.
This eliminates partial dependencies in a table, where a non-key column depends on only a part of the primary key.

**Third Normal Form (3NF):**
A table is in 3NF if it is in 2NF and every non-key column is independent of each other.
This eliminates transitive dependencies in a table, where a non-key column depends on another non-key column, rather than on the primary key.

**Boyce-Codd Normal Form (BCNF):**
A table is in BCNF if it is in 3NF and for every functional dependency A -> B, A is a super key.
This eliminates certain types of data anomalies that can occur in 3NF tables where a non-key attribute determines another non-key attribute.

## Important Operator
![image](https://user-images.githubusercontent.com/103531814/224968510-a8f3ff9e-0e5b-43ff-9b49-42ce2833860f.png)

## LOCKS

* A lock is a mechanism associated with a table used to restrict the unauthorized access of the data in a table.
* MySQL allows a client session to acquire a table lock explicitly to cooperate with other sessions to access the table's data.
* MySQL also allows table locking to prevent it from unauthorized modification into the same table during a specific period.
* A session in MySQL can acquire or release locks on the table only for itself.
* Therefore, one session cannot acquire or release table locks for other sessions.
* It is to note that we must have a TABLE LOCK and SELECT privileges for table locking.
* Table Locking in MySQL is mainly used to solve concurrency problems.
* It will be used while running a transaction,
* i.e., first read a value from a table (database) and then write it into the table (database).

### READ LOCK
This lock allows a user to only read the data from a table.

### WRITE LOCK
This lock allows a user to do both reading and writing into a table.

We have specified the table name on which we want to acquire a lock after the LOCK TABLES keywords. We can specify the lock type, either READ or WRITE.
```
LOCK TABLES table_name [READ | WRITE];
```
 
We can also lock more than one table in SQL by using a list of comma-separated table's names with lock types. See the below syntax:

```
LOCK TABLES tab_name1 [READ | WRITE], tab_name2 [READ | WRITE],...... ;
```
 
To perform better concurrency along with isolation we use different modes of locks-

### Shared Locks
Shared mode: Denoted by lock-S(Q) transaction can perform read operation, any other transaction can also obtain same lock on same data item at same time.

### Exclusive Locks
Exclusive mode: Denoted by lock-X(Q) , transaction can perform both read/write operations any other transaction can not obtain either shared/exclusive mode lock

Here we have some set of rules that can help us to use locking system efficiently and help us to work concurrently
