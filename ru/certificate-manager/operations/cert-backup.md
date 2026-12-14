---
title: Резервное копирование TLS-сертификатов
description: Чтобы сделать резервное копирование и сохранить TLS-сертификат, получите идентификатор сертификата и содержимое сертификата, затем поместите полученные файлы в надежное долговременное хранилище. Повторите процедуру для каждого сертификата, резервную копию которого необходимо создать. Чтобы восстановить TLS-сертификат, выполните действия из статьи.
alternate:
  - href: ru/certificate-manager/operations/cert-backup.md
    type: text/markdown
    title: Markdown version
---

# Резервное копирование сертификатов


## Сохранить сертификат {#backup}

Для резервной копии сохраните цепочку сертификатов и приватный ключ. Для получения содержимого нужна [роль](../security/index.md#certificate-manager-certificates-downloader) `certificate-manager.certificates.downloader` на сертификат или каталог либо роль, которая включает эти разрешения.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. В строке с нужным сертификатом нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_export }}**.

     Экспорт доступен для сертификатов в статусе `Issued`.

  1. Выберите `{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_no_private_key }}` и нажмите **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_download }}**. Скачанный файл `certificate.pem` содержит сертификат и его цепочку. Переименуйте файл в `certificate-chain.pem`.
  1. Снова откройте экспорт этого сертификата, выберите `{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_private_key_only }}` и нажмите **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_download }}**. Сохраните скачанный файл как `private-key.pem`.
  1. Поместите оба файла в надежное долговременное хранилище, в отдельную папку для этого сертификата. Ограничьте доступ к файлу приватного ключа.
  1. Повторите процедуру для каждого сертификата, резервную копию которого необходимо создать.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для получения списка сертификатов:

     ```bash
     yc cm certificate list --help
     ```

  1. Получите список сертификатов и скопируйте идентификатор нужного сертификата:

     ```bash
     yc cm certificate list
     ```

  1. Посмотрите описание команды для получения содержимого сертификата:

     ```bash
     yc cm certificate content --help
     ```

  1. Сохраните цепочку сертификатов и приватный ключ в файлы:

     ```bash
     yc cm certificate content \
       --id <идентификатор_сертификата> \
       --chain certificate-chain.pem \
       --key private-key.pem
     ```

     Где:

     * `--id` — идентификатор сертификата. Вместо него можно указать имя в параметре `--name`.
     * `--chain` — файл для сохранения цепочки сертификатов в формате PEM. Необязательный параметр команды, необходимый для сохранения цепочки в файл.
     * `--key` — файл для сохранения приватного ключа в формате PEM. Необязательный параметр команды, необходимый для сохранения ключа в файл.

  1. Поместите оба файла в надежное долговременное хранилище, в отдельную папку для этого сертификата. Ограничьте доступ к файлу приватного ключа.
  1. Повторите процедуру для каждого сертификата, резервную копию которого необходимо создать.

