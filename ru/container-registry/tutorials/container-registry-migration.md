---
title: Миграция с {{ container-registry-name }} на {{ cloud-registry-name }}
description: В практическом руководстве описано, как мигрировать с {{ container-registry-name }} на {{ cloud-registry-name }}.
alternate:
  - href: ru/container-registry/tutorials/container-registry-migration.md
    type: text/markdown
    title: Markdown version
---

# Миграция с {{ container-registry-name }} на {{ cloud-registry-name }}

Выберите область миграции:

* **По каталогу** — перенесите все реестры одного [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) через консоль управления или CLI.
* **По облаку** — перенесите все реестры во всех каталогах [облака](../../resource-manager/concepts/resources-hierarchy.md#cloud) через CLI.

В консоли управления переадресация запросов в {{ cloud-registry-name }} включается автоматически. Чтобы [отключить переадресацию при запуске](#disable-redirects-on-start), используйте CLI.

Миграция запускается одновременно для всех реестров в каталоге или облаке. Запустить ее только для части реестров нельзя. Если в каталоге или облаке есть ненужные реестры, предварительно удалите их.

Идентификаторы реестров и адреса Docker-образов сохраняются, поэтому менять ссылки на Docker-образы после миграции не нужно.

Во время миграции переносятся все метаданные и данные из {{ container-registry-name }} в {{ cloud-registry-name }}:

* содержимое и структура репозиториев;
* метаданные реестра;
* настройки прав доступа (права доступа на реестр и репозитории в реестре);
* политики доступа для IP-адресов;
* политики жизненного цикла;
* настройки сканера уязвимостей и история сканирования;
* алиасы для реестров.


## Перед началом работы {#before-you-begin}

[Назначьте](../../iam/operations/roles/grant.md) на каталог или облако (в зависимости от выбранного способа миграции) следующие [роли](../../iam/concepts/access-control/roles.md):

* `cloud-registry.registries.migrationRunner` — для [субъекта](../../iam/concepts/access-control/index.md#subject) ([пользователя](../../iam/concepts/users/accounts.md) или [сервисного аккаунта](../../iam/concepts/users/service-accounts.md)), который будет запускать миграцию. Роль включает разрешения на запуск миграции (`cloud-registry.registries.startMigration`) и просмотр ее статуса (`cloud-registry.registries.getMigrationStatus`).

    Роль должен назначить владелец или администратор ресурса.

* `cloud-registry.registries.migrationViewer` — для субъектов, которым нужно только отслеживать статус миграции.

* `container-registry.images.puller` и `container-registry.images.pusher` — для субъектов, которые будут выполнять проверочные Docker pull и push. Роли миграции не дают доступ к Docker-образам.

Подробнее о назначении ролей читайте в разделе [{#T}](../../iam/operations/roles/grant.md).


## Запустите миграцию {#start-migration}

{% note warning %}

Запущенную операцию нельзя отменить. Когда копирование завершится, вы не сможете создавать новые реестры в {{ container-registry-name }}.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог с реестрами, которые хотите перенести.
    1. [Перейдите]({{ link-console-main }}/link/container-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_container-registry }}**.
    1. На баннере над списком реестров нажмите **Копировать реестры**.
    1. В открывшемся окне проверьте имя каталога. Ознакомьтесь с условиями копирования. Сервис скопирует все реестры каталога и автоматически включит переадресацию запросов в {{ cloud-registry-name }}.
    1. Нажмите **Запустить копирование**.

- CLI {#cli}

    1. {% include [cli-install](../../_includes/cli-install.md) %}

    1. В зависимости от выбранного способа миграции получите идентификатор каталога или облака и сохраните его в переменную:

        * Для миграции по каталогу — [получите идентификатор каталога](../../resource-manager/operations/folder/get-id.md) и сохраните его в переменную `FOLDER_ID`:

            ```bash
            export FOLDER_ID="<идентификатор_каталога>"
            ```

        * Для миграции по облаку — [получите идентификатор облака](../../resource-manager/operations/cloud/get-id.md) и сохраните его в переменную `CLOUD_ID`:

            ```bash
            export CLOUD_ID="<идентификатор_облака>"
            ```

    Запустите миграцию. Рекомендуем использовать параметр `--async` — команда вернет идентификатор операции и не будет ждать ее завершения.

    * **По каталогу**:

        ```bash
        yc cloud-registry v1 migration start-folder "$FOLDER_ID" \
          --profile <имя_профиля> \
          --async \
          --format json
        ```

    * **По облаку**:

        ```bash
        yc cloud-registry v1 migration start-cloud "$CLOUD_ID" \
          --profile <имя_профиля> \
          --async \
          --format json
        ```

    В ответе будет поле `id` — идентификатор операции.

    {% note warning %}

    Прежде чем запускать команду повторно, проверьте статус уже запущенной операции.

    {% endnote %}

    Чтобы получить статус операции, выполните команду:

    ```bash
    yc cloud-registry v1 operation get <идентификатор_операции> --profile <имя_профиля>
    ```

    Миграция завершилась, если завершилась операция. Перенос данных можно отслеживать на [дашборде миграции](#check-overall-status).

{% endlist %}


### Управление редиректами при запуске миграции {#disable-redirects-on-start}

По умолчанию после запуска миграции для реестров включаются редиректы: все запросы к `{{ registry }}` перенаправляются в {{ cloud-registry-name }}. Это позволяет продолжать использовать прежний адрес без изменений в инфраструктуре.

Если такое поведение не подходит и вы хотите сразу разделить трафик — запросы к `{{ registry }}` направлять в {{ container-registry-name }}, а запросы к `{{ cloud-registry }}` — в {{ cloud-registry-name }}, запустите миграцию через CLI с параметром `--disable-redirects`:

* **По каталогу**:

    ```bash
    yc cloud-registry v1 migration start-folder "$FOLDER_ID" \
      --profile <имя_профиля> \
      --disable-redirects \
      --async \
      --format json
    ```

* **По облаку**:

    ```bash
    yc cloud-registry v1 migration start-cloud "$CLOUD_ID" \
      --profile <имя_профиля> \
      --disable-redirects \
      --async \
      --format json
    ```

При отключенных редиректах {{ container-registry-name }} и {{ cloud-registry-name }} работают как две независимые копии данных. В такой конфигурации в своей инфраструктуре сразу обновите ссылки с `{{ registry }}` на `{{ cloud-registry }}`.

Редиректы можно включить или выключить и позже. Подробнее в разделе [{#T}](#toggle-redirects).


## Посмотрите статус миграции {#check-overall-status}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В том же каталоге [перейдите]({{ link-console-main }}/link/cloud-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cloud-registry }}**.
    1. Найдите реестры по имени или идентификатору. Пока идет копирование, в столбце **{{ ui-key.yacloud.cloud-registry.registries.registry-column_type }}** отображается значение `{{ ui-key.yacloud.cloud-registry.registries.registry-type_transitional }}`. Дождитесь окончания копирования всех реестров.

- CLI {#cli}

    Дашборд миграции показывает общий статус, счетчики реестров, репозиториев и тегов, а также объекты с ошибками и объекты, которые еще переносятся.

    Чтобы открыть дашборд, выполните команду:

    * **По каталогу**:

        ```bash
        yc cloud-registry v1 migration get-folder-migration-status-dashboard "$FOLDER_ID" \
          --profile <имя_профиля>
        ```

    * **По облаку**:

        ```bash
        yc cloud-registry v1 migration get-cloud-migration-status-dashboard "$CLOUD_ID" \
          --profile <имя_профиля>
        ```

    Значения статусов:

    | Статус | Значение |
    |---|---|
    | `CREATED` | Объект добавлен в очередь миграции |
    | `SCHEDULED` | Миграция объекта запланирована |
    | `IN_PROGRESS` | Данные переносятся |
    | `COMPLETED` | Миграция завершена |
    | `FAILED` | Миграция завершилась ошибкой |

    Миграция завершена успешно, если:

    * общий статус — `COMPLETED`;
    * `failed` равен `0` для реестров, репозиториев и тегов;
    * `completed` равен `total`.

{% endlist %}

Поведение запросов Docker pull и push зависит от статуса миграции:

* `CREATED` — запросы Docker pull идут в {{ container-registry-name }}. Запросы Docker push могут временно завершаться ошибкой `429 Too Many Requests` с заголовком `Retry-After` — повторите запрос через указанное время.
* `SCHEDULED` — все запросы Docker pull и push перенаправляются в {{ cloud-registry-name }}.


## Управляйте редиректами после миграции {#toggle-redirects}

Режим редиректов можно менять уже после запуска миграции: для отдельного реестра, для всех реестров каталога или для всех реестров облака. В CLI используйте параметр `--enabled`:

* `true` — редиректы включены, запросы к `{{ registry }}` идут в {{ cloud-registry-name }};
* `false` — редиректы отключены, запросы к `{{ registry }}` продолжают идти в {{ container-registry-name }}.

Выполните команду для нужной области действия редиректов:

* **По реестру**:

    ```bash
    yc cloud-registry v1 migration toggle-registry-redirects <идентификатор_реестра> \
      --profile <имя_профиля> \
      --enabled=<true_или_false>
    ```

* **По каталогу**:

    ```bash
    yc cloud-registry v1 migration toggle-folder-redirects "$FOLDER_ID" \
      --profile <имя_профиля> \
      --enabled=<true_или_false>
    ```

* **По облаку**:

    ```bash
    yc cloud-registry v1 migration toggle-cloud-redirects "$CLOUD_ID" \
      --profile <имя_профиля> \
      --enabled=<true_или_false>
    ```


## Проверьте Docker pull и push {#check-docker-pull-push}

Если редиректы:
* включены, вы можете продолжать использовать прежний адрес {{ container-registry-name }} — `{{ registry }}`.
* отключены, используйте адрес {{ cloud-registry-name }} — `{{ cloud-registry }}`.

{% include [cli-install](../../_includes/cli-install.md) %}

Сохраните идентификатор реестра в переменную `REGISTRY_ID`:

```bash
export REGISTRY_ID="<идентификатор_реестра>"
```

Сохраните имя репозитория в переменную `REPOSITORY_NAME`:

```bash
export REPOSITORY_NAME="<имя_репозитория>"
```

Сохраните имя локального Docker-образа в переменную `LOCAL_IMAGE`:

```bash
export LOCAL_IMAGE="<имя_Docker-образа>"
```

Сохраните тег Docker-образа в переменную `TAG`:

```bash
export TAG="<тег>"
```

Проверьте, что команды Docker pull и push выполняются:

```bash
yc iam create-token --profile <имя_профиля> \
  | docker login --username iam --password-stdin {{ registry }}

docker pull \
  "{{ registry }}/$REGISTRY_ID/$REPOSITORY_NAME:$TAG"

docker tag "$LOCAL_IMAGE" \
  "{{ registry }}/$REGISTRY_ID/migration-check:test"

docker push \
  "{{ registry }}/$REGISTRY_ID/migration-check:test"
```

Хеш скачанного образа должен совпадать с хешем до миграции. Новый тег после выполнения команды Docker push должен отображаться в {{ cloud-registry-name }}.

После успешной миграции и проверки Docker-образов рекомендуем [удалить исходные реестры](../operations/registry/registry-delete.md) из {{ container-registry-name }}.


## Если миграция завершилась ошибкой {#contact-support}

Если миграция завершилась ошибкой, обратитесь в [техническую поддержку]({{ link-console-support }}) и приложите:

* идентификатор каталога или облака, для которого запускалась миграция;
* дашборд миграции в формате JSON;
* время ошибки и request ID, если он есть в выводе CLI.
