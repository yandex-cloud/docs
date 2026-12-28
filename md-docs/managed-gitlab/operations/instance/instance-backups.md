[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for GitLab](../../index.md) > [Пошаговые инструкции](../index.md) > Управление резервными копиями

# Работа с резервными копиями в Yandex Managed Service for GitLab

Managed Service for GitLab обеспечивает автоматическое и ручное резервное копирование [инстанса](../../concepts/index.md#instance). Вы можете восстановить инстанс или создать новый из резервной копии.

{% note warning %}

Помимо содержимого базы данных, репозиториев и вложений в резервную копию попадают секреты: SSH-ключи, токены и т. д.

{% endnote %}

Подробнее на странице [Резервные копии в Yandex Managed Service for GitLab](../../concepts/backup.md).

Вы можете выполнить следующие действия:
* [Получить список резервных копий](#list)
* [Создать резервную копию вручную](#create-backup)
* [Восстановить инстанс из резервной копии](#restore)
* [Создать новый инстанс из резервной копии](#create-instance-from-backup)
* [Скачать резервную копию и секреты по подписанным ссылкам](#download)
* [Удалить резервную копию](#delete)

## Получить список резервных копий {#list}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **Резервные копии**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды для получения списка резервных копий:

     ```bash
     yc managed-gitlab instance list-backups --help
     ```

  1. Получите список резервных копий, указав [имя или идентификатор инстанса](instance-list.md#list):

     ```bash
     yc managed-gitlab instance list-backups <имя_или_идентификатор_инстанса>
     ```

     Чтобы вывести весь список, добавьте параметр `--limit 0`.

  Подробнее о команде читайте в [справочнике CLI](../../cli-ref/instance/list-backups.md).

- API {#api}

    Воспользуйтесь методом REST API [listBackups](../../api-ref/Instance/listBackups.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/ListBackups](../../api-ref/grpc/Instance/listBackups.md).

    Передайте [идентификатор инстанса](instance-list.md#list) в параметре `instanceId` для REST API или `instance_id` для gRPC API. Список резервных копий вернется в поле `backups`.

    Чтобы получить следующую страницу, передайте в новом запросе токен из предыдущего ответа. В REST API передайте значение `nextPageToken` в параметре `pageToken`, в gRPC API — значение `next_page_token` в поле `page_token`. Пустой токен означает, что вы получили весь список.

{% endlist %}


## Создать резервную копию вручную {#create-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя нужного инстанса и выберите вкладку **Резервные копии**.
  1. Нажмите кнопку **Создать резервную копию**.

{% endlist %}

## Восстановить инстанс из резервной копии {#restore}

{% note warning %}

При восстановлении текущие данные инстанса будут перезаписаны.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **Резервные копии**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Восстановить инстанс**.
  1. В открывшемся окне нажмите **Восстановить инстанс**.

{% endlist %}

{% note tip %}

Чтобы восстановить удаленный инстанс, обратитесь в [техническую поддержку](https://center.yandex.cloud/support). Для него автоматически создается [резервная копия](../../concepts/backup.md), которая хранится в течение двух недель.

{% endnote %}

## Создать новый инстанс из резервной копии {#create-instance-from-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя инстанса, для которого создана резервная копия, и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **Резервные копии**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Создать инстанс из резервной копии**.
  1. Укажите параметры нового инстанса.
  1. В блоке **Настройки восстановления** выберите, какие настройки исходного инстанса нужно восстановить:

     * **Перенести данные из Object Storage** — подробнее на странице [Интеграция с Object Storage](../objstorage-integration.md).
     * **Перенести параметры OmniAuth** — подробнее на странице [Настройка OmniAuth](../omniauth.md).

  1. Нажмите **Создать**.

{% endlist %}


## Скачать резервную копию и секреты по подписанным ссылкам {#download}

Право скачивать резервные копии и секреты дает, например, роль [gitlab.backupDownloader](../../security/index.md#gitlab-backup-downloader).

{% note warning %}

Секреты GitLab содержат конфиденциальные данные. Не передавайте ссылки на резервную копию и секреты третьим лицам.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **Резервные копии**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Получить ссылку**.
  1. В поле **Время жизни** укажите срок действия подписанных ссылок — от одного часа до семи дней.
  1. Нажмите **Получить ссылку**.
  1. Скопируйте подписанные ссылки из полей **Резервная копия** и **Секреты GitLab**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды для получения подписанных ссылок:

     ```bash
     yc managed-gitlab instance get-backup-download-urls --help
     ```

  1. В [списке резервных копий](#list) выберите копию, создание которой успешно завершилось.
  1. Получите подписанные ссылки, указав идентификатор копии в обязательном параметре `--backup-id`:

     ```bash
     yc managed-gitlab instance get-backup-download-urls <имя_или_идентификатор_инстанса> \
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

  1. [Перейдите](https://console.yandex.cloud/link/managed-gitlab) в сервис **Managed Service for&nbsp;GitLab**.
  1. Нажмите на имя нужного инстанса и выберите вкладку ![image](../../../_assets/console-icons/archive.svg) **Резервные копии**.
  1. В строке с нужной резервной копией нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Удалить резервную копию**.
  1. В открывшемся окне нажмите **Удалить резервную копию**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Резервные копии в Yandex Managed Service for GitLab](../../concepts/backup.md)
* [Интеграция с Object Storage](../objstorage-integration.md)
* [Настройка OmniAuth](../omniauth.md)
* [Создание и активация инстанса Yandex Managed Service for GitLab](instance-create.md)