---
title: Справочник {{ TF }} для {{ mmy-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mmy-name }}.
alternate:
  - href: ru/managed-mysql/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mmy-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mmy-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_mdb_mysql_cluster]({{ tf-provider-resources-link }}/mdb_mysql_cluster) | [Кластер](concepts/index.md) |
| [yandex_mdb_mysql_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_mysql_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_mysql_database]({{ tf-provider-resources-link }}/mdb_mysql_database) | База данных |
| [yandex_mdb_mysql_user]({{ tf-provider-resources-link }}/mdb_mysql_user) | Пользователь базы данных |
| [yandex_mdb_mysql_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_mysql_cluster_change_freeze) | [Мораторий на обслуживание](concepts/maintenance.md#freeze-maintenances) |

## Источники данных {#data-sources}

Для {{ mmy-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_mdb_mysql_cluster]({{ tf-provider-datasources-link }}/mdb_mysql_cluster) | Информация о [кластере](./concepts/index.md) |
| [yandex_mdb_mysql_database]({{ tf-provider-datasources-link }}/mdb_mysql_database) | Информация о базе данных |
| [yandex_mdb_mysql_user]({{ tf-provider-datasources-link }}/mdb_mysql_user) | Информация о пользователе базы данных |
