[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Trino](../index.md) > [Пошаговые инструкции](index.md) > Логи и мониторинг > Просмотр логов кластера

# Просмотр логов кластера Trino

## Получить логи кластера {#get-log}

Перед просмотром убедитесь, что для кластера [настроена отправка логов](cluster-update.md#change-additional-settings) в Monium.

{% note info %}

Чтобы пользователь мог читать логи кластера в Monium, [назначьте](../../iam/operations/roles/grant.md) ему роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог, в котором находится кластер.

{% endnote %}

Для просмотра списка кластеров в консоли управления нужна роль [managed-trino.viewer](../security.md#managed-trino-viewer) на каталог. Если список недоступен, запросите у администратора идентификаторы каталога и кластера. С этими идентификаторами начните с шага 3.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится кластер, и [скопируйте идентификатор каталога](../../resource-manager/operations/folder/get-id.md).
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino** и скопируйте идентификатор нужного кластера из [списка кластеров](cluster-list.md#list-clusters).
    1. Перейдите в [Monium](https://monium.yandex.cloud), [откройте логи](../../monium/logs/logs-explorer.md#logs-search) и выберите период.
    1. Введите запрос, подставив идентификаторы каталога и кластера.

        ```text
        {project="folder__<идентификатор_каталога>", service="__managed-trino__", resource_id="<идентификатор_кластера>"}
        ```

    1. Нажмите **Выполнить запрос**.

{% endlist %}

Для логов, которые ранее отправлялись в Cloud Logging, используйте [инструкцию по доступу к историческим логам](../../logging/migration-to-monium.md).