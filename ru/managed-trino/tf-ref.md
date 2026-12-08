---
title: Справочник {{ TF }} для {{ mtr-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ mtr-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ mtr-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_trino_cluster]({{ tf-provider-resources-link }}/trino_cluster) | Кластер |
| [yandex_trino_cluster_change_freeze]({{ tf-provider-resources-link }}/trino_cluster_change_freeze) | [Мораторий на обслуживание](./concepts/maintenance.md#freeze-maintenances) |
| [yandex_trino_cluster_iam_binding]({{ tf-provider-resources-link }}/trino_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
| [yandex_trino_catalog]({{ tf-provider-resources-link }}/trino_catalog) | Каталог |
| [yandex_trino_access_control]({{ tf-provider-resources-link }}/trino_access_control) | Настройка правил доступа к объектам |

## Источники данных {#data-sources}

Для {{ mtr-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_trino_cluster]({{ tf-provider-datasources-link }}/trino_cluster) | Информация о [кластере {{ TR }}](./concepts/index.md#cluster-architecture) |
| [yandex_trino_catalog]({{ tf-provider-datasources-link }}/trino_catalog) | Информация о [каталоге {{ TR }}](./concepts/index.md#catalog) |
| [yandex_trino_access_control]({{ tf-provider-datasources-link }}/trino_access_control) | Информация о [правилах доступа к объектам в {{ TR }}](./concepts/access-control.md) |
