---
title: Как управлять заданиями PySpark в {{ msp-full-name }}
description: Из статьи вы узнаете, как управлять заданиями PySpark в {{ msp-full-name }}.
alternate:
  - href: ru/managed-spark/operations/jobs-pyspark.md
    type: text/markdown
    title: Markdown version
---

# Управление заданиями PySpark

## Создать задание {#create}

{% note warning %}

Задание будет запущено автоматически после его создания.

{% endnote %}

{% include [job-sa-role](../../_includes/managed-spark/job-sa-role.md) %}

Чтобы создать задание:

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-spark) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-spark }}**.
    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.cluster.switch_jobs }}**.
    1. Нажмите **{{ ui-key.yacloud.spark.jobs.create_action }}**.
    1. Укажите имя задания.
    1. (Опционально) В поле **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** выберите существующий [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) или [создайте новый](../../iam/operations/sa/create.md).

        Задание будет использовать права выбранного аккаунта для доступа к облачным ресурсам. Если аккаунт не выбран, используется сервисный аккаунт кластера.

    1. Выберите окружение, в котором будет выполнено задание. Доступные варианты:
       * **{{ ui-key.yacloud.spark.EnvironmentSelect.field_environment_cluster_sP4vs }}** — используется окружение, указанное в параметрах кластера.
       * **{{ ui-key.yacloud.spark.EnvironmentSelect.base_environments_fq7iF }}** — одно из нескольких базовых окружений с предустановленными версиями {{ SPRK }} и Python.
       * **{{ ui-key.yacloud.spark.EnvironmentSelect.user_environments_fwNXU }}** — одно из [созданных пользовательских окружений](environment-create.md).
    1. В поле **{{ ui-key.yacloud.dataproc.jobs.field_job-type }}** выберите `{{ ui-key.yacloud.dataproc.jobs.field_pyspark-job-type }}`.
    1. В поле **{{ ui-key.yacloud.dataproc.jobs.field_main-python-file }}** укажите путь к основному PY-файлу приложения в формате:

        {% include [jar-file-path-requirements](../../_includes/managed-spark/jar-file-path-requirements.md) %}

    1. (Опционально) Укажите пути к PY-файлам, если они используются.
    1. Укажите аргументы задания.

       {% include [job-properties-requirements](../../_includes/managed-spark/job-properties-requirements.md) %}

    1. (Опционально) Укажите пути к JAR-файлам, если они используются.
    1. (Опционально) Задайте продвинутые настройки:

        * Укажите пути к необходимым файлам и архивам.
        * В поле **{{ ui-key.yacloud.dataproc.jobs.field_properties }}** укажите [свойства {{ SPRK }}](../concepts/spark-properties.md) в виде пар «ключ-значение».
        * Укажите координаты используемых и исключаемых Maven-пакетов, а также URL дополнительных репозиториев для поиска пакетов.

    1. Нажмите **{{ ui-key.yacloud.dataproc.jobs.button_create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы создать задание PySpark:

    1. Посмотрите описание команды CLI для создания задания:

        ```bash
        {{ yc-mdb-sp }} job create-pyspark --help
        ```
    
    1. Создайте задание, выполнив команду:

        ```bash
        {{ yc-mdb-sp }} job create-pyspark \
          --cluster-id <идентификатор_кластера> \
          --name <имя_задания> \
          --main-python-file-uri <путь_к_основному_PY-файлу> \
          --python-file-uris <список_путей_к_PY-файлам> \
          --jar-file-uris <список_путей_к_JAR-файлам> \
          --file-uris <список_путей_к_файлам> \
          --archive-uris <список_путей_к_архивам> \
          --packages <список_Maven-координат_пакетов> \
          --repositories <список_URL_репозиториев_для_поиска_пакетов> \
          --exclude-packages <список_Maven-координат_исключаемых_пакетов> \
          --properties <список_свойств_Apache_Spark™> \
          --args <список_аргументов> 
        ```

        Где:

        * `--cluster-id` — идентификатор кластера.

          Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

        * (Опционально) `--name` — имя задания.
        * `--main-python-file-uri` — путь к основному PY-файлу приложения.
        * `--python-file-uris` — список путей к используемым PY-файлам.
        * `--jar-file-uris` — список путей к используемым JAR-файлам.
        * `--file-uris` — список путей к используемым файлам.
        * `--archive-uris` — список путей к используемым архивам.
        * `--packages` — список Maven-координат пакетов в формате `groupId:artifactId:version`.
        * `--repositories` — список URL дополнительных репозиториев для поиска пакетов.
        * `--exclude-packages` — список Maven-координат пакетов, которые нужно исключить, в формате `groupId:artifactId`.
        * `--properties` — список [свойств {{ SPRK }}](../concepts/spark-properties.md) в формате `ключ=значение`.
        * `--args` — список аргументов приложения.

        Доступные форматы файлов:
          
          {% include [jar-file-path-requirements](../../_includes/managed-spark/jar-file-path-requirements.md) %}

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

       {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом [JobService/Create](../api-ref/grpc/Job/create.md) и выполните запрос, например, с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/spark/v1/job_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                   "cluster_id": "<идентификатор_кластера>",
                   "name": "<имя_задания>",
                   "service_account_id": "<идентификатор_сервисного_аккаунта_задания>",
                   "environment_id": "<идентификатор_окружения>",
                   "pyspark_job": {
                     "args": [
                       <список_аргументов>
                     ],
                     "jar_file_uris": [
                       <список_путей_к_JAR-файлам>
                     ],
                     "file_uris": [
                       <список_путей_к_файлам>
                     ],
                     "archive_uris": [
                       <список_путей_к_архивам>
                     ],
                     "properties": {
                       <список_свойств_Apache_Spark™>
                     },
                     "main_python_file_uri": "<путь_к_основному_PY-файлу>",
                     "python_file_uris": [
                       <список_путей_к_PY-файлам>
                     ],
                     "packages": [
                       <список_Maven-координат_пакетов>
                     ],
                     "repositories": [
                       <URL_репозиториев_для_поиска_пакетов>
                     ],
                     "exclude_packages": [
                       <список_Maven-координат_исключаемых_пакетов>
                     ]
                   }
               }' \
            {{ api-host-spark }}:{{ port-https }} \
            yandex.cloud.spark.v1.JobService.Create
        ```

        Где:

        * `cluster_id` — идентификатор кластера. Его можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
        * `name` — имя PySpark-задания.
        * `service_account_id` — идентификатор сервисного аккаунта задания для доступа к облачным ресурсам. Необязательное поле: если его не передать, используется сервисный аккаунт кластера.
        * `environment_id` — идентификатор базового или пользовательского окружения, в котором будет выполняться задание. Идентификатор пользовательского окружения можно получить с помощью вызова [EnvironmentService/List](../environment/api-ref/grpc/Environment/list.md), базового окружения — с помощью вызова [EnvironmentService/ListBase](../environment/api-ref/grpc/Environment/listBase.md).
        * `pyspark_job` — параметры PySpark-задания:

            * `args` — аргументы задания.
            * `jar_file_uris` — пути к используемым JAR-файлам.
            * `file_uris` — пути к используемым файлам.
            * `archive_uris` — пути к используемым архивам.
            * `properties` — [свойства {{ SPRK }}](../concepts/spark-properties.md) в виде пар `"ключ":"значение"`.
            * `main_python_file_uri` — путь к основному PY-файлу приложения в формате:

                {% include [jar-file-path-requirements](../../_includes/managed-spark/jar-file-path-requirements.md) %}

            * `python_file_uris` — пути к используемым PY-файлам.
            * `packages` — Maven-координаты пакетов в формате `groupId:artifactId:version`.
            * `repositories` — URL дополнительных репозиториев для поиска пакетов.
            * `exclude_packages` — Maven-координаты пакетов, которые нужно исключить, в формате `groupId:artifactId`.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Job/create.md#yandex.cloud.operation.Operation).

{% endlist %}

## Отменить задание {#cancel}

{% include [jobs-cancel](../../_includes/managed-spark/jobs-cancel.md) %}

## Получить список заданий {#list}

{% include [jobs-list](../../_includes/managed-spark/jobs-list.md) %}

## Получить общую информацию о задании {#get-info}

{% include [jobs-get-info](../../_includes/managed-spark/jobs-get-info.md) %}

## Получить логи выполнения задания {#get-logs}

{% include [jobs-get-logs](../../_includes/managed-spark/jobs-get-logs.md) %}
