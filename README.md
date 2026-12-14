# Наблюдаемость Trip Service

Я настроил в Trip Service JSON-логи, метрики и трейсы. Сначала подключил телеметрию HTTP и PostgreSQL, затем добавил метрики фоновых воркеров и инструментировал gRPC и Kafka. [HTTP и PostgreSQL в PR № 2](https://github.com/MaksimKosarevHSE/avito-lab/pull/2), [воркеры в PR № 3](https://github.com/MaksimKosarevHSE/avito-lab/pull/3), [gRPC и Kafka в PR № 4](https://github.com/MaksimKosarevHSE/avito-lab/pull/4).

- [Как собирается телеметрия](telemetry.md) — библиотеки, путь данных и типы метрик.
- [Как устроен дашборд](grafana.md) — зачем храню настройки в JSON и что показывают запросы PromQL.

## Пример разбора ошибки Kafka-команды

На этом примере видно, как связать результат обработки в Grafana с конкретным сообщением, причиной ошибки в логе и спанами в Jaeger.

Я отправил в `trip.commands.v1` сообщение с телом `{}`. Это корректный JSON, но без обязательного `command_id`. Сервис отклонил команду на валидации и отправил исходную запись в отдельный топик для ошибок, `trip.commands.v1.dlq`. [Исходная запись в Redpanda](images/redpanda-command.png), [сценарий в PR № 4](https://github.com/MaksimKosarevHSE/avito-lab/pull/4#dlq).

![Запись в Redpanda Console с исходным ключом, телом и заголовками DLQ](images/redpanda-dlq.png)

У исходной записи были партиция **1** и offset **4**. В DLQ запись получила собственные партицию **0** и offset **3**. Для связи с исходной записью нужно смотреть `dlq.original_partition` и `dlq.original_offset`. Эти поля совпадают с партицией и offset в JSON-логе сервиса.

```json
{
  "time": "2026-12-10T23:27:51.930337371+03:00",
  "level": "ERROR",
  "msg": "trip command sent to DLQ",
  "service": "trip-service",
  "topic": "trip.commands.v1",
  "partition": 1,
  "offset": 4,
  "error": "command_id is required",
  "trace_id": "2040fbb9b83df0b4dbd5bb3d04d11d22",
  "span_id": "9cc5208ca364b3cf"
}
```

В заголовке `traceparent` видно начало того же `trace_id`, что и в логе. По полному идентификатору из лога в Jaeger можно найти спаны обработки команды и публикации в DLQ. Валидация завершилась ошибкой до обращения к базе.

Счётчик `tripgo.commands.consumed{result="dlq"}` увеличивается после успешной записи в DLQ. При ошибке публикации consumer пишет отдельный лог и оставляет offset команды незакоммиченным. Такая ошибка видна в логе, а незакоммиченная запись продолжает учитываться в lag. [Обработка команды и метрика](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/consumer/tripcommands/consumer.go#L163-L214), [ручной коммит](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/internal/consumer/tripcommands/consumer.go#L67-L89).
