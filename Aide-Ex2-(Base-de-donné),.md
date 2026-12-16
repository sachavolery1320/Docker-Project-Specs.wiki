mettre dans la doc comment rentrer dans la base de donné

pas oublié de choisir la base de donné exemple payroll

pn55vdw@SC-C331-PC09:~/LIN3/Docker-Project-Specs$ docker exec -it ms-payroll-database sh
sh-5.1# mysql -u payroll -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 280
Server version: 8.0.46 MySQL Community Server - GPL

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select * from employees;
ERROR 1046 (3D000): No database selected
mysql> use payroll
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> select * from employees;
+----+---------------+----------+
| id | name          | role     |
+----+---------------+----------+
| 52 | Russel George | gardener |
+----+---------------+----------+
1 row in set (0.00 sec)



les commandes dans mariadb les from les select 
comment se connecter 

pn55vdw@SC-C331-PC09:~/LIN3/Docker-Project-Specs$ docker exec -it ms-payroll-database sh
sh-5.1# use payroll

bien stopper les bon conteneur et services etc avant de faire le systeme prune 

et bien comprendre comment les system prune 

pour bien avoir quelque chose de bien 




