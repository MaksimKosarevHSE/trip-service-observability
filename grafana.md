# Дашборд Grafana и запросы PromQL

[Обзор](README.md) | [Сбор телеметрии](telemetry.md)

![Дашборд Trip Service для лабы 4 с восемью панелями](images/grafana-lab-04.png)

На дашборде раздельно видны входящие gRPC-вызовы, запросы к Push Service и работа с Kafka. Частоту, задержки и lag показываю на графиках по времени, а результаты публикаций и обработки команд — столбцами за выбранный период. [Скриншот в PR № 4](https://github.com/MaksimKosarevHSE/avito-lab/pull/4#новые-метрики).

## Конфигурация дашборда

Храню дашборд в Git как JSON. В нём сохранены запросы, единицы измерения и расположение панелей. Так изменения запросов видны в diff, а ту же версию дашборда можно загрузить в другом окружении. [Конфиг в репозитории](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/observability/grafana/trip-service-lab-04.json), [копия рядом с отчётом](config/trip-service-lab-04.json).

В окружении лабы `tripgoctl` настраивает источник данных с UID `prometheus`. Панели ссылаются на него по UID и запрашивают метрики, которые хранит Prometheus.

## Запросы панелей

Запросы ниже берут данные Trip Service, собранные через Collector. `$__rate_interval` — окно для расчёта скорости, `$__range` — весь выбранный диапазон. [Переменные Prometheus в Grafana](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/#use-__rate_interval).

### Частота входящих gRPC-запросов

```promql
sum by (rpc_method, rpc_grpc_status_code) (
  rate(rpc_server_duration_seconds_count{
    job="otel-collector",
    exported_job="tripgo/trip-service",
    rpc_method=~"/tripgo.trip.v1.TripService/.*"
  }[$__rate_interval])
)
```

Каждый завершённый RPC увеличивает `_count` на единицу. `rate()` даёт число вызовов в секунду, а группировка показывает отдельные линии по методу и статусу.

### p95 длительности по методу

```promql
histogram_quantile(0.95,
  sum by (le, rpc_method) (
    rate(rpc_server_duration_seconds_bucket{
      job="otel-collector",
      exported_job="tripgo/trip-service",
      rpc_method=~"/tripgo.trip.v1.TripService/.*"
    }[$__rate_interval])
  )
)
```

По корзинам гистограммы (`le` — верхняя граница) Prometheus оценивает задержку, в которую укладывается 95% вызовов метода. Для p99 используется `0.99`. Если новых вызовов в окне не было, перцентиль не определён и на графике появляется разрыв. [Функция histogram_quantile](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile).

### Результаты обработки команд за выбранный диапазон

```promql
round(
  sum by (result) (
    increase(tripgo_commands_consumed_total{
      job="otel-collector",
      exported_job="tripgo/trip-service"
    }[$__range])
  )
)
```

`increase()` оценивает, сколько команд обработано за выбранный период. Группировка даёт отдельные столбцы для `ok`, `duplicate` и `dlq`. Здесь показана основная часть запроса. [Полный запрос панели](https://github.com/MaksimKosarevHSE/avito-lab/blob/25a9b30b8f79739f4a596f4a2f168c7d25aa6479/observability/grafana/trip-service-lab-04.json#L210-L224).
