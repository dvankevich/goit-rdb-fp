# Очистка даних

## Список сутностей (Entity) та кодів (Code)

```sql
SELECT DISTINCT Entity, Code
FROM infectious_cases
ORDER BY Code ASC, Entity ASC;
```

## список сутностей без коду

```sql
SELECT DISTINCT Entity
FROM infectious_cases
WHERE Code IS NULL OR Code = '';
```

```
+------------------------------------+
| Entity                             |
+------------------------------------+
| Africa                             |
| African Region (WHO)               |
| Americas                           |
| Asia                               |
| East Asia & Pacific (WB)           |
| Eastern Mediterranean              |
| Eastern Mediterranean Region (WHO) |
| England                            |
| Europe                             |
| Europe & Central Asia (WB)         |
| European Region (WHO)              |
| G20                                |
| High Income (WB)                   |
| Latin America & Caribbean (WB)     |
| Low Income (WB)                    |
| Lower Middle Income (WB)           |
| Middle East & North Africa (WB)    |
| Middle Income (WB)                 |
| North America                      |
| North America (WB)                 |
| Northern Ireland                   |
| OECD Countries                     |
| Oceania                            |
| Region of the Americas (WHO)       |
| Scotland                           |
| Serbia and Montenegro (former)     |
| South America                      |
| South Asia (WB)                    |
| South-East Asia                    |
| South-East Asia Region (WHO)       |
| Sub-Saharan Africa (WB)            |
| Wales                              |
| Western Pacific                    |
| Western Pacific Region (WHO)       |
+------------------------------------+

```

## пошук порожніх рядків

```sql
SELECT * FROM infectious_cases
WHERE Number_yaws IS NULL
  AND polio_cases IS NULL
  AND cases_guinea_worm IS NULL
  AND Number_rabies IS NULL
  AND Number_malaria IS NULL
  AND Number_hiv IS NULL
  AND Number_tuberculosis IS NULL
  AND Number_smallpox IS NULL
  AND Number_cholera_cases IS NULL;
```

Результат:

```
Empty set (0,06 sec)
```

порожніх рядків немає

### записи з нулями або NULL

```sql
SELECT * FROM infectious_cases
WHERE COALESCE(Number_yaws, 0) = 0
  AND COALESCE(polio_cases, 0) = 0
  AND COALESCE(cases_guinea_worm, 0) = 0
  AND COALESCE(Number_rabies, 0) = 0
  AND COALESCE(Number_malaria, 0) = 0
  AND COALESCE(Number_hiv, 0) = 0
  AND COALESCE(Number_tuberculosis, 0) = 0
  AND COALESCE(Number_smallpox, 0) = 0
  AND COALESCE(Number_cholera_cases, 0) = 0;
```

Результат:

```
1574 rows in set (0,18 sec)
```

досить багато. NULL - може означати відсутність даних. 0 - зафіксовану відсутність захворюваннь. Залишаємо як є.

### список унікальних Entity де Code або NULL або довше 3-х символів

```sql
SELECT DISTINCT Entity, Code
FROM infectious_cases
WHERE LENGTH(Code) > 3
   OR Code IS NULL
   OR Code = '';
```

```
+------------------------------------+----------+
| Entity                             | Code     |
+------------------------------------+----------+
| Africa                             |          |
| African Region (WHO)               |          |
| Americas                           |          |
| Asia                               |          |
| East Asia & Pacific (WB)           |          |
| Eastern Mediterranean              |          |
| Eastern Mediterranean Region (WHO) |          |
| England                            |          |
| Europe                             |          |
| Europe & Central Asia (WB)         |          |
| European Region (WHO)              |          |
| G20                                |          |
| High Income (WB)                   |          |
| Latin America & Caribbean (WB)     |          |
| Low Income (WB)                    |          |
| Lower Middle Income (WB)           |          |
| Middle East & North Africa (WB)    |          |
| Middle Income (WB)                 |          |
| North America                      |          |
| North America (WB)                 |          |
| Northern Ireland                   |          |
| OECD Countries                     |          |
| Oceania                            |          |
| Region of the Americas (WHO)       |          |
| Scotland                           |          |
| Serbia and Montenegro              | OWID_SRM |
| Serbia and Montenegro (former)     |          |
| South America                      |          |
| South Asia (WB)                    |          |
| South-East Asia                    |          |
| South-East Asia Region (WHO)       |          |
| Sub-Saharan Africa (WB)            |          |
| Wales                              |          |
| Western Pacific                    |          |
| Western Pacific Region (WHO)       |          |
| World                              | OWID_WRL |
| Yugoslavia                         | OWID_YGS |
+------------------------------------+----------+
37 rows in set (0,11 sec)

```

