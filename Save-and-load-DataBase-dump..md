**Save dump:**

pg_dump -h localhost -U ma_admin -F c -f ma_damp.tar.gz ma_shop

**Load dump:**

pg_restore -h localhost -U ma_admin -F c -d ma_shop ma_damp.tar.gz

> To download db, you must first create db.

**Where:**

* "localhost" - database adress
* "ma_admin" - admin login
* "c" - dump format
* "ma_damp.tar.gz" - dump file name
* "ma_shop" - database name