- API {#api}

    1. Получите идентификатор сертификата с помощью метода REST API [list](../api-ref/Certificate/list.md) для ресурса [Certificate](../api-ref/Certificate/index.md) или вызова gRPC API [CertificateService/List](../api-ref/grpc/Certificate/list.md). Укажите идентификатор каталога в поле `folderId` для REST API или `folder_id` для gRPC API.
    1. Получите содержимое сертификата с помощью метода REST API [get](../api-ref/CertificateContent/get.md) для ресурса [CertificateContent](../api-ref/CertificateContent/index.md) или вызова gRPC API [CertificateContentService/Get](../api-ref/grpc/CertificateContent/get.md). Передайте идентификатор сертификата в поле `certificateId` для REST API или `certificate_id` для gRPC API.
    1. Сохраните полученные данные в формате PEM, сохраняя переводы строк:

       * Последовательно запишите элементы массива `certificateChain` в файл `certificate-chain.pem`.
       * Запишите значение `privateKey` в файл `private-key.pem`.

       В gRPC API эти поля называются `certificate_chain` и `private_key`.

    1. Поместите оба файла в надежное долговременное хранилище, в отдельную папку для этого сертификата. Ограничьте доступ к файлу приватного ключа.
    1. Повторите процедуру для каждого сертификата, резервную копию которого необходимо создать.

{% endlist %}


## Восстановить сертификат {#restore}

{% note info %}

Нельзя восстановить сертификат с истекшим сроком действия.

{% endnote %}

Восстановите сертификат из файлов с цепочкой сертификатов и приватным ключом:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Подготовьте файлы из резервной копии. Откройте `certificate-chain.pem` в текстовом редакторе и сохраните первый блок от `-----BEGIN CERTIFICATE-----` до `-----END CERTIFICATE-----` включительно в отдельный файл сертификата. Остальные блоки, если они есть, сохраните в файл цепочки промежуточных сертификатов.
  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет восстановлен сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.certificate-manager.button_empty-action }}**.
  1. В открывшемся меню выберите **{{ ui-key.yacloud.certificate-manager.action_import }}**.
  1. В открывшемся окне в поле **{{ ui-key.yacloud.certificate-manager.metadata.field_name }}** введите имя сертификата.
  1. (Опционально) Добавьте описание сертификата.
  1. (Опционально) Включите опцию защиты от удаления.
  1. (Опционально) Добавьте метки.
  1. В поле **{{ ui-key.yacloud.certificate-manager.import.field_certificate }}** нажмите кнопку **{{ ui-key.yacloud.certificate-manager.import.button_add-certificate }}**:

     1. Выберите способ добавления `{{ ui-key.yacloud.component.file-content-dialog.value_upload }}`.
     1. Нажмите кнопку **Прикрепить файл** и укажите подготовленный файл сертификата.
     1. Нажмите кнопку **{{ ui-key.yacloud.component.file-content-dialog.button_submit }}**.

  1. Если в резервной копии есть промежуточные сертификаты, в поле **{{ ui-key.yacloud.certificate-manager.import.field_chain }}** нажмите кнопку **{{ ui-key.yacloud.certificate-manager.import.button_add-chain }}**:

     1. Выберите способ добавления `{{ ui-key.yacloud.component.file-content-dialog.value_upload }}`.
     1. Нажмите кнопку **Прикрепить файл** и укажите подготовленный файл цепочки промежуточных сертификатов.
     1. Нажмите кнопку **{{ ui-key.yacloud.component.file-content-dialog.button_submit }}**.

  1. В поле **{{ ui-key.yacloud.certificate-manager.import.field_privateKey }}** нажмите кнопку **{{ ui-key.yacloud.certificate-manager.import.button_add-privateKey }}**:

     1. Выберите способ добавления `{{ ui-key.yacloud.component.file-content-dialog.value_upload }}`.
     1. Нажмите кнопку **Прикрепить файл** и укажите файл `private-key.pem` из резервной копии.
     1. Нажмите кнопку **{{ ui-key.yacloud.component.file-content-dialog.button_submit }}**.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.
  1. Повторите процедуру для каждого сертификата, который необходимо восстановить.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для импорта сертификата:

     ```bash
     yc cm certificate create --help
     ```

  1. Подготовьте файлы `certificate-chain.pem` и `private-key.pem` из резервной копии.
  1. Импортируйте сертификат:

     ```bash
     yc cm certificate create \
       --name <имя_сертификата> \
       --chain <путь_к_файлу_цепочки_сертификатов> \
       --key <путь_к_файлу_приватного_ключа>
     ```

     Где:

     * `--name` — имя восстановленного сертификата. Необязательный параметр.
     * `--chain` — путь к файлу `certificate-chain.pem`. Обязательный параметр.
     * `--key` — путь к файлу `private-key.pem`. Обязательный параметр.

  1. Повторите процедуру для каждого сертификата, который необходимо восстановить.

- API {#api}

    1. Подготовьте содержимое файлов с цепочкой сертификатов и приватным ключом из резервной копии.
    1. Импортируйте сертификат с помощью метода REST API [create](../api-ref/Certificate/create.md) для ресурса [Certificate](../api-ref/Certificate/index.md) или вызова gRPC API [CertificateService/Create](../api-ref/grpc/Certificate/create.md). Для REST API укажите:

       * `folderId` — идентификатор каталога, в котором будет восстановлен сертификат.
       * `name` — имя восстановленного сертификата.
       * `certificate` — первый сертификат из сохраненной цепочки в формате PEM.
       * `chain` — остальные сертификаты цепочки в формате PEM, если они есть.
       * `privateKey` — приватный ключ в формате PEM.

       В gRPC API идентификатор каталога и приватный ключ передаются в полях `folder_id` и `private_key`.

    1. Повторите процедуру для каждого сертификата, который необходимо восстановить.

{% endlist %}

Восстановленный сертификат получит новый идентификатор. Подключите его к ресурсам, которые использовали прежний сертификат.

[Управляемый сертификат](../concepts/managed-certificate.md) после восстановления станет [пользовательским](../concepts/imported-certificate.md). Для [обновления](import/cert-update.md) такого сертификата загружайте новую версию самостоятельно.


#### Полезные ссылки {#see-also}

[{#T}](import/cert-create.md)