Цей датасет це суміш індивідуальних даних країн та макро-регіональної статистики.

- WB - Світовий банк. Low Income (WB), Middle Income (WB), High Income (WB) - групування країн за економічними показниками.
- WHO - дані ВООЗ. групування країн за регіонами. https://ourworldindata.org/grapher/who-regions
- Africa, Asia, Europe, Oceania, North America, South America - географічні континенти
- G20 - країни "великої двадцятки"
- OECD Countries - Організація економічного співробітництва та розвитку (найбагатші країни світу)
- OWID - набір даних від проекту Our World in Data
- England, Scotland, Wales, Northern Ireland - Суб-національні дані (Велика Британія)

Це потрібно буде врахувати при нормалізації.

Типи сутностей:

- 'country', -- Реальні країни (Україна, Польща...)
- 'who_region', -- Регіони ВООЗ (European Region (WHO)...)
- 'wb_income_group', -- Групи доходів Світового Банку (Low Income (WB)...)
- 'continent', -- Географічні континенти (Africa, Asia...)
- 'historical', -- Країни, що вже не існують (Yugoslavia, ...)
- 'subnational', -- Частини країн (England, Scotland...)
- 'world' -- Глобальні дані (World)

## додавання міток entity_type

### створення поля entity_type в таблиці

```sql
ALTER TABLE infectious_cases
ADD COLUMN entity_type VARCHAR(50) DEFAULT 'country';
```

### заповнення полів

```sql
-- 1. Світові дані
UPDATE infectious_cases
SET entity_type = 'world'
WHERE Code = 'OWID_WRL' OR Entity = 'World';

-- 2. Регіони Світового Банку (економічні групи)
UPDATE infectious_cases
SET entity_type = 'wb_income_group'
WHERE Entity LIKE '%(WB)%';

-- 3. Регіони ВООЗ (медичні зони)
UPDATE infectious_cases
SET entity_type = 'who_region'
WHERE Entity LIKE '%(WHO)%';

-- 4. Континенти та великі географічні зони
UPDATE infectious_cases
SET entity_type = 'continent'
WHERE Entity IN ('Africa', 'Asia', 'Europe', 'North America', 'South America', 'Oceania', 'Americas', 'Eastern Mediterranean', 'South-East Asia', 'Western Pacific');

-- 5. Історичні сутності та ті, що розпалися
UPDATE infectious_cases
SET entity_type = 'historical'
WHERE Entity LIKE '%(former)%'
   OR Entity = 'Yugoslavia'
   OR Code IN ('OWID_SRM', 'OWID_YGS');

-- 6. Частини країн (субнаціональні дані)
UPDATE infectious_cases
SET entity_type = 'subnational'
WHERE Entity IN ('England', 'Scotland', 'Wales', 'Northern Ireland');
```

## Перевірка

### Повний список країн

```sql
SELECT DISTINCT Entity, Code
FROM infectious_cases
WHERE entity_type = 'country'
ORDER BY Entity ASC;
```

### записи без коду або з нестандартним кодом

```sql
SELECT DISTINCT Entity, Code
FROM infectious_cases
WHERE entity_type = 'country'
  AND (Code IS NULL OR Code = '' OR LENGTH(Code) > 3);
```

```
+----------------+------+
| Entity         | Code |
+----------------+------+
| G20            |      |
| OECD Countries |      |
+----------------+------+
```

для цих записів потрібно створити окрему категорію.

```sql
UPDATE infectious_cases
SET entity_type = 'organization'
WHERE Entity IN ('G20', 'OECD Countries');
```

Тепер маємо чіткий поділ даних на категорії:

- country (країни)
- world (весь світ)
- who_region (регіони ВООЗ)
- wb_income_group (групи доходів)
- continent (континенти)
- historical (колишні країни)
- subnational (частини країн)
- organization (G20, OECD)

Таблиця infectious_cases готова до нормалізації
