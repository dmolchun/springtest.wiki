Как DB использовано [PostgreSQL 10](https://www.postgresql.org/download/windows/) И [Sakila DB Sample](https://drive.google.com/file/d/0B4WxqbCK54-pOW4tX19VYlhVVzA/view?usp=sharing) которыми набил БД

Для установки нужно распаковать архив и выполнить команду

`pg_restore.exe -U postgres -d dvdrental dvdrental.tar`

где **-u** пользователь, а **-d** имя БД

Структура таблицы описана [здесь](https://dev.mysql.com/doc/sakila/en/sakila-structure.html), но это не точно.
