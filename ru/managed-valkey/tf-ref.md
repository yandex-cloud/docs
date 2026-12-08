---
title: Справочник {{ TF }} для {{ mrd-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mrd-name }}.
alternate:
  - href: ru/managed-valkey/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mrd-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mrd-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_mdb_redis_cluster_v2]({{ tf-provider-resources-link }}/mdb_redis_cluster_v2) | [Кластер](./concepts/index.md) |
| [yandex_mdb_redis_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_redis_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_redis_user]({{ tf-provider-resources-link }}/mdb_redis_user) | Пользователь {{ VLK }} |
| [yandex_mdb_redis_backup_retention_policy]({{ tf-provider-resources-link }}/mdb_redis_backup_retention_policy) | Политика резервного копирования |

## Источники данных {#data-sources}

Для {{ mrd-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_mdb_redis_cluster_v2]({{ tf-provider-datasources-link }}/mdb_redis_cluster_v2) | Информация о [кластере](./concepts/index.md) |
| [yandex_mdb_redis_user]({{ tf-provider-datasources-link }}/mdb_redis_user) | Информация о пользователе {{ VLK }} |
| [yandex_mdb_redis_backup_retention_policy]({{ tf-provider-datasources-link }}/mdb_redis_backup_retention_policy) | Информация о политике резервного копирования |
| [yandex_mdb_redis_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_redis_cluster_change_freeze) | [Настройка моратория на обслуживание](concepts/maintenance.md#freeze-maintenances) |
