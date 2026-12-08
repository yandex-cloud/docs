---
title: Справочник {{ TF }} для {{ msp-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ msp-name }}.
alternate:
  - href: ru/managed-spark/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ msp-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ msp-full-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_spark_cluster]({{ tf-provider-msp }}) | Кластер |
| [yandex_spark_cluster_change_freeze]({{ tf-provider-resources-link }}/spark_cluster_change_freeze) | [Мораторий на обслуживание](./concepts/maintenance.md#freeze-maintenances) |
| [yandex_spark_cluster_iam_binding]({{ tf-provider-resources-link }}/spark_cluster_iam_binding) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |
