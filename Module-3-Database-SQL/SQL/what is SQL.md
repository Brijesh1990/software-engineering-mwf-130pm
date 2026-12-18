# what is SQL ? 
1. SQL stands for structured query language
2. SQL is an language that can be used to create database and table structured 
3. SQL is case-insenstive language

**examples** 
- INSERT | insert | Insert
4. SQL provides some query or SQL commands to create database and table structures 

5. SQL query are some types that are ....

- DDL (data definition language)
- DML (data manipulation  language)
- DQL (data query language)
- TCL (transactional control  language)

6. SQL is a language its not a database
7. MySQL is an database 

# difference b/w MySQL and SQL

|     MYSQL             |         SQL        |
|-----------------------|--------------------|
|This is database       | This is a language |
|This is case-senstive  | This is a case-insenstive |
|This stored information| This is create structures|

# types of SQL query 

- DDL (data definition language)
1. DDL stands for data definitions language
2. DDL is used to create database and tables structures 
3. DDL create a database and tables structures with  column and rows 
4. DDL create and update and rename the structures of database and tables 

**examples of DDL query**
- create 
- alter
- rename 
- truncate 
- drop 
- change

# How to create a database ? 
1. database stored an information 
2. database is not any language 
3. here we used mySQL database 

**syntax**

```  
create database databasename;

```  
**examples**

```
create database flipkdbapp;
or 
create database meesho;

```

# how to create a table in database 

1. table provides column and rows 
2. table also provides field and data
3. table contain and stored data in form of column and rows


**syntax**

```
create table tablename(

id datatype(size) primary key auto_increment,
columname datatype(size),
.
.
.
.
.
columnname datatype(size)

);

```

**examples**

```
create table users(
uid int primary key AUTO_INCREMENT,
uname varchar(200),
email varchar(200),
password varchar(200),
gender varchar(255),
hobby varchar(255),
address varchar(200)

)

or 

create table country
(
cid int auto_increment primary key,
countryname varchar(255),
added_date  date  
)
```

# table data type and size list



- DML (data manipulation  language)
- DQL (data query language)
- TCL (transactional control  language)
