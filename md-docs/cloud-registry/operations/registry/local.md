[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Registry](../../index.md) > [Пошаговые инструкции](../index.md) > Управление реестром > Создание реестра > Локальный

# Создать локальный реестр

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором хотите создать локальный реестр.
    1. [Перейдите](https://console.yandex.cloud/link/cloud-registry) в сервис **Cloud Registry**.
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Реестры**.
    1. В правом верхнем углу нажмите кнопку **Создать реестр**.
    1. Выберите формат реестра.
    1. В поле **Тип реестра** выберите `Local`.
    1. Если вы выбрали формат реестра:

        * `Docker`:

            1. Укажите политику неизменяемости артефактов:

                * `Disabled` — не использовать политику.
                * `Simple` — запретить перезаписывать артефакты.
                * `Full` — запретить перезаписывать артефакты, даже если артефакт удален.

            1. В блоке **Безопасность** включите опцию:

                * **Сканировать артефакты при загрузке**, чтобы сканировать Docker-образы при загрузке в реестр.
                * **Сканировать реестр**, чтобы сканировать все Docker-образы в реестре, и укажите период сканирования.
                
                {% note warning %}
                
                Сканирование Docker-образов осуществляется с помощью [модуля управления уязвимостями (VM)](../../../security-deck/concepts/vulnerability-management.md). Его использование тарифицируется. Подробнее в [правилах тарификации Yandex Security Deck](../../../security-deck/pricing.md#prices).
                
                {% endnote %}

        * `Maven`, укажите политику версий:

            * `Mixed` — сочетание политик `Release` и `Snapshot` для гибкости.
            * `Release` — стабильные версии.
            * `Snapshot` — разработка с частыми обновлениями.

        * `Debian`, при необходимости настройте подпись метаданных реестра:

            Включите опцию **Подпись реестра** и укажите секрет [Yandex Lockbox](../../../lockbox/index.md), содержащий GPG-ключ для подписи. Подробнее о подготовке GPG-ключа и создании секрета в разделе [Подготовка GPG-ключа](../debian/installation.md#prepare-gpg-key).

    1. (Опционально) Укажите идентификаторы [сервисных подключений](../../../vpc/concepts/private-endpoint.md) Yandex Virtual Private Cloud, из которых будет доступ к реестру.
       
       {% note warning %}
       
       Если параметр задан, доступ к реестру есть только из указанных сервисных подключений.
       
       {% endnote %}

    1. В блоке **Информация о реестре**:
       
       1. Введите имя реестра. Имя не должно содержать пробелы и специальные символы.
       1. (Опционально) Введите описание реестра.
       1. (Опционально) Укажите [паттерны фильтрации](../../concepts/filtering-patterns.md).
       1. (Опционально) Добавьте метки реестра в формате `ключ: значение`.

    1. Нажмите **Создать**.

- CLI {#cli}

    Чтобы создать локальный реестр, выполните команду:

    ```bash
    yc cloud-registry registry create \
      --name <имя_реестра> \
      --description <описание_реестра> \
      --registry-kind <формат_реестра> \
      --registry-type local \
      --properties <свойства_реестра>
    ```

    Где:
    * `--name` — имя реестра.
    * `--description` — описание реестра.
    * `--registry-kind` — формат реестра. Доступные форматы: `maven`, `npm`, `docker`, `debian`, `nuget`, `pypi`, `binary`, `go`.
    * `--registry-type` — [тип](../../concepts/registry.md#registry-types) реестра.
    * `--properties` — свойства реестра. Задаются строкой в формате `name1=value1,name2=value2`. Доступные свойства для локальных реестров:

        * `immutable-artifacts-policy` — политика неизменяемости артефактов. Поддерживается только для формата реестра `docker`. Доступные политики:

            * `disabled` — не использовать политику.
            * `simple` — запретить перезаписывать артефакты.
            * `full` — запретить перезаписывать артефакты, даже если артефакт удален.

            Значение по умолчанию — `disabled`.

        * `version-policy` — политика версий. Поддерживается только для формата реестра `maven`. Доступные политики:

            * `mixed` — сочетание политик `release` и `snapshot` для гибкости.
            * `release` — стабильные версии.
            * `snapshot` — разработка с частыми обновлениями.

            Значение по умолчанию — `mixed`.

        * `signingGpgKeySecretId` — идентификатор секрета Yandex Lockbox, содержащего GPG-ключ для подписи метаданных. Поддерживается только для формата реестра `debian`. Подробнее о подготовке GPG-ключа и создании секрета в разделе [Подготовка GPG-ключа](../debian/installation.md#prepare-gpg-key).

        * `privateEndpointIds` — идентификаторы [сервисных подключений](../../../vpc/concepts/private-endpoint.md) Yandex Virtual Private Cloud, из которых будет доступ к реестру.
          
          {% note warning %}
          
          Если параметр задан, доступ к реестру есть только из указанных сервисных подключений.
          
          {% endnote %}

    Результат:

    ```text
    done (3s)
    id: cn1fsnc2dak********
    folder_id: b1gc1t4cb638********
    name: my-first-registry
    kind: DOCKER
    type: LOCAL
    status: ACTIVE
    description: docker
    created_at: "2024-11-30T16:11:12.901356Z"
    modified_at: "2024-11-30T16:11:16.243323Z"
    ```

- Terraform {#tf}

    [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
    
    Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
    
    Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

    Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
    
    
    Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

    1. Опишите в конфигурационном файле параметры локального реестра:

       ```hcl
       resource "yandex_cloudregistry_registry" "my-registry" {
         name        = "<имя_реестра>"
         description = "<описание_реестра>"
         folder_id   = "<идентификатор_каталога>"
         kind        = "<формат_реестра>"
         type        = "LOCAL"

         properties = {
           "<ключ_свойства>" = "<значение_свойства>"
         }
       }
       ```

       Где:
       * `name` — имя реестра.
       * `description` — описание реестра. Необязательный параметр.
       * `folder_id` — идентификатор каталога, в котором создается реестр. Необязательный параметр.
       * `kind` — формат реестра. Доступные форматы: `MAVEN`, `NPM`, `DOCKER`, `DEBIAN`, `NUGET`, `PYPI`, `BINARY`, `GO`.
       * `type` — [тип](../../concepts/registry.md#registry-types) реестра.
       * `properties` — свойства реестра. Необязательный параметр. Доступные свойства для локальных реестров:

           * `immutableArtifactsPolicy` — политика неизменяемости артефактов. Поддерживается только для формата реестра `DOCKER`. Доступные политики: `DISABLED`, `SIMPLE`, `FULL`. Значение по умолчанию — `DISABLED`. Если вы хотите использовать значение по умолчанию, не указывайте этот параметр в конфигурации: задавайте `immutableArtifactsPolicy` явно только для значений `SIMPLE` или `FULL`.
           * `versionPolicy` — политика версий. Поддерживается только для формата реестра `MAVEN`. Доступные политики: `MIXED`, `RELEASE`, `SNAPSHOT`. Значение по умолчанию — `MIXED`.
           * `signingGpgKeySecretId` — идентификатор секрета Yandex Lockbox, содержащего GPG-ключ для подписи метаданных. Поддерживается только для формата реестра `DEBIAN`. Подробнее о подготовке GPG-ключа и создании секрета в разделе [Подготовка GPG-ключа](../debian/installation.md#prepare-gpg-key).

           * `privateEndpointIds` — идентификаторы [сервисных подключений](../../../vpc/concepts/private-endpoint.md) Yandex Virtual Private Cloud, из которых будет доступ к реестру.
             
             {% note warning %}
             
             Если параметр задан, доступ к реестру есть только из указанных сервисных подключений.
             
             {% endnote %}

       Более подробная информация о параметрах ресурса `yandex_cloudregistry_registry` в [документации провайдера](../../../terraform/resources/cloudregistry_registry.md).

    1. Создайте реестр:

       1. В терминале перейдите в директорию с конфигурационным файлом.
       1. Проверьте корректность конфигурации с помощью команды:
       
          ```bash
          terraform validate
          ```
       
          Если конфигурация является корректной, появится сообщение:
       
          ```bash
          Success! The configuration is valid.
          ```
       
       1. Выполните команду:
       
          ```bash
          terraform plan
          ```
       
          В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
       1. Примените изменения конфигурации:
       
          ```bash
          terraform apply
          ```
       
       1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

- API {#api}

    Чтобы создать локальный реестр, воспользуйтесь методом REST API [create](../../api-ref/Registry/create.md) для ресурса [Registry](../../api-ref/Registry/index.md) или вызовом gRPC API [RegistryService/Create](../../api-ref/grpc/Registry/create.md).

    В поле `type` укажите `LOCAL`.

{% endlist %}