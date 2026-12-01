# Исключения и откат транзакции

Логично ожидать: «вылетело исключение → транзакция откатилась». Но в Spring это
верно **не для всех** исключений. Здесь кроется частая ошибка, поэтому разберём
правило отката подробно.

## Правило по умолчанию

Spring откатывает транзакцию **только при `RuntimeException` (unchecked) и `Error`**.
При **проверяемом (checked) исключении** автоматического отката по этому правилу нет:
транзакция может закоммититься, если не помечена rollback-only по другой причине.

```mermaid
flowchart TD
    E["Из метода вылетело исключение"] --> Q{"Какое?"}
    Q -->|"RuntimeException / Error"| R["rollback (откат)"]
    Q -->|"checked, например IOException"| C["Нет автоматического отката по этому правилу"]
```

Пример ловушки:

```java
@Transactional
public void save() throws IOException {
    repo.save(order);          // записали в БД
    sendFile();                // бросает checked IOException
    // транзакция закоммитится, order останется в БД, хотя дальше всё сломалось
}
```

Почему так исторически: unchecked-исключения считаются «программными ошибками»
(что-то пошло не так → откатываем), а checked — «ожидаемыми ситуациями», которые код
якобы обрабатывает сам.

## Как управлять откатом

**Откатывать и на checked-исключениях** — через `rollbackFor`:

```java
@Transactional(rollbackFor = Exception.class)   // откат на любом исключении
public void save() throws IOException { ... }
```

**Наоборот, не откатывать на конкретном unchecked** — через `noRollbackFor`:

```java
@Transactional(noRollbackFor = SomeBusinessException.class)
```

## Вторая ловушка: проглоченное исключение

Если исключение поймано внутри метода и **не проброшено**, внешний прокси не применит
к нему правило отката. Но вложенный вызов или ORM уже могли пометить общую транзакцию
**rollback-only**:

```java
@Transactional
public void save() {
    try {
        repo.save(order);
        risky();
    } catch (Exception e) {
        log.error("ошибка", e);   // catch не снимает возможный rollback-only
    }
}
```

Если других причин для отката нет, пойманная ошибка может закончиться commit.
Если есть rollback-only, commit не состоится; на внешней границе возможен
`UnexpectedRollbackException`. Чтобы явно потребовать откат, можно пробросить
подходящее исключение через прокси либо пометить транзакцию вручную:

```java
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```

## Что запомнить

- По умолчанию откат — **только на unchecked** (`RuntimeException`/`Error`).
- На **checked**-исключениях по умолчанию **commit** — если нужен откат, ставь
  `rollbackFor = Exception.class`.
- Перехват исключения не снимает уже выставленный **rollback-only**.
- Принудительно откатить можно через `setRollbackOnly()`.

[Транзакционные границы и rollback-only](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html).
