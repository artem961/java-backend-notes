# Практика SQL

Сначала напиши запрос самостоятельно, затем открой решение. Все задачи
используют **одну схему PostgreSQL**. Каждый заказ имеет сохранённую итоговую
сумму, каждая позиция — количество и цену на момент покупки.

## Схема и исходные данные

```mermaid
erDiagram
    users ||--o{ orders : оформляет
    orders ||--o{ order_items : содержит
    products ||--o{ order_items : входит
    users {
        bigint id PK
        text email UK
        text city
    }
    orders {
        bigint id PK
        bigint user_id FK
        text status
        numeric amount
        timestamp created_at
    }
    order_items {
        bigint order_id PK,FK
        bigint product_id PK,FK
        int quantity
        numeric unit_price
    }
    products {
        bigint id PK
        text name
    }
```

Пользователи: **1 — Анна**, **2 — Борис**, **3 — Вера**, **4 — Глеб**.
Товары: **10 — Книга**, **20 — Мышь**.

| Заказ | Пользователь | Статус | Сумма | Дата в январе 2025 |
|---|---|---|---|---|
| 101 | 1 | paid | 100 | 01 |
| 102 | 1 | new | 300 | 02 |
| 103 | 2 | paid | 200 | 02 |
| 104 | 1 | paid | 200 | 03 |
| 105 | 3 | cancelled | 500 | 04 |
| 106 | 2 | paid | 200 | 05 |

??? example "Создать таблицы и заполнить учебную БД"
    Выполнять в пустой учебной схеме. Полные дата/время здесь без часового
    пояса, все события — в полдень. Денежные суммы — `numeric`, не float.

    ```sql
    CREATE TABLE users (
        id bigint PRIMARY KEY,
        email text NOT NULL UNIQUE,
        city text
    );
    CREATE TABLE orders (
        id bigint PRIMARY KEY,
        user_id bigint NOT NULL REFERENCES users(id),
        status text NOT NULL CHECK (status IN ('new', 'paid', 'cancelled')),
        amount numeric(12,2) NOT NULL CHECK (amount >= 0),
        created_at timestamp NOT NULL
    );
    CREATE TABLE products (id bigint PRIMARY KEY, name text NOT NULL);
    CREATE TABLE order_items (
        order_id bigint REFERENCES orders(id),
        product_id bigint REFERENCES products(id),
        quantity integer NOT NULL CHECK (quantity > 0),
        unit_price numeric(12,2) NOT NULL CHECK (unit_price >= 0),
        PRIMARY KEY (order_id, product_id)
    );

    INSERT INTO users VALUES
        (1, 'anna@example.org', 'Москва'),
        (2, 'boris@example.org', 'Казань'),
        (3, 'vera@example.org', 'Москва'),
        (4, 'gleb@example.org', NULL);
    INSERT INTO products VALUES (10, 'Книга'), (20, 'Мышь');
    INSERT INTO orders VALUES
        (101, 1, 'paid',      100, '2025-01-01 12:00'),
        (102, 1, 'new',       300, '2025-01-02 12:00'),
        (103, 2, 'paid',      200, '2025-01-02 12:00'),
        (104, 1, 'paid',      200, '2025-01-03 12:00'),
        (105, 3, 'cancelled', 500, '2025-01-04 12:00'),
        (106, 2, 'paid',      200, '2025-01-05 12:00');
    INSERT INTO order_items VALUES
        (101, 10, 1, 100),
        (102, 10, 1, 100), (102, 20, 1, 200),
        (103, 20, 1, 200),
        (104, 10, 2, 100),
        (105, 10, 5, 100),
        (106, 20, 1, 200);
    ```

## 1. Фильтрация и порядок

Найди оплаченные заказы на сумму не меньше 150, сначала самые новые.
Оставь не больше трёх. **Ожидаемые ID:** 106, 104, 103.

??? success "Решение"
    ```sql
    SELECT id, amount FROM orders
    WHERE status = 'paid' AND amount >= 150
    ORDER BY created_at DESC, id DESC
    LIMIT 3;
    ```

    Второй ключ сортировки разрешает ничью по дате.

## 2. JOIN нескольких таблиц

Выведи email владельца, ID заказа, название товара и стоимость позиции
для оплаченных заказов. **Ожидается:** 101/Книга/100, 103/Мышь/200,
104/Книга/200, 106/Мышь/200, рядом email соответствующего владельца.

??? success "Решение"
    ```sql
    SELECT u.email, o.id, p.name, i.quantity * i.unit_price AS line_total
    FROM users u
    JOIN orders o ON o.user_id = u.id
    JOIN order_items i ON i.order_id = o.id
    JOIN products p ON p.id = i.product_id
    WHERE o.status = 'paid'
    ORDER BY o.id, p.id;
    ```

    Считаем цену **позиции**, а не повторяем `o.amount` для каждого товара.
    После JOIN к нескольким позициям сумма заказа дублировалась бы.

## 3. Отсутствие связанных строк

Найди пользователей вообще без заказов. **Ожидается:** пользователь 4.

