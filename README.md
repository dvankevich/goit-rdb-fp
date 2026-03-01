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

### 1.5. Очистка і розмітка даних.

[Очистка і розмітка даних](./dataCleaning.md)

## 2. Нормалізація таблиці infectious_cases

```sql
-- Створюємо таблицю-довідник
CREATE TABLE entities (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    code VARCHAR(10),
    entity_type VARCHAR(50)
);

-- Заповнюємо довідник готовими даними зї старої таблиці
INSERT INTO entities (name, code, entity_type)
SELECT DISTINCT Entity, Code, entity_type
FROM infectious_cases;

-- Створюємо нормалізовану таблицю для статистики
CREATE TABLE infectious_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity_id INT NOT NULL,
    year INT NOT NULL,
    number_yaws DOUBLE,
    polio_cases INT,
    cases_guinea_worm INT,
    number_rabies DOUBLE,
    number_malaria DOUBLE,
    number_hiv DOUBLE,
    number_tuberculosis DOUBLE,
    number_smallpox INT,
    number_cholera_cases INT,
    FOREIGN KEY (entity_id) REFERENCES entities(id)
);

-- Переносимо статистику, зв'язуючи її через ID
INSERT INTO infectious_data (
    entity_id, year, number_yaws, polio_cases, cases_guinea_worm,
    number_rabies, number_malaria, number_hiv, number_tuberculosis,
    number_smallpox, number_cholera_cases
)
SELECT
    e.id, ic.Year, ic.Number_yaws, ic.polio_cases, ic.cases_guinea_worm,
    ic.Number_rabies, ic.Number_malaria, ic.Number_hiv, ic.Number_tuberculosis,
    ic.Number_smallpox, ic.Number_cholera_cases
FROM infectious_cases ic
JOIN entities e ON ic.Entity = e.name;
```

```
Query OK, 10521 rows affected (0,49 sec)
Records: 10521  Duplicates: 0  Warnings: 0
```

```sql
SELECT COUNT(*) FROM infectious_cases;
```

```
+----------+
| COUNT(*) |
+----------+
|    10521 |
+----------+
1 row in set (0,03 sec)
```

```
DESCRIBE entities;
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| name        | varchar(255) | NO   | UNI | NULL    |                |
| code        | varchar(10)  | YES  |     | NULL    |                |
| entity_type | varchar(50)  | YES  |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+

DESCRIBE infectious_data;
+----------------------+---------+------+-----+---------+----------------+
| Field                | Type    | Null | Key | Default | Extra          |
+----------------------+---------+------+-----+---------+----------------+
| id                   | int(11) | NO   | PRI | NULL    | auto_increment |
| entity_id            | int(11) | NO   | MUL | NULL    |                |
| year                 | int(11) | NO   |     | NULL    |                |
| number_yaws          | double  | YES  |     | NULL    |                |
| polio_cases          | int(11) | YES  |     | NULL    |                |
| cases_guinea_worm    | int(11) | YES  |     | NULL    |                |
| number_rabies        | double  | YES  |     | NULL    |                |
| number_malaria       | double  | YES  |     | NULL    |                |
| number_hiv           | double  | YES  |     | NULL    |                |
| number_tuberculosis  | double  | YES  |     | NULL    |                |
| number_smallpox      | int(11) | YES  |     | NULL    |                |
| number_cholera_cases | int(11) | YES  |     | NULL    |                |
+----------------------+---------+------+-----+---------+----------------+

```

## 3. Аналіз даних

- Для кожної унікальної комбінації Entity та Code або їх id порахуйте середнє, мінімальне, максимальне значення та суму для атрибута Number_rabies.
- 💡 Врахуйте, що атрибут Number_rabies може містити порожні значення ‘’ — вам попередньо необхідно їх відфільтрувати.
- Результат відсортуйте за порахованим середнім значенням у порядку спадання.
- Оберіть тільки 10 рядків для виведення на екран.

```sql
SELECT
    e.name AS Entity,
    e.code AS Code,
    AVG(id.number_rabies) AS avg_rabies,
    MIN(id.number_rabies) AS min_rabies,
    MAX(id.number_rabies) AS max_rabies,
    SUM(id.number_rabies) AS sum_rabies
FROM infectious_data id
JOIN entities e ON id.entity_id = e.id
WHERE id.number_rabies IS NOT NULL AND id.number_rabies != ''
GROUP BY e.id, e.name, e.code
ORDER BY avg_rabies DESC
LIMIT 10;
```

