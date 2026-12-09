[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Registry](../../index.md) > [Пошаговые инструкции](../index.md) > Управление реестром > Создание реестра > Удаленный

# Создать удаленный реестр

{% note info %}

Удаленный реестр можно создать любого формата, кроме Binary и Go.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором хотите создать удаленный реестр.
    1. [Перейдите](https://console.yandex.cloud/link/cloud-registry) в сервис **Cloud Registry**.
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Реестры**.
    1. В правом верхнем углу нажмите кнопку **Создать реестр**.
    1. Выберите формат реестра.
    1. В поле **Тип реестра** выберите `Remote`.
    1. Выберите тип источника:

        * `Public` — публичный источник.

            Формат реестра | Адреса публичных источников
            --- | ---
            Maven | `Maven Central`<br/>`Gradle Plugin Portal`<br/>`Confluent`<br/>`Axiom`
            Npm | `Npm`
            Docker | `Docker Hub`<br/>`Amazon ECR Public`<br/>`Kubernetes Registry`<br/>`GitHub Container Registry`<br/>`GitLab Container Registry`<br/>`Kyverno Registry`<br/>`Microsoft Container Registry`<br/>`NVIDIA NGC Registry`<br/>`Red Hat Quay`
            Debian | `Debian`<br/>`Ubuntu`
            NuGet| `NuGet`
            PyPI | `PyPI`<br/>`PyPI Test`


            {% note info %}

            Публичный источник `Axiom` доступен по запросу. Чтобы активировать доступ к `Axiom`, [создайте](https://center.yandex.cloud/support/tickets/create) обращение в службу технической поддержки.

            {% endnote %}


        * `Custom` — [пользовательский](../../concepts/registry.md#custom-registry) источник.

            Укажите свой адрес пользовательского источника.

    1. Выберите тип авторизации:

        {% note info %}

        Авторизация доступна для пользовательских источников и публичного источника `Docker Hub`. Для публичного источника `Docker Hub` доступен только тип авторизации `Basic`.

        {% endnote %}

        * `None` — без авторизации.

        * `Basic` — авторизация по имени пользователя и паролю.

        * `Bearer` — авторизация по Bearer-токену.

    1. Если вы выбрали тип авторизации `Basic` или `Bearer`:

        1. [Создайте](../../../lockbox/operations/secret-create.md) секрет Yandex Lockbox. В поле **Ключ** укажите `value`, в поле **Значение** укажите:

            * пароль, если тип авторизации — `Basic`.
            * Bearer-токен, если тип авторизации — `Bearer`.

        1. Предоставьте [сервисному агенту](../../../iam/concepts/service-control.md#service-agent) сервиса Cloud Registry доступ к содержимому секрета, назначив ему на этот секрет [роль](../../../lockbox/security/index.md#lockbox-payloadViewer) `lockbox.payloadViewer`.

            В настоящее время такой доступ можно выдать только с помощью команды [Yandex Cloud CLI](../../../cli/quickstart.md), указав в ней идентификатор секрета Yandex Lockbox, содержащего пароль или Bearer-токен, и [идентификатор облака](../../../organization/operations/organization-get-id.md), в котором вы создаете реестр:

            ```bash
            yc lockbox secret add-access-binding \
              --id <идентификатор_секрета> \
              --role lockbox.payloadViewer \
              --agent cloud-registry:data-plane \
              --cloud-id <идентификатор_облака>
            ```

        1. В настройках реестра укажите имя пользователя (если тип авторизации — `Basic`) и идентификатор созданного секрета Yandex Lockbox.

    1. Если вы выбрали формат реестра `Docker`, в блоке **Безопасность** включите опцию:

        * **Сканировать артефакты при загрузке**, чтобы сканировать Docker-образы при загрузке в реестр.
        * **Сканировать реестр**, чтобы сканировать все Docker-образы в реестре, и укажите период сканирования.
        
        {% note warning %}
        
        Сканирование Docker-образов осуществляется с помощью [модуля управления уязвимостями (VM)](../../../security-deck/concepts/vulnerability-management.md). Его использование тарифицируется. Подробнее в [правилах тарификации Yandex Security Deck](../../../security-deck/pricing.md#prices).
        
        {% endnote %}
        
        Сканируются только Docker-образы, которые сохранены в кеше Cloud Registry.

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

    Чтобы создать удаленный реестр, выполните команду:

    ```
    yc cloud-registry registry create \
      --name <имя_реестра> \
      --description <описание_реестра> \
      --registry-kind <формат реестра> \
      --registry-type remote \
      --properties <свойства_реестра>
    ```

    Где:
    * `--name` — имя реестра.
    * `--description` — описание реестра.
    * `--registry-kind` — формат реестра. Доступные форматы: `maven`, `npm`, `docker`, `debian`, `nuget`, `pypi`.
    * `--registry-type` — [тип](../../concepts/registry.md#registry-types) реестра.
    * `--properties` — свойства реестра. Задаются строкой в формате `name1=value1,name2=value2`. Доступные свойства для удаленных реестров:

        * `source` — реестр-источник. Можно указать публичный источник или [пользовательский](../../concepts/registry.md#custom-registry). Доступные публичные источники:

            Формат реестра | Адреса публичных источников
            --- | ---
            `maven` | `@maven-central`<br/>`@gradle-plugin-portal`<br/>`@confluent`<br/>`@axiom`
            `npm` | `@npmjs`
            `docker` | `@docker-hub`<br/>`@ecr-public`<br/>`@k8s`<br/>`@ghcr`<br/>`@gitlab`<br/>`@kyverno`<br/>`@mcr`<br/>`@nvcr`<br/>`@quay`
            `debian` | `@debian`<br/>`@ubuntu`
            `nuget` | `@nuget`
            `pypi` | `@pypi`<br/>`@pypi-test`

            {% note info %}

            Публичный источник `@axiom` доступен по запросу. Чтобы активировать доступ к `@axiom`, [создайте](https://center.yandex.cloud/support/tickets/create) обращение в службу технической поддержки.

            {% endnote %}

        * `authorizationType` — тип авторизации. Доступные типы авторизации: `none`, `basic`, `bearer`. Значение по умолчанию — `none`.

            {% note info %}

            Авторизация доступна для пользовательских источников и публичного источника `@docker-hub`. Для публичного источника `@docker-hub` доступен только тип авторизации `basic`.

            {% endnote %}

            Если вы указали `authorizationType` — `basic` или `bearer`:

            1. [Создайте](../../../lockbox/operations/secret-create.md) секрет Yandex Lockbox. В параметре `key` укажите `value`, в качестве значения ключа укажите:

                * пароль, если `authorizationType` — `basic`.
                * Bearer-токен, если `authorizationType` — `bearer`.

            1. Предоставьте [сервисному агенту](../../../iam/concepts/service-control.md#service-agent) сервиса Cloud Registry доступ к содержимому секрета, назначив ему на этот секрет [роль](../../../lockbox/security/index.md#lockbox-payloadViewer) `lockbox.payloadViewer`.

                Выполните команду, указав в ней идентификатор секрета Yandex Lockbox, содержащего пароль или Bearer-токен, и [идентификатор облака](../../../organization/operations/organization-get-id.md), в котором вы создаете реестр:

                ```bash
                yc lockbox secret add-access-binding \
                  --id <идентификатор_секрета> \
                  --role lockbox.payloadViewer \
                  --agent cloud-registry:data-plane \
                  --cloud-id <идентификатор_облака>
                ```

        * `authorizationSecretId` — идентификатор секрета пользователя, в котором хранится пароль или Bearer-токен. Требуется, если `authorizationType` — `basic` или `bearer`.
        * `authorizationUsername` — имя пользователя. Требуется, если `authorizationType` — `basic`.

        * `privateEndpointIds` — идентификаторы [сервисных подключений](../../../vpc/concepts/private-endpoint.md) Yandex Virtual Private Cloud, из которых будет доступ к реестру.
          
          {% note warning %}
          
          Если параметр задан, доступ к реестру есть только из указанных сервисных подключений.
          
          {% endnote %}

    Результат:

    ```
    done (3s)
    id: cn1fsnc2dak********
    folder_id: b1gc1t4cb638********
    name: my-first-registry
    kind: DOCKER
    type: REMOTE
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

    1. Опишите в конфигурационном файле параметры удаленного реестра:

       ```hcl
       resource "yandex_cloudregistry_registry" "my-registry" {
         name        = "<имя_реестра>"
         description = "<описание_реестра>"
         folder_id   = "<идентификатор_каталога>"
         kind        = "<формат_реестра>"
         type        = "REMOTE"

         properties = {
           source                 = "<источник>"
           authorizationType      = "<тип_авторизации>"
           authorizationSecretId  = "<идентификатор_секрета>"
           authorizationUsername  = "<имя_пользователя>"
         }
       }
       ```

       Где:
       * `name` — имя реестра.
       * `description` — описание реестра. Необязательный параметр.
       * `folder_id` — идентификатор каталога, в котором создается реестр. Необязательный параметр.
       * `kind` — формат реестра. Доступные форматы: `MAVEN`, `NPM`, `DOCKER`, `DEBIAN`, `NUGET`, `PYPI`.
       * `type` — [тип](../../concepts/registry.md#registry-types) реестра.
       * `properties` — свойства реестра в формате `key:value`. Необязательный параметр. Доступные свойства для удаленных реестров:

           * `source` — реестр-источник. Можно указать публичный источник или [пользовательский](../../concepts/registry.md#custom-registry). Доступные публичные источники:

               Формат реестра | Адреса публичных источников
               --- | ---
               `MAVEN` | `@maven-central`<br/>`@gradle-plugin-portal`<br/>`@gradle-distributions`<br/>`@confluent`<br/>`@axiom`
               `NPM` | `@npmjs`
               `DOCKER` | `@docker-hub`<br/>`@ecr-public`<br/>`@k8s`<br/>`@ghcr`<br/>`@gitlab`<br/>`@kyverno`<br/>`@mcr`<br/>`@nvcr`<br/>`@quay`
               `DEBIAN` | `@debian`<br/>`@ubuntu`
               `NUGET` | `@nuget`
               `PYPI` | `@pypi`<br/>`@pypi-test`

               {% note info %}

               Публичный источник `@axiom` доступен по запросу. Чтобы активировать доступ к `@axiom`, [создайте](https://center.yandex.cloud/support/tickets/create) обращение в службу технической поддержки.

               {% endnote %}

           * `authorizationType` — тип авторизации. Доступные типы: `NONE`, `BASIC`, `BEARER`. Значение по умолчанию — `NONE`. Указывайте этот параметр явно, даже если используете значение по умолчанию.

               {% note info %}

               Авторизация доступна для пользовательских источников и публичного источника `@docker-hub`. Для публичного источника `@docker-hub` доступен только тип авторизации `BASIC`.

               {% endnote %}

               Если вы указали `authorizationType` — `BASIC` или `BEARER`:

                   1. [Создайте](../../../lockbox/operations/secret-create.md) секрет Yandex Lockbox. В параметре `key` укажите `value`, в качестве значения ключа укажите:

                       * пароль, если `authorizationType` — `BASIC`.
                       * Bearer-токен, если `authorizationType` — `BEARER`.

                   1. Предоставьте [сервисному агенту](../../../iam/concepts/service-control.md#service-agent) сервиса Cloud Registry доступ к содержимому секрета, назначив ему на этот секрет [роль](../../../lockbox/security/index.md#lockbox-payloadViewer) `lockbox.payloadViewer`.

                       В настоящее время такой доступ можно выдать только с помощью команды [Yandex Cloud CLI](../../../cli/quickstart.md), указав в ней идентификатор секрета Yandex Lockbox, содержащего пароль или Bearer-токен, и [идентификатор облака](../../../organization/operations/organization-get-id.md), в котором вы создаете реестр:

                       ```bash
                       yc lockbox secret add-access-binding \
                         --id <идентификатор_секрета> \
                         --role lockbox.payloadViewer \
                         --agent cloud-registry:data-plane \
                         --cloud-id <идентификатор_облака>
                       ```

           * `authorizationSecretId` — идентификатор секрета пользователя, в котором хранится пароль или Bearer-токен. Требуется, если `authorizationType` — `BASIC` или `BEARER`.
           * `authorizationUsername` — имя пользователя. Требуется, если `authorizationType` — `BASIC`.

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

    Чтобы создать удаленный реестр, воспользуйтесь методом REST API [create](../../api-ref/Registry/create.md) для ресурса [Registry](../../api-ref/Registry/index.md) или вызовом gRPC API [RegistryService/Create](../../api-ref/grpc/Registry/create.md).

    В поле `type` укажите `REMOTE`.

{% endlist %}