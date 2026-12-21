---
title: Получение правил доступа в {{ mtr-full-name }}
description: Вы можете узнать, какие правила доступа назначены для кластера {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/access-control-get.md
    type: text/markdown
    title: Markdown version
---

# Получение правил доступа в {{ mtr-name }}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.common.overview }}**.

     Правила доступа описаны в блоке **{{ ui-key.yacloud.trino.ClusterView.RBACView.label_rbac-settings_o2F64 }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы узнать, какие правила доступа назначены для кластера {{ mtr-name }}, выполните команду:

  ```bash
  {{ yc-mdb-tr }} cluster get-access-control <имя_или_идентификатор_кластера>
  ```

  Идентификатор и имя кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- REST API {#api}

  Чтобы узнать, какие правила доступа назначены для кластера {{ mtr-name }}, [получите детальную информацию](cluster-list.md#get-cluster) об этом кластере. Правила доступа описаны в поле `trino.accessControl`.

- gRPC API {#grpc-api}

  Чтобы узнать, какие правила доступа назначены для кластера {{ mtr-name }}, [получите детальную информацию](cluster-list.md#get-cluster) об этом кластере. Правила доступа описаны в поле `trino.access_control`.

{% endlist %}
