# Выборка данных

`SELECT` — основа работы с реляционной БД. Важно не только знать синтаксис,
но и понимать **порядок**, в котором СУБД логически обрабатывает запрос — он
отличается от порядка написания и объясняет большинство ошибок новичка.

## Порядок логической обработки

Пишем мы так:

```sql
SELECT   u.email, count(o.id) AS orders
FROM     users u
JOIN     orders o ON o.user_id = u.id
WHERE    u.created_at > '2025-01-01'
GROUP BY u.email
HAVING   count(o.id) > 5
ORDER BY orders DESC
LIMIT    10;
```

А СУБД логически выполняет в другом порядке:

```mermaid
flowchart LR
    F["FROM / JOIN"] --> W["WHERE"] --> G["GROUP BY"] --> H["HAVING"] --> S["SELECT"] --> O["ORDER BY"] --> L["LIMIT"]
```

Отсюда следуют практические правила:

- **`WHERE` фильтрует до группировки, `HAVING` — после.** Условие на отдельные
  строки — в `WHERE`; условие на агрегат (`count > 5`) — в `HAVING`.
- **Алиас из `SELECT` не виден в `WHERE`** (SELECT выполняется позже), но
  виден в `ORDER BY`.
- `LIMIT` применяется в самом конце — по уже отсортированному результату.

## JOIN

`JOIN` соединяет строки двух таблиц по условию. Виды:

| JOIN | Что возвращает |
|---|---|
| `INNER JOIN` | только совпавшие пары (по умолчанию) |
| `LEFT JOIN` | все строки левой + совпавшие правой (нет пары → `NULL`) |
| `RIGHT JOIN` | зеркально `LEFT` |
| `FULL JOIN` | все строки обеих таблиц |
| `CROSS JOIN` | декартово произведение (все со всеми) |

Типичный смысл: `INNER` — «заказы с их пользователями», `LEFT` — «все
пользователи, у кого-то заказов нет». Частая ошибка — условие на правую
таблицу `LEFT JOIN` в `WHERE`: `WHERE o.status = 'paid'` отбросит строки, где
  `o` весь `NULL`, и результат будет как у `INNER`. Если нужно сохранить всех
  пользователей, а отбирать только подходящие заказы, условию место в `ON`.

```sql
-- Все пользователи, рядом только оплаченные заказы (либо NULL)
SELECT u.id, u.email, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid'
ORDER BY u.id, o.id;

-- Только существующие позиции заказов, с их владельцами и товарами
SELECT u.email, o.id AS order_id, p.name, i.quantity
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN order_items i ON i.order_id = o.id
JOIN products p ON p.id = i.product_id;
```

Один заказ с тремя позициями даст три строки. `JOIN` не означает «одна строка
на левую сущность»: учитывай размножение строк перед `count` и `sum`.

## Повседневный синтаксис

```sql
SELECT id, amount,
       CASE WHEN amount >= 1000 THEN 'large' ELSE 'small' END AS category
FROM orders
WHERE status IN ('paid', 'new')
  AND (amount BETWEEN 100 AND 2000 OR user_id = 1)
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 20;

SELECT DISTINCT COALESCE(city, 'не указан') AS city
FROM users
WHERE email LIKE '%@example.org'
ORDER BY city;
```

- Скобки делают смысл `AND`/`OR` явным: без них `AND` имеет приоритет.
- `BETWEEN` включает обе границы; для временных интервалов часто удобнее
  `created_at >= :start AND created_at < :end`, чтобы периоды не пересекались.
- В `LIKE` `%` — любое число символов, `_` — один символ.
- `DISTINCT` удаляет дубли **всей выбранной комбинации столбцов**.
- `ORDER BY created_at, id` задаёт устойчивый порядок при одинаковом времени.
  Без `ORDER BY` порядок не гарантируется; `LIMIT/OFFSET` выбирает страницу,
  но глубокий OFFSET может быть дорогим.
- `CASE` вычисляет значение по условию; `COALESCE` берёт первое не-NULL.

## NULL

`NULL` — это «неизвестно», а не «пусто» и не ноль. Отсюда:

- Сравнение с `NULL` даёт не `true`/`false`, а «неизвестно»: `x = NULL`
  никогда не истинно. Проверять только через `IS NULL` / `IS NOT NULL`.
- `NULL` в арифметике/конкатенации даёт `NULL`.
- Агрегаты (`count(col)`, `sum`) **пропускают** `NULL`; `count(*)` считает
  строки целиком.
- Убрать `NULL` из результата: `COALESCE(col, 'default')`.

## Подзапросы и CTE

- **Подзапрос** — `SELECT` внутри другого (`WHERE id IN (SELECT ...)`).
- **CTE** (`WITH ... AS`) — именованный подзапрос перед основным: читается
  сверху вниз, удобно для сложной логики и рекурсии (`WITH RECURSIVE` —
  обход деревьев/иерархий).
- **Оконные функции** считают по связанным строкам без их схлопывания.
  Примеры — в [агрегации и группировке](aggregation.md).

```sql
WITH paid AS (
    SELECT user_id, amount FROM orders WHERE status = 'paid'
)
SELECT user_id, sum(amount) AS total
FROM paid
GROUP BY user_id;
```

### EXISTS и коррелированный подзапрос

Нужны пользователи хотя бы с одним оплаченным заказом:

```sql
SELECT u.id, u.email
FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o
    WHERE o.user_id = u.id AND o.status = 'paid'
);
```

Подзапрос **коррелированный**: ссылается на `u.id` внешнего запроса. Логически
проверяется существование подходящей строки для каждого пользователя;
планировщик может преобразовать это в соединение. `SELECT 1` здесь не
считает строки: важен только факт наличия хотя бы одной. Пользователь
не размножается, даже если заказов несколько.

Для пользователей **без заказов** заменить условие на
`NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id)`.
`IN` удобно для проверки принадлежности набору значений, `EXISTS` —
существования связанной строки; универсального победителя по скорости нет.

!!! warning "NULL в NOT IN"
    `2 NOT IN (1, NULL)` даёт «неизвестно», и `WHERE` такую строку отбрасывает.
    Для отсутствия связи обычно яснее `NOT EXISTS`. Если используешь
    `NOT IN (SELECT ...)`, учитывай NULL во внутренней выборке.

## Как ответить на интервью

Коротко: ключ к `SELECT` — понимать порядок логической обработки
(`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`): из него
следует, почему `WHERE` не видит агрегаты и алиасы, а `HAVING` фильтрует уже
сгруппированное. `JOIN` соединяет таблицы, `INNER` — только совпадения,
`LEFT` — все левые; условие на правую таблицу `LEFT JOIN` держим в `ON`,
не в `WHERE`. `NULL` — «неизвестно», сравнивается только через `IS NULL`.
Для сложных выборок — CTE и оконные функции, которые считают по группе,
не схлопывая строки.
