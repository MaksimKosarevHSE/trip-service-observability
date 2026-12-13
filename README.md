# Наблюдаемость Trip Service

Я настроил в Trip Service JSON-логи, метрики и трейсы. Сначала подключил телеметрию HTTP и PostgreSQL, затем добавил метрики фоновых воркеров и инструментировал gRPC и Kafka. [HTTP и PostgreSQL в PR № 2](https://github.com/MaksimKosarevHSE/avito-lab/pull/2), [воркеры в PR № 3](https://github.com/MaksimKosarevHSE/avito-lab/pull/3), [gRPC и Kafka в PR № 4](https://github.com/MaksimKosarevHSE/avito-lab/pull/4).

- [Как собирается телеметрия](telemetry.md) — библиотеки, путь данных и типы метрик.
- [Как устроен дашборд](grafana.md) — зачем храню настройки в JSON и что показывают запросы PromQL.
