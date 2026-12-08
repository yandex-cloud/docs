---
title: Справочник {{ TF }} для {{ metastore-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для {{ metastore-name }} в сервисе {{ metadata-hub-full-name }}.
alternate:
  - href: ru/metadata-hub/metastore-tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ metastore-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ metastore-name }} поддерживается следующий ресурс провайдера {{ TF }}:

| **Ресурс {{ TF }}**                                                            | **Ресурс {{ yandex-cloud }}**                           |
|--------------------------------------------------------------------------------|---------------------------------------------------------|
| [yandex_metastore_cluster]({{ tf-provider-resources-link }}/metastore_cluster) | [Кластер {{ metastore-name }}](./concepts/metastore.md) |
| [yandex_metastore_cluster_change_freeze]({{ tf-provider-resources-link }}/metastore_cluster_change_freeze) | [Мораторий на обслуживание](./concepts/metastore-maintenance.md#freeze-maintenances) |
| [yandex_metastore_cluster_iam_binding]({{ tf-provider-resources-link }}/metastore_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |

## Источники данных {#data-sources}

Для {{ metastore-name }} поддерживается следующий источник данных провайдера {{ TF }}:

| **Источник данных {{ TF }}**                                                     | **Описание**                                                          |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [yandex_metastore_cluster]({{ tf-provider-datasources-link }}/metastore_cluster) | Информация о [кластере {{ metastore-name }}](./concepts/metastore.md) |
