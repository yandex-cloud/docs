---
alternate:
  - href: ru/managed-gitlab/operations/instance/instance-backups.md
    type: text/markdown
    title: Markdown version
---
# Работа с резервными копиями в {{ mgl-full-name }}

{% include [mgl-backup-intro](../../../_includes/managed-gitlab/mgl-backup-intro.md) %}

Подробнее на странице [{#T}](../../concepts/backup.md).

Вы можете выполнить следующие действия:
* [{#T}](#list)
* [{#T}](#create-backup)
* [{#T}](#restore)
* [{#T}](#create-instance-from-backup)
* [{#T}](#download)
* [{#T}](#delete)

## Получить список резервных копий {#list}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **{{ ui-key.yacloud.gitlab.title_backups }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для получения списка резервных копий:

     ```bash
     {{ yc-gl }} instance list-backups --help
     ```

  1. Получите список резервных копий, указав [имя или идентификатор инстанса](./instance-list.md#list):

     ```bash
     {{ yc-gl }} instance list-backups <имя_или_идентификатор_инстанса>
     ```

     Чтобы вывести весь список, добавьте параметр `--limit 0`.

  Подробнее о команде читайте в [справочнике CLI](../../cli-ref/instance/list-backups.md).

- API {#api}

    Воспользуйтесь методом REST API [listBackups](../../api-ref/Instance/listBackups.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/ListBackups](../../api-ref/grpc/Instance/listBackups.md).

    Передайте [идентификатор инстанса](./instance-list.md#list) в параметре `instanceId` для REST API или `instance_id` для gRPC API. Список резервных копий вернется в поле `backups`.

    Чтобы получить следующую страницу, передайте в новом запросе токен из предыдущего ответа. В REST API передайте значение `nextPageToken` в параметре `pageToken`, в gRPC API — значение `next_page_token` в поле `page_token`. Пустой токен означает, что вы получили весь список.

{% endlist %}


## Создать резервную копию вручную {#create-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя нужного инстанса и выберите вкладку **{{ ui-key.yacloud.gitlab.title_backups }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.gitlab.action_create-backup }}**.

{% endlist %}

## Восстановить инстанс из резервной копии {#restore}

{% note warning %}

При восстановлении текущие данные инстанса будут перезаписаны.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **{{ ui-key.yacloud.gitlab.title_backups }}**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.gitlab.action_restore-backup }}**.
  1. В открывшемся окне нажмите **{{ ui-key.yacloud.gitlab.action_restore-backup }}**.

{% endlist %}

{% note tip %}

Чтобы восстановить удаленный инстанс, обратитесь в [техническую поддержку]({{ link-console-support }}). Для него автоматически создается [резервная копия](../../concepts/backup.md), которая хранится в течение двух недель.

{% endnote %}

## Создать новый инстанс из резервной копии {#create-instance-from-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя инстанса, для которого создана резервная копия, и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **{{ ui-key.yacloud.gitlab.title_backups }}**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.gitlab.action_create-instance-from-backup }}**.
  1. Укажите параметры нового инстанса.
  1. В блоке **{{ ui-key.yacloud.gitlab.label_restore-section }}** выберите, какие настройки исходного инстанса нужно восстановить:

     * **{{ ui-key.yacloud.gitlab.field_copy-object-storage }}** — подробнее на странице [{#T}](../objstorage-integration.md).
     * **{{ ui-key.yacloud.gitlab.field_copy-omniauth-config }}** — подробнее на странице [{#T}](../omniauth.md).

  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


## Скачать резервную копию и секреты по подписанным ссылкам {#download}

Право скачивать резервные копии и секреты дает, например, роль [gitlab.backupDownloader](../../security/index.md#gitlab-backup-downloader).

{% note warning %}

Секреты {{ GL }} содержат конфиденциальные данные. Не передавайте ссылки на резервную копию и секреты третьим лицам.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **{{ ui-key.yacloud.gitlab.title_backups }}**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.gitlab.action_get-backup-link }}**.
  1. В поле **{{ ui-key.yacloud.gitlab.components.DownloadBackupModal.label_lifetime }}** укажите срок действия подписанных ссылок — от одного часа до семи дней.
  1. Нажмите **{{ ui-key.yacloud.gitlab.components.DownloadBackupModal.button_generate }}**.
  1. Скопируйте подписанные ссылки из полей **{{ ui-key.yacloud.gitlab.components.DownloadBackupModal.label_backup-link }}** и **{{ ui-key.yacloud.gitlab.components.DownloadBackupModal.label_secrets-link }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для получения подписанных ссылок:

     ```bash
     {{ yc-gl }} instance get-backup-download-urls --help
     ```

  1. В [списке резервных копий](#list) выберите копию, создание которой успешно завершилось.
  1. Получите подписанные ссылки, указав идентификатор копии в обязательном параметре `--backup-id`:

     ```bash
     {{ yc-gl }} instance get-backup-download-urls <имя_или_идентификатор_инстанса> \
       --backup-id <идентификатор_резервной_копии>
     ```

     По умолчанию ссылки действуют один час. Чтобы изменить срок действия, добавьте необязательный параметр `--ttl` со значением от `1h` до `168h`, например `--ttl 2h`.

  Подробнее о команде читайте в [справочнике CLI](../../cli-ref/instance/get-backup-download-urls.md).

- API {#api}

    1. В [списке резервных копий](#list) найдите копию со статусом `COMPLETED` и скопируйте значение поля `id`.
    1. Воспользуйтесь методом REST API [getBackupDownloadUrls](../../api-ref/Instance/getBackupDownloadUrls.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/GetBackupDownloadUrls](../../api-ref/grpc/Instance/getBackupDownloadUrls.md).

       * В REST API передайте идентификаторы инстанса и копии в параметрах `instanceId` и `backupId`. Ссылки на архив и файл секретов вернутся в полях `backupPresignedUrl` и `secretsPresignedUrl`.
       * В gRPC API передайте идентификаторы инстанса и копии в полях `instance_id` и `backup_id`. Ссылки на архив и файл секретов вернутся в полях `backup_presigned_url` и `secrets_presigned_url`.

       По умолчанию ссылки действуют один час. В параметре `ttl` можно задать срок действия от одного часа до семи дней.

{% endlist %}

Скачайте по полученным ссылкам оба файла — архив резервной копии и файл секретов `gitlab-secrets.json`.


## Удалить резервную копию {#delete}

{% note warning %}

Удаленную резервную копию восстановить нельзя.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **{{ ui-key.yacloud.gitlab.title_backups }}**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.gitlab.action_delete-backup }}**.
  1. В открывшемся окне нажмите **{{ ui-key.yacloud.gitlab.action_delete-backup }}**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/backup.md)
* [{#T}](../objstorage-integration.md)
* [{#T}](../omniauth.md)
* [{#T}](./instance-create.md)
