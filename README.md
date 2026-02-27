# goit-rdb-fp

## 1. Створення схеми. Завантаження даних.

```sql
CREATE SCHEMA IF NOT EXISTS `pandemic` DEFAULT CHARACTER SET utf8 ;
USE `pandemic` ;
```

### 1.1. Підключення до віддаленого mysql сервера з дозволом на локальні файли.

```
mysql --local-infile=1 -u root -p -h 192.168.191.112 pandemic
```

### 1.2. Перевірка налаштувань сервера.

```sql
SHOW VARIABLES LIKE 'local_infile';
```

```
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| local_infile  | ON    |
+---------------+-------+
```

### 1.3. Аналіз даних. Створення таблиці.

Після аналізу даних створюю таблицю з такими атрибутами:

```sql
CREATE TABLE infectious_cases (
    Entity VARCHAR(255), -- назва країни
    Code VARCHAR(10), -- код країни
    Year INT,
    Number_yaws DOUBLE NULL,
    polio_cases INT NULL,
    cases_guinea_worm INT NULL,
    Number_rabies DOUBLE NULL,
    Number_malaria DOUBLE NULL,
    Number_hiv DOUBLE NULL,
    Number_tuberculosis DOUBLE NULL,
    Number_smallpox INT NULL,
    Number_cholera_cases INT NULL
);
```

### 1.4. Імпорт даних

```sql
LOAD DATA LOCAL INFILE '/home/dima/03Neo/09RDBS/goit-rdb-fp/infectious_cases.csv'
INTO TABLE infectious_cases
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES -- ігноруємо перший рядок
(@v_entity, @v_code, @v_year, @v_yaws, @v_polio, @v_guinea, @v_rabies, @v_malaria, @v_hiv, @v_tbc, @v_smallpox, @v_cholera)
SET
    Entity = @v_entity,
    Code = @v_code,
    Year = @v_year,
    Number_yaws = NULLIF(@v_yaws, ''),
    polio_cases = NULLIF(@v_polio, ''),
    cases_guinea_worm = NULLIF(@v_guinea, ''),
    Number_rabies = NULLIF(@v_rabies, ''),
    Number_malaria = NULLIF(@v_malaria, ''),
    Number_hiv = NULLIF(@v_hiv, ''),
    Number_tuberculosis = NULLIF(@v_tbc, ''),
    Number_smallpox = NULLIF(@v_smallpox, ''),
    Number_cholera_cases = NULLIF(@v_cholera, '');
```

```
Query OK, 10521 rows affected (0,46 sec)
Records: 10521  Deleted: 0  Skipped: 0  Warnings: 0
```

дані імпортовано. кількість імпортованих записів співпадає з кількістю рядків у файлі мінус один. Маємо таблицю з "брудними даними" такої структури:

```mysql
describe infectious_cases;
+----------------------+--------------+------+-----+---------+-------+
| Field                | Type         | Null | Key | Default | Extra |
+----------------------+--------------+------+-----+---------+-------+
| Entity               | varchar(255) | YES  |     | NULL    |       |
| Code                 | varchar(10)  | YES  |     | NULL    |       |
| Year                 | int(11)      | YES  |     | NULL    |       |
| Number_yaws          | double       | YES  |     | NULL    |       |
| polio_cases          | int(11)      | YES  |     | NULL    |       |
| cases_guinea_worm    | int(11)      | YES  |     | NULL    |       |
| Number_rabies        | double       | YES  |     | NULL    |       |
| Number_malaria       | double       | YES  |     | NULL    |       |
| Number_hiv           | double       | YES  |     | NULL    |       |
| Number_tuberculosis  | double       | YES  |     | NULL    |       |
| Number_smallpox      | int(11)      | YES  |     | NULL    |       |
| Number_cholera_cases | int(11)      | YES  |     | NULL    |       |
+----------------------+--------------+------+-----+---------+-------+

```

### 1.5. Очистка даних.

[Очистка даних](./dataCleaning.md)
