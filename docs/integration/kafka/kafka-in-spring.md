# Kafka в Spring

Spring for Apache Kafka (`spring-kafka`) прячет низкоуровневый клиент за
удобными абстракциями: `KafkaTemplate` для отправки и `@KafkaListener` для
чтения.

## Один согласованный вариант настроек

Для примера передаём JSON **как строку**: Kafka использует StringSerializer /
StringDeserializer, а разбор и проверка события — задача обработчика.
Предполагаем, что топик `orders` создан и брокер доступен по указанному адресу.

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      properties:
        enable.idempotence: true
    consumer:
      group-id: billing
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      enable-auto-commit: false
      auto-offset-reset: earliest
    listener:
      concurrency: 3
      ack-mode: record
```

`concurrency=3` создаёт три consumer в этом экземпляре приложения, а не
три потока на каждую партицию. Вместе с другими экземплярами они делят
партиции группы `billing`; избыток consumer останется без назначения.
`earliest` применяется только если у группы нет пригодного offset.

## Отправка — KafkaTemplate

```java
// Поле template: внедрённый KafkaTemplate<String, String>
void publish(String accountId, String eventJson) {
    template.send("orders", accountId, eventJson)
        .whenComplete((result, error) -> {
            if (error != null) {
                log.error("Не удалось подтвердить публикацию", error);
            } else {
                log.info("Записано: partition={}, offset={}",
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            }
        });
}
```

Ключ (`accountId`) определяет партицию — события по одному счёту попадают
в один журнал при стабильном распределении. Успешный future означает
подтверждение producer в соответствии с `acks`, **не обработку consumer**.
Ошибки могут возникнуть и сразу при вызове send, до получения future.
Логирование результата показывает точку наблюдения; бизнес-критичную
публикацию нужно надёжно повторять/согласовывать с БД, например через
[Outbox](../../engineering/design/outbox.md).

## Чтение — @KafkaListener

```java
@KafkaListener(topics = "orders") // group-id billing взят из конфигурации
public void onOrder(ConsumerRecord<String, String> record) {
    orderHandler.handle(record.value()); // синхронно: проверить, дедуплицировать, сохранить
}
```

- `groupId` — группа консьюмеров; разные группы читают топик независимо.
- Spring сам управляет контейнерами слушателей, поллингом и (при настройке) коммитом
  offset.

Здесь `enable-auto-commit=false` отключает commit **клиента Kafka**,
а `ack-mode=record` поручает **контейнеру Spring** продвигать offset после
успешного возврата record-listener. Это согласованные настройки, а не
требование вручную вызывать `consumer.commitSync()` внутри listener.
Параметр `Acknowledgment` в этом варианте также не нужен: он относится
к режимам ручного подтверждения.

Если `handle()` только запустил задачу в executor и вернулся, контейнер
может подтвердить запись **до завершения задачи**. В примере работа и commit
бизнес-транзакции должны завершиться до возврата. Ошибку передаём наружу,
чтобы контейнер запустил обработчик ошибок; проглотить её и вернуться —
значит объявить обработку успешной.

## Надёжность и ошибки

- **Коммит offset** — настраивают режим (ручной/после обработки), чтобы
  получить at-least-once и не терять сообщения.
- **Ошибки обработки** — есть `DefaultErrorHandler` с ретраями и **backoff**;
  после исчерпания попыток «отравленное» сообщение отправляют в **Dead Letter
  Topic (DLT)**, чтобы не блокировать очередь.
- **Идемпотентность** обработки — на стороне приложения (запоминать
  обработанные id), потому что режим at-least-once допускает повторы.

### Ограниченные повторы и DLT

Пример для обычного record-listener без Kafka-транзакций:

```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<String, String> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,
        (record, error) -> new TopicPartition(record.topic() + ".DLT", record.partition()));
    recoverer.setFailIfSendResultIsError(true);
    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2L));
}
```

В Boot такой bean подхватывает **автоконфигурируемая** listener factory;
в собственной factory обработчик подключают явно. `FixedBackOff(1000, 2)`
означает две повторные попытки с секундным интервалом **после первой**,
то есть до трёх вызовов для повторяемой ошибки. Неповторяемые ошибки
классифицируют отдельно; некоторые ошибки фреймворк считает такими по умолчанию.

```mermaid
flowchart LR
    L["Listener: попытка 1"] -->|временная ошибка| R1["пауза → попытка 2"]
    R1 -->|ошибка| R2["пауза → попытка 3"]
    R2 -->|ошибка| D["orders.DLT<br/>payload + данные ошибки"]
    D -->|публикация подтверждена| N["Recovery завершён<br/>контейнер может продвинуть offset"]
    D -->|публикация не удалась| E["Ошибка recovery<br/>не считать запись спасённой"]
```

Создать `orders.DLT` нужно заранее: при выборе той же партиции в нём
должно быть не меньше партиций, чем в исходном топике. Проверка результата
DLT-отправки нужна, чтобы не замаскировать её сбой успешным recovery.
Публикация в DLT и commit исходного offset в этом примере — **не одна
атомарная Kafka-транзакция**: возможны повторные DLT-записи после сбоя.

В DLT нужны наблюдение и владелец: изучить исключение, исправить данные
или обработчик и затем контролируемо повторить событие с прежним ID.
После пропуска ошибочной записи последующие события могут продвинуться
вперёд: поздний replay уже не сохраняет первоначальный бизнес-порядок.
Ограниченный блокирующий retry тоже задерживает остальные записи;
retry-топики разгружают основной поток, но могут менять порядок ещё раньше.

Режимы — [listener containers](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html),
повторы — [обработка ошибок](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html).

## Сериализация и схемы

JSON прост, но не следит за совместимостью схем. На проде для контроля
эволюции сообщений часто используют **Avro + Schema Registry** — тогда продюсер
и консьюмеры договариваются о схеме централизованно.

Контракт и варианты сериализации — [Avro](../avro/avro.md) и
[Schema Registry](../avro/schema-registry.md). Для учебного примера здесь
достаточно строки; производственный формат определяется контрактом команды.

## Как ответить на интервью

Коротко: в Spring отправляют через `KafkaTemplate.send(topic, key, value)`, где
ключ задаёт партицию и порядок, а читают через `@KafkaListener` с `groupId`.
Spring берёт на себя поллинг и коммит offset; для надёжности настраивают коммит
после обработки (at-least-once) и обработчик ошибок с ретраями и backoff, а
неисправимые сообщения уводят в Dead Letter Topic, чтобы не застревала очередь.
Идемпотентность обработки — на приложении. На проде вместо JSON часто берут
Avro + Schema Registry для контроля эволюции схем.