```
+------------------------------+----------+--------------------+------------+------------+--------------------+
| Entity                       | Code     | avg_rabies         | min_rabies | max_rabies | sum_rabies         |
+------------------------------+----------+--------------------+------------+------------+--------------------+
| World                        | OWID_WRL | 20192.370366666666 |  14075.508 |  24744.658 |         605771.111 |
| Lower Middle Income (WB)     |          | 15193.959383333333 |  10202.528 |  19182.795 |        455818.7815 |
| South Asia (WB)              |          | 11729.888753333335 |  7271.2754 |  15361.878 | 351896.66260000004 |
| South-East Asia Region (WHO) |          | 11424.326893333337 |  6806.0127 |  15641.958 |  342729.8068000001 |
| G20                          |          | 10189.046003333331 |  6339.0796 |  13164.881 | 305671.38009999995 |
| India                        | IND      |  8599.173279999999 |  5425.8726 |  11121.142 | 257975.19839999996 |
| Sub-Saharan Africa (WB)      |          | 4748.2680900000005 |  4356.8184 |   5017.977 | 142448.04270000002 |
| African Region (WHO)         |          |  4649.702376666666 |   4283.073 |   4917.784 | 139491.07129999998 |
| Low Income (WB)              |          | 3568.1054499999996 |   3014.617 |   3873.533 | 107043.16349999998 |
| East Asia & Pacific (WB)     |          | 3427.4611333333323 |  2009.9395 |  4591.0107 | 102823.83399999997 |
+------------------------------+----------+--------------------+------------+------------+--------------------+
10 rows in set, 1 warning (0,14 sec)

```

## 4. Побудуйте колонку різниці в роках.

Для оригінальної або нормованої таблиці для колонки Year побудуйте з використанням вбудованих SQL-функцій:

- атрибут, що створює дату першого січня відповідного року,
  💡 Наприклад, якщо атрибут містить значення ’1996’, то значення нового атрибута має бути ‘1996-01-01’.
- атрибут, що дорівнює поточній даті,
- атрибут, що дорівнює різниці в роках двох вищезгаданих колонок.
  💡 Перераховувати всі інші атрибути, такі як Number_malaria, не потрібно.

```sql
SELECT
    year,
    -- Створюємо дату першого січня
    STR_TO_DATE(CONCAT(year, '-01-01'), '%Y-%m-%d') AS first_jan_date,

    -- Отримуємо поточну дату
    CURDATE() AS current_date_val,

    -- Рахуємо різницю в роках
    TIMESTAMPDIFF(YEAR, STR_TO_DATE(CONCAT(year, '-01-01'), '%Y-%m-%d'), CURDATE()) AS year_difference
FROM
    infectious_data
GROUP BY
    year
ORDER BY
    year DESC;
```

