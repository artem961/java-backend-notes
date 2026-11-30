# Агрегация и группировка

Агрегация — сведение множества строк к одному значению: сумма, количество,
среднее. `GROUP BY` делает это по группам.

## Агрегатные функции

- `count(*)` — число строк; `count(col)` — число строк, где `col` не `NULL`;
  `count(DISTINCT col)` — число уникальных значений.
- `sum`, `avg` — сумма и среднее чисел; `min`, `max` — минимум/максимум
  сравнимых значений, например чисел и дат. Эти агрегаты пропускают `NULL`.
  На пустом наборе `count` вернёт 0, а `sum` — NULL; при необходимости
  использовать `COALESCE(sum(amount), 0)`.
- `string_agg(col, ', ')` (PostgreSQL) — склеить значения группы в строку;
  `array_agg` — собрать в массив.

## GROUP BY

`GROUP BY` разбивает строки на группы по значениям указанных столбцов и
считает агрегат для каждой:

```sql
SELECT   user_id, count(*) AS cnt, sum(amount) AS total
FROM     orders
GROUP BY user_id;
```

Ключевое правило: **в `SELECT` при `GROUP BY` можно ставить только
сгруппированные столбцы и агрегаты.** Нельзя `SELECT user_id, product_id`,
группируя лишь по `user_id`, — у группы много разных `product_id`, СУБД не
знает, какой показать (PostgreSQL выдаст ошибку; MySQL исторически молча
возвращал случайный — источник багов).

## WHERE vs HAVING

Разница вытекает из порядка обработки:

- `WHERE` — фильтр **до** группировки, по отдельным строкам.
- `HAVING` — фильтр **после** группировки, по значению агрегата.

```sql
SELECT   user_id, count(*) AS cnt
FROM     orders
WHERE    status = 'paid'      -- сначала отбираем оплаченные строки
GROUP BY user_id
HAVING   count(*) > 3;        -- потом группы, где таких больше трёх
```

`WHERE count(*) > 3` — ошибка: на этапе `WHERE` агрегата ещё нет.

## Оконные функции как альтернатива

Когда нужен агрегат **рядом с каждой строкой**, а не вместо неё, — оконные
функции вместо `GROUP BY`:

```sql
SELECT id, user_id, amount,
       sum(amount) OVER (PARTITION BY user_id) AS user_total
FROM   orders;
```

`GROUP BY` схлопнул бы заказы в одну строку на пользователя; окно оставляет
все заказы, добавляя к каждому сумму по его пользователю. Так же считают
running total (`ORDER BY` внутри `OVER`), ранги, «предыдущую строку» (`lag`).

### PARTITION BY и ORDER BY внутри окна

`PARTITION BY user_id` задаёт отдельное окно для каждого пользователя.
`ORDER BY created_at, id` внутри `OVER` — порядок расчёта в окне, а не
порядок итоговой выдачи: для него нужен внешний `ORDER BY`.

```mermaid
flowchart LR
    A["Заказы: A:100, A:300, B:200"] --> G["GROUP BY: A:400, B:200<br/>две строки"]
    A --> W["SUM OVER: A:100:400,<br/>A:300:400, B:200:200<br/>три исходные строки"]
```

### Последний заказ пользователя

```sql
WITH numbered AS (
    SELECT id, user_id, created_at,
           row_number() OVER (
               PARTITION BY user_id ORDER BY created_at DESC, id DESC
           ) AS rn
    FROM orders
)
SELECT id, user_id, created_at
FROM numbered WHERE rn = 1
ORDER BY user_id;
```

`row_number` нумерует строки, начиная с 1. `id` разрешает ничью по дате.
Внешняя выборка нужна, потому что в `WHERE` того же уровня результат окна
ещё недоступен.

### Ранги и топ в группе

| Функция | Суммы 500, 500, 200 внутри одной группы |
|---|---|
| `row_number()` | 1, 2, 3: отдельный номер каждой строке; нужен критерий разрешения ничьей |
| `rank()` | 1, 1, 3: одинаковым значениям один ранг, дальше пропуск |
| `dense_rank()` | 1, 1, 2: без пропуска |

Для двух самых больших **различных сумм** у каждого пользователя вычислить
`dense_rank() OVER (PARTITION BY user_id ORDER BY amount DESC)` и во внешнем
запросе оставить `rnk <= 2`. Может вернуться больше двух заказов из-за ничьей.
Чтобы выбрать ровно до двух заказов, нужен `row_number`.

### Предыдущая строка и накопительный итог

```sql
SELECT id, user_id, amount,
       lag(amount) OVER (
           PARTITION BY user_id ORDER BY created_at, id
       ) AS previous_amount,
       sum(amount) OVER (
           PARTITION BY user_id ORDER BY created_at, id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders
ORDER BY user_id, created_at, id;
```

Для сумм 100, 300, 200 одного пользователя предыдущие значения —
NULL, 100, 300; накопленные суммы — 100, 400, 600. Разность
`amount - previous_amount` посчитать внешним запросом.
`lead` смотрит в следующую строку вместо предыдущей.

Рамка `ROWS ... CURRENT ROW` означает «от первой строки до текущей».
Без явной рамки при `ORDER BY` стандартная рамка включает и строки с
равным значением сортировки: итог может прыгать сразу по группе ничьих.
Для суммы по всей группе достаточно `sum(amount) OVER (PARTITION BY user_id)`.

Попробовать самостоятельно — [практика SQL](practice.md).
Объяснение окон — [документация PostgreSQL](https://www.postgresql.org/docs/current/tutorial-window.html).

## Как ответить на интервью

Коротко: агрегатные функции сводят строки к одному значению, `GROUP BY`
делает это по группам. Главное правило — в `SELECT` только столбцы из
`GROUP BY` и агрегаты. `WHERE` фильтрует строки до группировки, `HAVING` —
группы после, по агрегату. Если агрегат нужен рядом с каждой строкой, а не
вместо неё — оконная функция с `OVER (PARTITION BY ...)`, она не схлопывает
строки.
