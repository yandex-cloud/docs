---
title: Справочник {{ TF }} для {{ mspqr-full-name }}
description: На этой странице приведен справочник ресурсов провайдера {{ TF }}, которые поддерживаются для сервиса {{ mspqr-name }}.
alternate:
  - href: ru/managed-spqr/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mspqr-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mspqr-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}**                                                                                        | **Ресурс {{ yandex-cloud }}**                        |
|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| [yandex_mdb_sharded_postgresql_cluster]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_cluster)   | [Кластер {{ SPQR }}](./operations/cluster-create.md) |
| [yandex_mdb_sharded_postgresql_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_sharded_postgresql_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_cluster_change_freeze) | Настройка моратория на обслуживание |
| [yandex_mdb_sharded_postgresql_database]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_database) | [База данных {{ SPQR }}](operations/connect.md)      |
| [yandex_mdb_sharded_postgresql_shard]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_shard)       | [Шард {{ SPQR }}](./concepts/index.md#shard)         |
| [yandex_mdb_sharded_postgresql_user]({{ tf-provider-resources-link }}/mdb_sharded_postgresql_user)         | Пользователь {{ SPQR }}                              |

