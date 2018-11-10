## Install Database

`$ apt-get install mariadb`

`$ mysql_secure_installation`

`CREATE DATABASE anna;`

## Create a user 

`CREATE USER 'anna'@'localhost' IDENTIFIED BY 'myPassword';`

`GRANT ALL PRIVILEGES ON * . * TO 'anna'@'localhost';`

## Create tables
`npm run db:migrate`

