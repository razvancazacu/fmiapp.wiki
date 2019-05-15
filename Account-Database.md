14.05 
- Started on creating a table using MySQL Workbench using the following query :
> CREATE TABLE `users` (
>   `username` varchar(16) NOT NULL,
>   `email` varchar(255) DEFAULT NULL,
>   `password` varchar(32) NOT NULL,
>   `create_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
>   PRIMARY KEY (`username`),
>   UNIQUE KEY `username_UNIQUE` (`username`)) ;
***
- Realised that portability is an issue so I changed the db from a mysql localhost database to a database hosted on azure mysql server.
***
15.05
- Changed the table so that has the following format: 
> _Table_: **users**

> _Columns_:
> id int(11) AI PK 
> username varchar(16) |
> password varchar(32) |
> acc_type varchar(15) |
> email varchar(255) |
> create_time timestamp |