??? success "Решение"
    ```sql
    SELECT u.id, u.email
    FROM users u
    LEFT JOIN orders o ON o.user_id = u.id
    WHERE o.id IS NULL
    ORDER BY u.id;
    ```

    Проверяем PK правой таблицы: он не бывает NULL у существующей строки.
    Альтернатива — `NOT EXISTS` с условием `o.user_id = u.id`.

## 4. GROUP BY и HAVING

Для пользователей с двумя и более оплаченными заказами найди их количество
и сумму. **Ожидается:** `(1, 2, 300)`, `(2, 2, 400)`.

??? success "Решение"
    ```sql
    SELECT user_id, count(*) AS cnt, sum(amount) AS total
    FROM orders
    WHERE status = 'paid'
    GROUP BY user_id
    HAVING count(*) >= 2
    ORDER BY user_id;
    ```

    Статус фильтрует строки до группировки, количество — группы после неё.

## 5. EXISTS без дублирования пользователей

Найди пользователей, купивших Мышь (товар 20) хотя бы в одном оплаченном
заказе. Один пользователь — одна строка. **Ожидается:** пользователь 2.

??? success "Решение"
    ```sql
    SELECT u.id, u.email
    FROM users u
    WHERE EXISTS (
        SELECT 1 FROM orders o
        JOIN order_items i ON i.order_id = o.id
        WHERE o.user_id = u.id AND o.status = 'paid' AND i.product_id = 20
    )
    ORDER BY u.id;
    ```

    У Бориса два подходящих заказа, но EXISTS только проверяет наличие.

## 6. Последний заказ в группе

Для каждого пользователя с заказами найди последний заказ независимо от
статуса. При равном времени выбирай больший ID.
**Ожидается:** `(1, 104)`, `(2, 106)`, `(3, 105)`.

??? success "Решение"
    ```sql
    WITH numbered AS (
        SELECT user_id, id,
               row_number() OVER (
                   PARTITION BY user_id ORDER BY created_at DESC, id DESC
               ) AS rn
        FROM orders
    )
    SELECT user_id, id FROM numbered WHERE rn = 1 ORDER BY user_id;
    ```

    `max(created_at)` сам по себе не возвращает остальные поля нужного заказа.

## 7. Ранжирование с ничьей

Присвой каждому заказу ранг суммы внутри пользователя: равным суммам —
один ранг, без пропусков. **Ожидается:** у 1 заказы 102→1, 104→2, 101→3;
у 2 заказы 103→1 и 106→1; у 3 заказ 105→1.

??? success "Решение"
    ```sql
    SELECT user_id, id, amount,
           dense_rank() OVER (PARTITION BY user_id ORDER BY amount DESC) AS rnk
    FROM orders
    ORDER BY user_id, rnk, id;
    ```

    Не добавляем ID в порядок **окна**: это сделало бы одинаковые суммы
    разными позициями. Во внешнем ORDER BY ID помогает стабильно показать ничьи.

## 8. Накопительный итог

Для каждого оплаченного заказа выведи сумму оплаченных заказов пользователя
от первого до текущего. **Ожидается:** 101→100, 104→300, 103→200, 106→400
(в порядке пользователя, даты, ID).

??? success "Решение"
    ```sql
    SELECT user_id, id,
           sum(amount) OVER (
               PARTITION BY user_id ORDER BY created_at, id
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS running_total
    FROM orders
    WHERE status = 'paid'
    ORDER BY user_id, created_at, id;
    ```

    WHERE выполняется до окна, поэтому отменённые и новые заказы в сумму
    не попадают.

## 9. UPDATE с проверкой текущего состояния

Переведи заказ 102 из `new` в `paid`, верни ID и новый статус.
Повторная попытка не должна снова менять строку.
**Ожидается:** первый UPDATE — `(102, paid)`, второй — 0 строк.

??? success "Решение"
    ```sql
    BEGIN;
    UPDATE orders SET status = 'paid'
    WHERE id = 102 AND status = 'new'
    RETURNING id, status;

    UPDATE orders SET status = 'paid'
    WHERE id = 102 AND status = 'new'
    RETURNING id, status;
    ROLLBACK;
    ```

    Состояние проверяет сам UPDATE, а не предварительный SELECT в приложении.
    Ноль строк может означать неподходящий статус **или** отсутствие заказа.
    ROLLBACK возвращает учебные данные в исходное состояние.

## 10. INSERT и конфликт уникальности

Добавь пользователя 5 с email `denis@example.org`. Если email уже существует,
не добавляй дубль. **Ожидается:** первый INSERT вернёт 5, повторный — 0 строк.

??? success "Решение"
    ```sql
    BEGIN;
    INSERT INTO users (id, email, city)
    VALUES (5, 'denis@example.org', 'Омск')
    ON CONFLICT (email) DO NOTHING RETURNING id;

    INSERT INTO users (id, email, city)
    VALUES (5, 'denis@example.org', 'Омск')
    ON CONFLICT (email) DO NOTHING RETURNING id;
    ROLLBACK;
    ```

    От гонки защищает UNIQUE в БД. Проверка «сначала SELECT, потом INSERT»
    сама по себе такой гарантии не даёт. Цель конфликта здесь — email:
    столкновение ID с **другим** email всё ещё приведёт к ошибке PK.

Если запрос не получился, вернись к [выборкам](querying.md),
[окнам](aggregation.md) или [изменению данных](modifying-ddl.md).
