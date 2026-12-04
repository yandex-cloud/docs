---
title: Справочник {{ TF }} для {{ mch-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mch-name }}.
alternate:
  - href: ru/managed-clickhouse/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mch-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mch-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_mdb_clickhouse_cluster]({{ tf-provider-resources-link }}/mdb_clickhouse_cluster) | [Кластер](concepts/index.md) |
| [yandex_mdb_clickhouse_cluster_v2]({{ tf-provider-resources-link }}/mdb_clickhouse_cluster_v2) | Кластер |
| [yandex_mdb_clickhouse_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_clickhouse_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_clickhouse_database]({{ tf-provider-resources-link }}/mdb_clickhouse_database) | База данных |
| [yandex_mdb_clickhouse_user]({{ tf-provider-resources-link }}/mdb_clickhouse_user) | Пользователь {{ mch-name }} |
| [yandex_mdb_clickhouse_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_clickhouse_cluster_change_freeze) | [Мораторий на обслуживание](concepts/maintenance.md#freeze-maintenances) |

## Источники данных {#data-sources}

Для {{ mch-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_mdb_clickhouse_cluster]({{ tf-provider-datasources-link }}/mdb_clickhouse_cluster) | Информация о [кластере](concepts/index.md) |
| [yandex_mdb_clickhouse_cluster_v2]({{ tf-provider-datasources-link }}/mdb_clickhouse_cluster_v2) | Информация о кластере |
| [yandex_mdb_clickhouse_database]({{ tf-provider-datasources-link }}/mdb_clickhouse_database) | Информация о базе данных |
| [yandex_mdb_clickhouse_user]({{ tf-provider-datasources-link }}/mdb_clickhouse_user) | Информация о пользователе {{ mch-name }} |

{% include [clickhouse-disclaimer](../_includes/clickhouse-disclaimer.md) %}
