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
5. DDL is used to removed or empty all data from table
6. DDL is used to add | removed | modify | change any column name in table 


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
or

create table products(
pid int AUTO_INCREMENT PRIMARY key,
pname varchar(255), 
pimage blob, 
qty int,
oldprice float,
newprice float, 
description text,
addeddate date
)

or

create table tbl_reviews (
rid int AUTO_INCREMENT primary key,
name varchar(255),
email varchar(255),
mobile bigint,
subject varchar(255),
rating enum("*","**","***","****","*****"),
comment text
)

```

# table data type and size list

# data types and size and descriptions
1. int :   take integer values and default size is (10)
2. float : take a decimal values and its size is default 
3. money : take int values like money 
4. enum :  enumerated values accept just like multiple choice 
5. bigInt : accept big integer values default size is (20)
6. char : accept character only size is (0-255)
7. varchar : accept character and numeric value  size is (0-255)
8. date : accept date formate 
9. datetime: accept date & time 
10. blob : accept a photo or file 
11. text : accept long text size 
 
# alter :

1. alter is used to change | update | add | remove any columns from tables 
2. alter is used to modify column name 
3. alter is also used to add new columns in table 
4. alter is also used to removed any column from table 


**query of Ater**

```
alter table users add lastname varchar(200) after uname;
or
alter table users add country varchar(200);
or
alter table users change uname  firstname varchar(255);
or 
alter table users drop hobby;

```
# rename : 

**change your table name**

1. rename is used to rename any table or change any table name 

```
rename table country to tbl_country
or
rename table users to tbl_users
or
rename table products to tbl_producs

```

# truncate :

1. truncate is used to removed all data from tables 
2. truncate is empty data from tables 
3. truncate can not removed one data its removed all data from table 
4. after truncate we never rollback our data 

**examples**

```
truncate table tbl_country
or
truncate table tbl_users
or
truncate table tbl_products

```

# drop : 

1. drop is used to delete database 
2. drop is also used to delete table
3. after drop we never rollback
4. drop is delete data and structured both 


# change : 

1. change is a keyword
2. change is used to change a column name using alter 

```
alter table tbl_producs CHANGE addeddate addeddate_time datetime;

```

**examples of drop**

```
drop database meesho;
or
drop table tbl_country
or 
drop table tbl_products

```

# DML (data manipulation  language)

1. DML used to stored data 
2. DML is used to add or insert single of Multiple data 
3. DML is used to delete a data 
4. DML is used to Update Data 


## DML query are ...

1. insert 
2. delete 
3. update 

## insert data i tables 

1. insert single data 

```
insert into tbl_country(countryname,added_date) values('India','2026-12-30')
```

2. insert multiple data 

```
insert into tbl_country(countryname,added_date) values('USA','2026-12-30'),('UK','2026-12-30'),('china','2026-12-30'),('srilanka','2026-12-30')

or

insert into tbl_country values(null,'Australia','2026-12-30'),(null,'Zimbambwe','2026-12-30'),(null,'Japan','2026-12-30'),(null,'Austria','2026-12-30')

or

insert into tbl_users values(null,'swara','patel','swara007@gmail.com','swara001','female','150 feet ring road rajkot','india')

or

insert into tbl_users values(null,'gopal','patel','gopal007@gmail.com','gopal001','male','150 feet ring road rajkot','india'),(null,'jayesh','patel','jayesh007@gmail.com','jayesh001','male','150 feet ring road rajkot','india')

```


# delete data 

1. delete a all data from tables
2. delete particular one data from table
3. delete a range of alternate  data from table 
4. delete are delete limit of data 
5. delete are used to delete data using between
6. after delete we rollback data 


## query are **

**delete all data from table**
```
delete from tbl_reviews
```
**delete particular one  data from table**
```
delete from tbl_country where cid in(2,4,5)
or
delete from tbl_country where countryname in('india','Austria')

