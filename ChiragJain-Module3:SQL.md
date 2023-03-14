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

1. Binary Datatypes : There are four subtypes of this datatype which are given below : 
![image](https://user-images.githubusercontent.com/103531814/224924319-7c7f5f58-b135-45df-b713-ccf708e04b92.png)
   

2. Exact Numeric Datatype : There are nine subtypes which are given below in the table. The table contains the range of data in a particular type.  
![image](https://user-images.githubusercontent.com/103531814/224924353-9787f6c0-d25b-4539-8ad7-d088dd7a5b41.png)

3. Approximate Numeric Datatype : The subtypes of this datatype are given in the table with the range.  
![image](https://user-images.githubusercontent.com/103531814/224924411-b1ab2a61-4847-4211-8722-1b33fdd867b1.png)

4. Character String Datatype : The subtypes are given in below table – 
![image](https://user-images.githubusercontent.com/103531814/224924469-9b885ba8-1173-46f9-90e0-2f3b95042f4b.png)

5. Date and Time Datatype : The details are given in below table. 
![image](https://user-images.githubusercontent.com/103531814/224924544-6fea2931-a2a2-46f7-9b77-c6d33fcc09c8.png)

## SQL DATABASE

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
DROP DATABASE Student
```

**Rename Database in MySQL**

Rename Database in SQL is used to change the name of the existing database
```
RENAME DATABASE old_database_name TO new_database_name;
```

