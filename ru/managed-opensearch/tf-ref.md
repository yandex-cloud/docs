---
title: Справочник {{ TF }} для {{ mos-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mos-name }}.
alternate:
  - href: ru/managed-opensearch/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mos-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mos-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_mdb_opensearch_cluster]({{ tf-provider-resources-link }}/mdb_opensearch_cluster) | [Кластер](./concepts/index.md) |
| [yandex_mdb_opensearch_cluster_iam_binding]({{ tf-provider-resources-link }}/mdb_opensearch_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_mdb_opensearch_cluster_change_freeze]({{ tf-provider-resources-link }}/mdb_opensearch_cluster_change_freeze) | Настройка моратория на обслуживание |

## Источники данных {#data-sources}

Для {{ mos-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_mdb_opensearch_cluster]({{ tf-provider-datasources-link }}/mdb_opensearch_cluster) | Информация о [кластере](./concepts/index.md) |
