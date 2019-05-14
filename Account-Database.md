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
