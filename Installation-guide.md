## Installation guide, run application locally.

* Clone or fork the project.

* Download and setup XAMPP [XAMPP Download link](https://sourceforge.net/projects/xampp/)

* Place the project folder in folder xampp/htdocs

* In XAMPP Control Panel start Apache and MYSQL.

### DB MYSQL
In XAMPP Control Panel click on MYSQL Admin, phpMyAdmin should open.
Create a new database. In the new database add a table "users". It should conatin:
 ``` 
`id` int(11) NOT NULL, AUTO_INCREMENT,
 `username` varchar(255) NOT NULL,
 `password` longtext NOT NULL,
 `created_at` timestamp NOT NULL DEFAULT current_timestamp() 
```
Add table "auth_users" in the same database.  It should contain:
```
  `id` int(11) NOT NULL, AUTO_INCREMENT,
  `authUsername` varchar(255) NOT NULL,
  `passwordHash` longtext NOT NULL,
  `expireDate` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp()
```

In project folder `1DV610_L3/mode/DAL` in an IDE and create a file named `dbsettings.php` see the file `dbsettings.php.template` in the same folder to know what `dbsettings.php` should contain. In `1DV610_L3/mode/DAL/DBHandler.php´ replace `require_once("dbproduction.php");` with `require_once("dbsettings.php");` 

## Start
For the project to work in localhost go to index.php in the project folder and remove or comment out `ini_set('session.cookie_secure', 'On');`.

Open browser and navigate to "http://localhost/1dv610_L3/". 
