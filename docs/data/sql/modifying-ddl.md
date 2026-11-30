# Изменение данных и DDL

Команды SQL делятся на группы. Для собеседования важно различать **DML**
(данные) и **DDL** (структура). Возможность отката DDL зависит от СУБД и команды.

| Группа | Команды | Про что |
|---|---|---|
| DML | `INSERT`, `UPDATE`, `DELETE`, `SELECT` | строки данных |
| DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | структура (таблицы, индексы) |
| DCL | `GRANT`, `REVOKE` | права |
| TCL | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | управление транзакцией |

## Изменение данных (DML)

```sql
INSERT INTO users (email) VALUES ('a@x.io') RETURNING id;
UPDATE orders SET status = 'paid' WHERE id = 42;
DELETE FROM orders WHERE created_at < '2024-01-01';
```

Главные правила безопасности:

- **`UPDATE`/`DELETE` почти всегда с `WHERE`.** Без него меняется/удаляется
  вся таблица. Хорошая привычка — сначала выполнить `SELECT` с тем же
  `WHERE`, убедиться, что затронуты нужные строки.
- `RETURNING` (PostgreSQL) — вернуть данные изменённых строк (например,
  сгенерированный `id`), без отдельного `SELECT`.
- **`INSERT ... ON CONFLICT`** (upsert) — вставить или, при нарушении
  уникальности, обновить: `ON CONFLICT (email) DO UPDATE SET ...` /
  `DO NOTHING`. Частый способ идемпотентной вставки.

## Структура таблиц на примере

Схема для [практики](practice.md) начинается с пользователей и заказов:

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

ALTER TABLE users ADD COLUMN active boolean NOT NULL DEFAULT true;
```

PK отличает строки, FK не позволяет создать заказ несуществующего
пользователя, UNIQUE защищает email, CHECK проверяет допустимое значение.
`CHECK (amount >= 0)` сам по себе пропускает NULL: обязательность задаёт
`NOT NULL`. `DEFAULT` подставляет значение, если поле не передали; это
не проверка произвольного ввода.

## DDL и важная особенность

`CREATE TABLE`, `ALTER TABLE ADD COLUMN`, `DROP` меняют структуру. Две вещи,
о которых спрашивают:

- **`DELETE` / `TRUNCATE` / `DROP`.** `DELETE` удаляет строки по условию
  или все строки, оставляя таблицу. `TRUNCATE` очищает таблицу без
  построчного удаления, тоже оставляя её структуру. Обычно быстрее для
  полной очистки, но требует сильной блокировки и учитывает внешние ключи;
  может ждать другие транзакции. `DROP TABLE` удаляет саму таблицу.
  У `TRUNCATE` нет `WHERE`, а DELETE-триггеры не вызываются (для него
  существуют отдельные TRUNCATE-триггеры).
- **DDL и транзакции.** В PostgreSQL DDL **транзакционен** — `CREATE`/`ALTER`
  можно откатить (`ROLLBACK`), они внутри `BEGIN...COMMIT`. Это большое
  удобство для миграций; `TRUNCATE` тоже откатывается. Но есть исключения,
  например `CREATE INDEX CONCURRENTLY` нельзя выполнять в блоке транзакции.
  В других СУБД многие DDL-команды делают неявный commit — проверять
  поведение конкретной команды, а не переносить гарантии PostgreSQL.

Поведение очистки — [документация TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html).

## Пакетные операции

Вставлять тысячу строк тысячей отдельных `INSERT` — медленно (round-trip на
каждую). Правильно — **batch**: один `INSERT` с множеством `VALUES` либо
батч на уровне драйвера/JPA. Аналогично `UPDATE ... WHERE id IN (...)` вместо
цикла. Меньше обращений к БД — меньше накладных расходов и нагрузки.

## Как ответить на интервью

Коротко: DML (`INSERT`/`UPDATE`/`DELETE`) меняет строки, DDL
(`CREATE`/`ALTER`/`DROP`/`TRUNCATE`) — структуру. `UPDATE`/`DELETE` — всегда
с `WHERE`, иначе затронется вся таблица; `RETURNING` и `ON CONFLICT` (upsert)
— полезные приёмы PostgreSQL. `TRUNCATE` быстро чистит таблицу целиком в
обход построчного удаления. Важная деталь: в PostgreSQL DDL транзакционен и
откатывается, а в MySQL/Oracle DDL делает неявный commit. Массовые изменения
— батчами, не по одной строке.