```
+------+----------------+------------------+-----------------+
| year | first_jan_date | current_date_val | year_difference |
+------+----------------+------------------+-----------------+
| 2023 | 2023-01-01     | 2026-03-01       |               3 |
| 2022 | 2022-01-01     | 2026-03-01       |               4 |
| 2021 | 2021-01-01     | 2026-03-01       |               5 |
| 2020 | 2020-01-01     | 2026-03-01       |               6 |
| 2019 | 2019-01-01     | 2026-03-01       |               7 |
| 2018 | 2018-01-01     | 2026-03-01       |               8 |
| 2017 | 2017-01-01     | 2026-03-01       |               9 |
| 2016 | 2016-01-01     | 2026-03-01       |              10 |
| 2015 | 2015-01-01     | 2026-03-01       |              11 |
| 2014 | 2014-01-01     | 2026-03-01       |              12 |
| 2013 | 2013-01-01     | 2026-03-01       |              13 |
| 2012 | 2012-01-01     | 2026-03-01       |              14 |
| 2011 | 2011-01-01     | 2026-03-01       |              15 |
| 2010 | 2010-01-01     | 2026-03-01       |              16 |
| 2009 | 2009-01-01     | 2026-03-01       |              17 |
| 2008 | 2008-01-01     | 2026-03-01       |              18 |
| 2007 | 2007-01-01     | 2026-03-01       |              19 |
| 2006 | 2006-01-01     | 2026-03-01       |              20 |
| 2005 | 2005-01-01     | 2026-03-01       |              21 |
| 2004 | 2004-01-01     | 2026-03-01       |              22 |
| 2003 | 2003-01-01     | 2026-03-01       |              23 |
| 2002 | 2002-01-01     | 2026-03-01       |              24 |
| 2001 | 2001-01-01     | 2026-03-01       |              25 |
| 2000 | 2000-01-01     | 2026-03-01       |              26 |
| 1999 | 1999-01-01     | 2026-03-01       |              27 |
| 1998 | 1998-01-01     | 2026-03-01       |              28 |
| 1997 | 1997-01-01     | 2026-03-01       |              29 |
| 1996 | 1996-01-01     | 2026-03-01       |              30 |
| 1995 | 1995-01-01     | 2026-03-01       |              31 |
| 1994 | 1994-01-01     | 2026-03-01       |              32 |
| 1993 | 1993-01-01     | 2026-03-01       |              33 |
| 1992 | 1992-01-01     | 2026-03-01       |              34 |
| 1991 | 1991-01-01     | 2026-03-01       |              35 |
| 1990 | 1990-01-01     | 2026-03-01       |              36 |
| 1989 | 1989-01-01     | 2026-03-01       |              37 |
| 1988 | 1988-01-01     | 2026-03-01       |              38 |
| 1987 | 1987-01-01     | 2026-03-01       |              39 |
| 1986 | 1986-01-01     | 2026-03-01       |              40 |
| 1985 | 1985-01-01     | 2026-03-01       |              41 |
| 1984 | 1984-01-01     | 2026-03-01       |              42 |
| 1983 | 1983-01-01     | 2026-03-01       |              43 |
| 1982 | 1982-01-01     | 2026-03-01       |              44 |
| 1981 | 1981-01-01     | 2026-03-01       |              45 |
| 1980 | 1980-01-01     | 2026-03-01       |              46 |
| 1979 | 1979-01-01     | 2026-03-01       |              47 |
| 1978 | 1978-01-01     | 2026-03-01       |              48 |
| 1977 | 1977-01-01     | 2026-03-01       |              49 |
| 1976 | 1976-01-01     | 2026-03-01       |              50 |
| 1975 | 1975-01-01     | 2026-03-01       |              51 |
| 1974 | 1974-01-01     | 2026-03-01       |              52 |
| 1973 | 1973-01-01     | 2026-03-01       |              53 |
| 1972 | 1972-01-01     | 2026-03-01       |              54 |
| 1971 | 1971-01-01     | 2026-03-01       |              55 |
| 1970 | 1970-01-01     | 2026-03-01       |              56 |
| 1969 | 1969-01-01     | 2026-03-01       |              57 |
| 1968 | 1968-01-01     | 2026-03-01       |              58 |
| 1967 | 1967-01-01     | 2026-03-01       |              59 |
| 1966 | 1966-01-01     | 2026-03-01       |              60 |
| 1965 | 1965-01-01     | 2026-03-01       |              61 |
| 1964 | 1964-01-01     | 2026-03-01       |              62 |
| 1963 | 1963-01-01     | 2026-03-01       |              63 |
| 1962 | 1962-01-01     | 2026-03-01       |              64 |
| 1961 | 1961-01-01     | 2026-03-01       |              65 |
| 1960 | 1960-01-01     | 2026-03-01       |              66 |
| 1959 | 1959-01-01     | 2026-03-01       |              67 |
| 1958 | 1958-01-01     | 2026-03-01       |              68 |
| 1957 | 1957-01-01     | 2026-03-01       |              69 |
| 1956 | 1956-01-01     | 2026-03-01       |              70 |
| 1955 | 1955-01-01     | 2026-03-01       |              71 |
| 1954 | 1954-01-01     | 2026-03-01       |              72 |
| 1953 | 1953-01-01     | 2026-03-01       |              73 |
| 1952 | 1952-01-01     | 2026-03-01       |              74 |
| 1951 | 1951-01-01     | 2026-03-01       |              75 |
| 1950 | 1950-01-01     | 2026-03-01       |              76 |
| 1949 | 1949-01-01     | 2026-03-01       |              77 |
| 1948 | 1948-01-01     | 2026-03-01       |              78 |
| 1947 | 1947-01-01     | 2026-03-01       |              79 |
| 1946 | 1946-01-01     | 2026-03-01       |              80 |
| 1945 | 1945-01-01     | 2026-03-01       |              81 |
| 1944 | 1944-01-01     | 2026-03-01       |              82 |
| 1943 | 1943-01-01     | 2026-03-01       |              83 |
| 1942 | 1942-01-01     | 2026-03-01       |              84 |
| 1941 | 1941-01-01     | 2026-03-01       |              85 |
| 1940 | 1940-01-01     | 2026-03-01       |              86 |
| 1939 | 1939-01-01     | 2026-03-01       |              87 |
| 1938 | 1938-01-01     | 2026-03-01       |              88 |
| 1937 | 1937-01-01     | 2026-03-01       |              89 |
| 1936 | 1936-01-01     | 2026-03-01       |              90 |
| 1935 | 1935-01-01     | 2026-03-01       |              91 |
| 1934 | 1934-01-01     | 2026-03-01       |              92 |
| 1933 | 1933-01-01     | 2026-03-01       |              93 |
| 1932 | 1932-01-01     | 2026-03-01       |              94 |
| 1931 | 1931-01-01     | 2026-03-01       |              95 |
| 1930 | 1930-01-01     | 2026-03-01       |              96 |
| 1929 | 1929-01-01     | 2026-03-01       |              97 |
| 1928 | 1928-01-01     | 2026-03-01       |              98 |
| 1927 | 1927-01-01     | 2026-03-01       |              99 |
| 1926 | 1926-01-01     | 2026-03-01       |             100 |
| 1925 | 1925-01-01     | 2026-03-01       |             101 |
| 1924 | 1924-01-01     | 2026-03-01       |             102 |
| 1923 | 1923-01-01     | 2026-03-01       |             103 |
| 1922 | 1922-01-01     | 2026-03-01       |             104 |
| 1921 | 1921-01-01     | 2026-03-01       |             105 |
| 1920 | 1920-01-01     | 2026-03-01       |             106 |
+------+----------------+------------------+-----------------+
104 rows in set (0,05 sec)

```
