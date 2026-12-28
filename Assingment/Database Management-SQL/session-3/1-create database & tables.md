# question 

```
create database school_db

```

# Answer 

```
create database school_db

```
# create a tables 

```
create table school_data(

    id int AUTO_INCREMENT primary key,
    rollnumber int,
    class varchar(255),
    email varchar(255),
    cities varchar(255),
    subject enum('Math','science','english','Hindi','social science'),
    marks varchar(255)

)

```

# insert single row

```
insert into school_data values(null,1003,'10A','mj@gmail.com','junagad','Hindi',69)

```
## insert multiple row 

```
insert into school_data values(null,1004,'9A','mjb@gmail.com','rajkot','Science',89),
(null,1005,'9B','gopal@gmail.com','rajkot','Math',79)

```

# update data 

```
update school_data set marks='88' where id=1;

```


# removed data or deleted data 

## single data removed
```
delete from school_data where id=4;

```

## multiple data removed via limit 

```
delete from school_data order by id limit 3;
or

delete from school_data order by id desc limit 3; 

```

