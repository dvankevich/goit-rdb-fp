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

```
