---
title: Справочник {{ TF }} для {{ mpg-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mpg-name }}.
alternate:
  - href: ru/managed-postgresql/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mpg-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mpg-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_mdb_postgresql_cluster]({{ tf-provider-resources-link }}/mdb_postgresql_cluster) | [Кластер {{ PG }}](./concepts/index.md) |
| [yandex_mdb_postgresql_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_postgresql_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_postgresql_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_postgresql_cluster_change_freeze) | Настройка моратория на обслуживание |
| [yandex_mdb_postgresql_database]({{ tf-provider-resources-link }}/mdb_postgresql_database) | База данных {{ PG }} |
| [yandex_mdb_postgresql_user]({{ tf-provider-resources-link }}/mdb_postgresql_user) | Пользователь {{ PG }} |
| [yandex_mdb_postgresql_backup_retention_policy]({{ tf-provider-resources-link }}/mdb_postgresql_backup_retention_policy) | Политика резервного копирования |

## Источники данных {#data-sources}

Для {{ mpg-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_mdb_postgresql_cluster]({{ tf-provider-datasources-link }}/mdb_postgresql_cluster) | Информация о [кластере {{ PG }}](./concepts/index.md) |
| [yandex_mdb_postgresql_database]({{ tf-provider-datasources-link }}/mdb_postgresql_database) | Информация о базе данных {{ PG }} |
| [yandex_mdb_postgresql_user]({{ tf-provider-datasources-link }}/mdb_postgresql_user) | Информация о пользователе {{ PG }} |
| [yandex_mdb_postgresql_backup_retention_policy]({{ tf-provider-datasources-link }}/mdb_postgresql_backup_retention_policy) | Информация о политике резервного копирования |
