# Как собирается телеметрия

[Обзор](README.md) | [Дашборд Grafana](grafana.md)

## Сбор и хранение данных

```text
Trip Service отправляет метрики и трейсы по OTLP в Collector.
Prometheus опрашивает Collector. Grafana запрашивает метрики у Prometheus.
Collector пересылает трейсы в Jaeger.
Trip Service пишет JSON-логи в stdout через slog.
```

SDK периодически отправляет метрики, а завершённые спаны экспортирует пакетами. Prometheus каждые 5 секунд опрашивает endpoint Collector. Это отдельный интервал, он не задаёт частоту экспорта из приложения. [Настройка SDK](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/telemetry/providers.go#L52-L99), [окружение курса](https://github.com/course-go-autumn-2026/course/blob/main/homework/docs/environment.md).

В JSON-логах обёртка над `slog` берёт `trace_id` и `span_id` из контекста. По ним можно перейти от записи в логе к конкретному спану в Jaeger. [Обработчик логов](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/telemetry/logger.go#L23-L54).

## Почему выбрал эти инструменты

**OpenTelemetry и Collector.** Одного SDK хватает для HTTP, gRPC, PostgreSQL и Kafka. В приложении я настраиваю адрес Collector, а маршрутизация в Jaeger и выдача метрик для Prometheus остаются в конфиге окружения. При замене хранилища не приходится менять код обработчиков.

**Спаны и метрики приложения.** `otelhttp` создаёт HTTP-спаны, `otelgrpc` — спаны входящих и исходящих RPC, `otelpgx` — спаны операций с PostgreSQL. Для событий Kafka подключил `kotel` к хукам `franz-go`. Результат обработки команды, например `duplicate` или `dlq`, считаю в приложении, где известен итог. Серверный gRPC-interceptor добавляет сведения об ошибке в уже созданный спан. Длительность и код ответа записывает отдельный interceptor метрик. [Подключение gRPC](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/container/container.go#L384-L405), [подключение Kafka](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/kafka/producer.go#L24-L63).

**Передача контекста.** В gRPC контекст передаётся через metadata, в Kafka — через заголовки записи. `traceparent` несёт идентификатор трейса и родительского спана. Когда сообщение уже в Kafka, одного Go-контекста отправителя не хватит. Поэтому consumer извлекает контекст из самого сообщения и использует его для спана обработки. При публикации в DLQ producer получает контекст обработки и добавляет заголовок со своим спаном того же трейса. [W3C Trace Context](https://www.w3.org/TR/trace-context/), [создание спана обработки](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/consumer/tripcommands/consumer.go#L163-L191).

**Prometheus, Grafana и Jaeger.** Prometheus хранит временные ряды и вычисляет агрегаты. Grafana показывает их по выбранному диапазону, а Jaeger позволяет посмотреть одну операцию со вложенными вызовами. Для конкретной ошибки сохраняю детали и `trace_id` в логе. Если использовать идентификаторы поездок и команд как лейблы метрик, на каждый новый ID появится отдельный ряд. Поэтому у HTTP храню шаблон маршрута, у gRPC — имя метода и код ответа. [HTTP middleware метрик](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/http/middleware/metrics.go#L58-L96), [gRPC-метрики](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/grpc/interceptors/metrics.go#L48-L84).

## Какие типы метрик использую

| Тип | Примеры из проекта | Почему подходит |
|---|---|---|
| Counter | `tripgo.commands.consumed`, `tripgo.events.published`, `tripgo.push.requests` | Добавляю единицу по завершении операции. По приросту считаю количество за интервал, по скорости прироста — частоту вызовов. |
| Observable gauge | `tripgo.consumer.lag`, `tripgo.position_requests.queue.size` | Состояние может и расти, и падать. SDK читает текущее значение через callback во время сбора. |
| Histogram | `rpc.server.duration`, `rpc.client.duration`, `messaging.publish.duration` | Записываю длительность в секундах. Счётчики по корзинам позволяют оценить p95 и p99 и увидеть хвост задержек. |
| UpDownCounter | `http.server.active_requests` | При входе запроса добавляю 1, при завершении вычитаю 1. Так получаю число запросов, которые обрабатываются прямо сейчас. |

Для **consumer lag** приложение само спрашивает Kafka через `kadm.Lag`, берёт группу `trip-service` и суммирует отставание по партициям `trip.commands.v1`. Kafka сообщает, насколько закоммиченные позиции отстают от конца лога. Prometheus получает готовое значение через Collector. [Метрики Kafka и callback](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/telemetry/messaging/metrics.go#L28-L119), [расчёт lag](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/kafka/consumer.go#L99-L114), [метрики очереди](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/telemetry/position/metrics.go#L24-L55).

У события `trip.completed` отдельно считаю успех и ошибку публикации. Поездка уже закоммичена в PostgreSQL, поэтому ошибка Kafka не отменяет завершение. Если процесс остановится до попытки публикации, метрика ошибки не успеет обновиться. Outbox позволил бы сохранить событие вместе с изменением поездки и выпустить его позже. [Порядок завершения и отправки события](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/usecase/trip/finish/service.go#L88-L109).

## Что видно в Jaeger

На снимке из лабы 2 запрос `GET /api/v1/trips/{tripId}` вернул `404` примерно за 3,5 мс. Под HTTP-спаном видны получение соединения и `SELECT`. У раскрытого спана примерно 1,3 мс, а в атрибутах указаны PostgreSQL и текст параметризованного SQL. Длительности вложенных спанов входят во время родительского спана. [Скриншот в PR № 2](https://github.com/MaksimKosarevHSE/avito-lab/pull/2#jaeger), [настройка трассировки PostgreSQL](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/infra/postgres/tracer.go#L81-L110).

![Jaeger: HTTP-запрос, получение соединения и вложенный SELECT](images/jaeger-http-postgres.png)
