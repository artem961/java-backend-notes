# Метрики из Spring

Чтобы метрики можно было собирать, сервис должен их **отдавать наружу** в понятном
формате. В Spring Boot **Micrometer** создаёт и обновляет измерения, а подключённый
registry отвечает за их представление/экспорт. **Actuator** даёт служебные endpoints.
Платформа наблюдаемости затем собирает эти данные и строит графики.

## Micrometer — фасад для метрик

**Micrometer** — это фасад над метриками, как SLF4J над логами: единый API в коде, а
конкретный бэкенд (Prometheus, Graphite, Datadog…) подключается зависимостью и меняется
без правки кода. В Spring Boot Micrometer встроен, писать вручную интеграцию не нужно.

Например, для формата Prometheus к приложению с Actuator добавляют registry
(это библиотека Micrometer, не отдельный Spring Boot starter):

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Также разрешают публикацию endpoint **`/actuator/prometheus`** по HTTP и доступ
к нему для сборщика. Одна зависимость не гарантирует доступность endpoint.
Получившийся текст может периодически забирать совместимый сборщик (pull).
[Экспорт метрик Spring Boot](https://docs.spring.io/spring-boot/reference/actuator/metrics.html#actuator.metrics.export.prometheus).

```mermaid
flowchart LR
    Code["Код и готовое инструментирование"] --> R["MeterRegistry<br/>измерения Micrometer"]
    R --> Export["Registry + endpoint<br/>или другой экспорт"]
    Export --> Platform["Сборщик → платформа"]
```

## Что доступно из коробки

Самое ценное — куча полезных метрик появляется **без единой строки кода**:

- **`http.server.requests`** — количество и длительность HTTP-запросов, с метками по
  эндпоинту, методу и статусу. Это и есть готовый RED по каждому эндпоинту;
- **`jvm.memory.used`**, **`jvm.gc.pause`** — память и паузы сборщика мусора;
- **`jvm.threads.live`** — число потоков;
- **`hikaricp.connections.*`** — состояние пула коннектов к базе (занятые, ожидающие);
- **`system.cpu.usage`** — загрузка CPU.

Наличие конкретной метрики зависит от подключённых компонентов и инструментирования:
без HikariCP не будет его пула, а сам факт наличия registry не измеряет любую операцию.

## Своя метрика

Когда нужно померить что-то своё (например, число оформленных заявок), берут
`MeterRegistry` и заводят счётчик или таймер:

```java
@Service
public class OrderService {
    private final Counter ordersCreated;

    public OrderService(MeterRegistry registry) {
        this.ordersCreated = registry.counter("orders.created");
    }

    public void create(Order order) {
        // ... бизнес-логика ...
        ordersCreated.increment();   // +1 к счётчику
    }
}
```

Для замера времени есть **Timer**: при записи длительности он учитывает число
наблюдений и суммарное время. Гистограммы и перцентили зависят от registry и настроек;
они не появляются автоматически у любого таймера. `@Timed` требует поддерживающего
инструментирования/аспекта, а не только аннотации над произвольным методом.
[Timer в Micrometer](https://docs.micrometer.io/micrometer/reference/concepts/timers.html).

## Как это выглядит на эндпоинте

`/actuator/prometheus` отдаёт простой текст «имя метрики с метками → значение»:

```
http_server_requests_seconds_count{uri="/orders",status="200"} 1284
http_server_requests_seconds_sum{uri="/orders",status="200"} 41.7
jvm_memory_used_bytes{area="heap"} 268435456
```

Интервал опроса задаётся у сборщика. Этот endpoint — **пример формата экспорта**,
а не готовая инструкция подключения к SAGE. Роли платформы показаны в
[пути метрики](../prometheus/how-prometheus-works.md).

## А если приложение на Kora

В Kora модуль метрик тоже использует Micrometer и `MeterRegistry`; endpoint
для сбора публикует служебный HTTP-сервер. Не нужно переносить настройки Actuator
в Kora: подключение модуля, доступность endpoint и метрики интеграций проверяют
по документации своей ветки фреймворка.
[Метрики Kora](https://kora-projects.github.io/kora-docs/v1/en/documentation/metrics/).

## Как ответить на интервью

Коротко: в Spring Boot метрики отдаёт **Actuator** вместе с **Micrometer**. Micrometer —
это фасад над метриками, как SLF4J над логами: единый API, а бэкенд подключается
зависимостью. Для Prometheus подключают registry и разрешают endpoint
`/actuator/prometheus` для сборщика. При подключённых компонентах доступны
готовые измерения: `http.server.requests` — основа RED по эндпоинтам,
метрики памяти и GC, число потоков, состояние пула HikariCP, CPU. Свою метрику заводишь
через `MeterRegistry` — `Counter` для подсчёта событий или `Timer`/`@Timed` для замера
времени. Экспорт и получение данных платформой проверяют отдельно;
для перцентилей нужна подходящая настройка распределения.