```

**delete are delete limit of data**

```
delete from tbl_country order by cid ASC limit 3;
or
delete from tbl_country order by cid DESC limit 2;
```
**delete range of alternate data from table**

```
delete from tbl_country where cid=7;
or
delete from tbl_country where countryname='japan';
```
**delete between range of  data from table**
```
delete from tbl_country where cid between 2 and 50;

```

# update data from tables 

1. update data from tables 

```
update tbl_users set firstname='sweta',email='sweta007@gmail.com',password='sweta008',gender='female',address='near pepsi showroom california',country='india' where uid=1;
```

# DQL (data query language)

**DQL query are**

```
select
```

1. DQL stands for data query language
2. DQL is used to select all data 
3. DQL is used to select particular one data 
4. DQL is used to select particular alternate of data 
5. DQL is used to select limit of data 
6. DQL select ascending and descending order of data
7. DQL is used to select range of data using between


**examples of DQL**

**select all data of tables**
```
select * from tbl_users;
```
**select particular one  data of tables**
```
select * from tbl_users where uid=1;
```
**select alternate data**
```
select * from tbl_users where uid in(1,3);
```

**select limit of data**

**note**
1. limit 0,2 return total 2 data but start from id 1
2. limit 0,2 here last 2 is total number of rows selected 


```
select * from tbl_users where uid limit 0,2;
or
select * from tbl_country where cid limit 2,3;
or
select * from tbl_country where cid limit 1,3;
```

**select data from columns Name**

```
select uid,firstname,lastname,email from tbl_users;
or
select uid,firstname,lastname,email from tbl_users where uid=1;
or
select uid,firstname,lastname,email from tbl_users where uid in(1,3,4);
or
select uid,firstname,lastname,email from tbl_users where uid between 1 and 2;
or
select uid,firstname,lastname,email from tbl_users where uid limit 0,2;

```
**select data in order by ascending and descending order**

1. order by is used to filter data in ascending and descending order
2. order by is used to filter data in ascending and descending order using column name
3. order by is used to filter data in ascending and descending order using column name and limit of data
4. order by is used to filter data in ascending and descending order using column name and limit of data and where clause

```
select * from tbl_country ORDER by countryname asc;
or
select * from tbl_country ORDER by countryname;
or
select * from tbl_country ORDER by countryname desc;
or
select * from tbl_country ORDER by cid desc;
or
select * from tbl_country ORDER by cid asc;

```

**search data using where clause**

1. where clause is used to filter data using column name and value
2. where clause is used to filter data using column name and value and limit of data
3. where clause is used to filter data using column name and value and limit of data and order by ascending and descending order

```
select * from tbl_country where countryname='india';
or
select * from tbl_country where countryname='india' limit 0,2;
or
select * from tbl_country where countryname='india' order by cid desc;
or
select * from tbl_country where countryname='india' order by cid asc limit 0,2;
or
select * from tbl_users where country='india' order by uid asc limit 0,2;
```

**search data using like clause**

1. like clause is used to filter data using column name and value
2. like clause is used to filter data using column name and value and limit of data
3. like clause is used to filter data using column name and value and limit of data and order by ascending and descending order
4. like clause is used to filter data using column name and value and limit of data and order by ascending and descending order and where clause
5. like clause is used to filter data using wildcard characters % and _

**wild card characters**

1. % : percent sign is used to filter data using column name and value and limit of data and order by ascending and descending order and where clause and like clause
2. _ : underscore sign is used to filter data using column name and value and limit of data and order by ascending and descending order and where clause and like clause
3. % % : double percent sign is used to filter data using column name and value and limit of data and order by ascending and descending order and where clause and like clause
4. __ : double underscore sign is used to filter data using column name and value and limit of data and order by ascending and descending order and where clause and like clause

```
select * from tbl_users where firstname like 'b%';
or
select * from tbl_users where firstname like 's%';
or
select * from tbl_users where firstname like '%a%';
or
select * from tbl_users where firstname like '__a%';
```

- TCL (transactional control  language)
