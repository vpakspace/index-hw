# Домашнее задание к занятию «Индексы» — Пак Владислав

---

## Задание 1

Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.

### Решение

```sql
SELECT ROUND(SUM(index_length) / SUM(data_length) * 100, 2) AS 'index_to_data_ratio_pct'
FROM information_schema.TABLES
WHERE table_schema = 'sakila';
```

### Результат

Процентное отношение размера индексов к размеру таблиц: **56.94%**

![Задание 1](img/task1_index_ratio.png)

---

## Задание 2

Выполните `EXPLAIN ANALYZE` следующего запроса:

```sql
SELECT DISTINCT concat(c.last_name, ' ', c.first_name), sum(p.amount) OVER (PARTITION BY c.customer_id, f.title)
FROM payment p, rental r, customer c, inventory i, film f
WHERE date(p.payment_date) = '2005-07-30' AND p.payment_date = r.rental_date AND r.customer_id = c.customer_id AND i.inventory_id = r.inventory_id
```

### EXPLAIN ANALYZE оригинального запроса

![EXPLAIN оригинальный](img/task2_explain_original.png)

Время выполнения: **~1977 ms**

### Узкие места

1. **`date(p.payment_date) = '2005-07-30'`** — применение функции `date()` к столбцу делает невозможным использование индекса (full table scan на 16049 строк).

2. **Неявные JOIN через WHERE (декартово произведение)** — таблица `film` соединяется с остальными без явного условия связи (`INNER HASH JOIN (no condition)`), что порождает декартово произведение: 642 строки × 1000 фильмов = **642 000 строк**.

3. **Оконная функция `SUM() OVER()` + `DISTINCT`** — сначала вычисляется оконная функция для всех 642 000 строк, затем `DISTINCT` удаляет дубликаты. Гораздо эффективнее использовать `GROUP BY` + агрегатную `SUM()`.

4. **Связь `p.payment_date = r.rental_date`** — соединение по дате вместо внешнего ключа `rental_id` менее эффективно и семантически некорректно.

### Оптимизация

**Добавлен индекс:**

```sql
CREATE INDEX idx_payment_date ON payment(payment_date);
```

**Оптимизированный запрос:**

```sql
SELECT concat(c.last_name, ' ', c.first_name) AS customer_name,
       SUM(p.amount) AS total_amount
FROM payment p
JOIN rental r ON p.rental_id = r.rental_id
JOIN customer c ON r.customer_id = c.customer_id
JOIN inventory i ON r.inventory_id = i.inventory_id
JOIN film f ON i.film_id = f.film_id
WHERE p.payment_date >= '2005-07-30' AND p.payment_date < '2005-07-31'
GROUP BY c.customer_id, f.title;
```

**Что изменено:**

| # | Проблема | Решение |
|---|----------|---------|
| 1 | `date(p.payment_date)` убивает индекс | Заменено на **range-условие** `>= ... AND < ...` (sargable) |
| 2 | Неявные JOIN, декартово произведение с `film` | **Явные JOIN** через внешние ключи (`rental_id`, `film_id`) |
| 3 | `SUM() OVER() + DISTINCT` (642K строк) | **GROUP BY + SUM()** — агрегация вместо оконной функции |
| 4 | Связь по `payment_date = rental_date` | Связь через **`p.rental_id = r.rental_id`** (PK/FK) |

### EXPLAIN ANALYZE оптимизированного запроса

![EXPLAIN оптимизированный](img/task2_explain_optimized.png)

Время выполнения: **~5 ms** (ускорение **~400x**)

---

## Задание 3*

### Типы индексов в PostgreSQL, которых нет в MySQL

PostgreSQL поддерживает несколько типов индексов, недоступных в MySQL:

| Тип индекса | Описание | Применение |
|-------------|----------|------------|
| **GiST** (Generalized Search Tree) | Обобщённое дерево поиска, поддерживает произвольные стратегии индексирования | Геоданные (PostGIS), полнотекстовый поиск, диапазоны, геометрические типы |
| **SP-GiST** (Space-Partitioned GiST) | Пространственное разбиение для неравномерно распределённых данных | Телефонные номера, IP-адреса, точки, деревья квадрантов |
| **GIN** (Generalized Inverted Index) | Обратный индекс для составных значений | Массивы, JSONB, полнотекстовый поиск (`tsvector`), `hstore` |
| **BRIN** (Block Range Index) | Хранит min/max для блоков страниц, очень компактный | Большие таблицы с естественной сортировкой (временные ряды, логи) |
| **Bloom** | Вероятностный индекс на основе фильтра Блума (расширение `bloom`) | Запросы с множеством условий `=` по разным столбцам |

**Примечание:** MySQL поддерживает B-Tree, Hash, R-Tree (для пространственных данных) и Full-Text индексы. PostgreSQL также поддерживает B-Tree и Hash, но дополнительно предоставляет перечисленные выше типы, что делает его более гибким для специализированных задач (геоданные, полнотекстовый поиск, JSONB, временные ряды).
