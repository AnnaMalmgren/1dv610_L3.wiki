## Installation guide

* Clone or fork the project.

* Download and setup XAMPP [XAMPP Download link](https://sourceforge.net/projects/xampp/)

* Place the project folder in folder xampp/htdocs

* In XAMPP Control Panel start Apache and MYSQL.

### DB MYSQL
In XAMPP Control Panel click on MYSQL Admin, phpMyAdmin should open.
Create a new database. In the new database create a table "users". It should conatin:
 ``` 
`id` int(11) NOT NULL, AUTO_INCREMENT,
 `username` varchar(255) NOT NULL,
 `password` longtext NOT NULL,
 `created_at` timestamp NOT NULL DEFAULT current_timestamp() 
```
Create table "auth_users" in the same database.  It should contain:
```
  `id` int(11) NOT NULL, AUTO_INCREMENT
  `authUsername` varchar(255) NOT NULL,
  `passwordHash` longtext NOT NULL,
  `expireDate` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp()
```
