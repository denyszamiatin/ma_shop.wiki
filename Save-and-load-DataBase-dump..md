**Create database**

create database shop;  
create user u1 with encrypted password '1';  
grant all privileges on database shop to u1;  

**Save dump:**

pg_dump -h localhost -U ma_admin -F c -f ma_dump.tar.gz ma_shop

**Load dump:**

pg_restore -h localhost -U ma_admin -F c -d ma_shop ma_dump.tar.gz

> To download db, you must first create db.

**Where:**

* "localhost" - database adress
* "ma_admin" - admin login
* "c" - dump format
* "ma_dump.tar.gz" - dump file name
* "ma_shop" - database name




