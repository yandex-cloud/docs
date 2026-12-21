---
title: Просмотр логов кластера в {{ mtr-full-name }}
description: Вы можете посмотреть логи кластера {{ mtr-name }} в {{ monium-name }} за выбранный период.
alternate:
  - href: ru/managed-trino/operations/cluster-logs.md
    type: text/markdown
    title: Markdown version
---

# Просмотр логов кластера {{ TR }}

## Получить логи кластера {#get-log}

Перед просмотром убедитесь, что для кластера [настроена отправка логов](cluster-update.md#change-additional-settings) в {{ monium-name }}.

{% include [logging-roles](../../_includes/managed-trino/logging-roles.md) %}

Для просмотра списка кластеров в консоли управления нужна роль [managed-trino.viewer](../security.md#managed-trino-viewer) на каталог. Если список недоступен, запросите у администратора идентификаторы каталога и кластера. С этими идентификаторами начните с шага 3.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится кластер, и [скопируйте идентификатор каталога](../../resource-manager/operations/folder/get-id.md).
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}** и скопируйте идентификатор нужного кластера из [списка кластеров](cluster-list.md#list-clusters).
    1. Перейдите в [{{ monium-name }}]({{ link-monium }}), [откройте логи](../../monium/logs/logs-explorer.md#logs-search) и выберите период.
    1. Введите запрос, подставив идентификаторы каталога и кластера.

        ```text
        {project="folder__<идентификатор_каталога>", service="__managed-trino__", resource_id="<идентификатор_кластера>"}
        ```

    1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

Для логов, которые ранее отправлялись в {{ cloud-logging-name }}, используйте [инструкцию по доступу к историческим логам](../../logging/migration-to-monium.md).
