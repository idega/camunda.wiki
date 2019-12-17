### SQL
Execute these lines to create database for [ePlatform](http://idega.is/pages/vorur/eplatform/)
```
CREATE DATABASE 'idegaweb';
CREATE USER 'idegaweb'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON idegaweb.* TO 'idegaweb'@'localhost';
```