[Документация Yandex Cloud](../../../index.md) > [Monium](../../index.md) > Справочник API > Метрики > [REST](../index.md) > [MetricsData](index.md) > prometheusMetrics

# Метод prometheusMetrics
Экспортирует метрики сервиса в [формате Prometheus](https://prometheus.io/docs/instrumenting/exposition_formats/). Из каталога выгружаются все метрики сервиса или только метрики, соответствующие селектору `selectors`.

## HTTP-запрос {#https-request}
```
GET https://monitoring.api.cloud.yandex.net/monitoring/v2/prometheusMetrics
Authorization: Bearer <API-ключ>
```

## Заголовки {#headers}
Заголовок | Описание
--- | ---
Authorization | API-ключ сервисного аккаунта. В качестве префикса необходимо использовать `Bearer`, а не `Api-Key`.

## Query-параметры {#query_params}

Параметр | Описание
--- | ---
folderId | Обязательное поле. Идентификатор каталога, из которого необходимо выгружать метрики. Максимальная длина строки в символах — 50.
service | Обязательное поле. [Идентификатор](../../operations/metric/prometheusExport.md) сервиса, из которого необходимо выгружать метрики.
selectors | Необязательный параметр. Строка с условиями отбора метрик на [языке запросов](../../concepts/querying.md#expressions). Условия заключаются в фигурные скобки и разделяются запятыми, например `{name="disk_write_bytes", resource_id="fhmpnl2v1rsj********"}`. Метка `name` задает имя метрики, а `resource_id` — идентификатор ресурса. Селектор сужает выгрузку внутри выбранных `folderId` и `service`.

В параметре `selectors` поддерживаются операторы `=`, `!=`, `==`, `!==`, `=~`, `!~` и шаблоны с символами `*` и `|`. Условия внутри селектора объединяются по `AND`.

Если параметр `selectors` не указан или его значение пустое, выгружаются все метрики выбранного сервиса.

## Пример запроса {#example}

Запрос позволяет выгрузить метрику `disk_write_bytes` для определенной ВМ.

```bash
curl -G 'https://monitoring.api.cloud.yandex.net/monitoring/v2/prometheusMetrics' \
  --data-urlencode 'folderId=<идентификатор_каталога>' \
  --data-urlencode 'service=compute' \
  --data-urlencode 'selectors={name="disk_write_bytes", resource_id="fhmpnl2v1rsj********"}' \
  -H 'Authorization: Bearer <api_ключ>'
```

Где:

* `folderId` — идентификатор каталога, из которого нужно выгрузить метрики.
* `service` — идентификатор сервиса.
* `selectors` — условия отбора метрик:
  * `name` — имя метрики.
  * `resource_id` — идентификатор ресурса, метрики которого нужно выгрузить. В примере `fhmpnl2v1rsj********` — идентификатор ВМ.
* `<api_ключ>` — API-ключ сервисного аккаунта.

## Ответ {#responses}
**HTTP Code: 200 - OK**

Метрики сервиса в формате Prometheus.

```bash
# TYPE disk_flush_ops_failed gauge
disk_flush_ops_failed{device="fhm4madvd612********", resource_id="fhmpnl2v1rsj********", resource_type="vm"} 0.0
# TYPE disk_read_ops_in_flight gauge
disk_read_ops_in_flight{device="fhm4madvd612********", resource_id="fhmpnl2v1rsj********", resource_type="vm"} 0.0
# TYPE target_instances_count gauge
target_instances_count{resource_id="cl11231oqcpu********", resource_type="instance_group"} 1.0
...
```