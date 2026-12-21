---
title: Назначение правил доступа к объектам каталогов в {{ mtr-full-name }}
description: Правила описывают общий контроль доступа пользователей к объектам каталога (например схемам и таблицам) в рамках кластера {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/access-control-catalogs.md
    type: text/markdown
    title: Markdown version
---

# Назначение правил доступа к объектам каталогов в {{ mtr-name }}

Правила доступа к объектам каталогов позволяют ограничивать права пользователей сразу на все объекты одного или нескольких каталогов в кластере {{ mtr-name }}. Чтобы управлять доступом к отдельным объектам кластера, используйте более гранулярные правила (например правила доступа к [схемам](./access-control-schemas.md) или [таблицам](./access-control-tables.md)).

Для каждой пары пользователь-объект правила доступа применяются следующим образом:

* Правила проверяются в порядке их объявления. Применяется первое найденное правило, которое соответствует паре пользователь-объект.
* Если ни одно из заданных правил не соответствует паре пользователь-объект, доступ запрещается.
* Если для каталогов не задано ни одно правило, доступ пользователей к объектам каталога определяется более гранулярными правилами (например правилами для таблиц).

## Назначить правила при создании кластера {#set-at-create}

Правила доступа к объектам каталогов можно назначить одновременно с созданием кластера {{ mtr-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер {{ mtr-name }}.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}** и задайте параметры кластера.
  1. В блоке **{{ ui-key.yacloud.trino.section_rbac }}** нажмите на значок ![image](../../_assets/console-icons/chevron-down.svg).
  1. В поле **{{ ui-key.yacloud.trino.label_rbac-catalog }}** нажмите кнопку **{{ ui-key.yacloud.trino.label_rbac-add-rule }}**.
  1. В открывшемся окне задайте параметры правила:

     1. {% include [description-console](../../_includes/managed-trino/description-console.md) %}

     1. {% include [users-console](../../_includes/managed-trino/users-console.md) %}

     1. {% include [groups-console](../../_includes/managed-trino/groups-console.md) %}

     1. В поле **{{ ui-key.yacloud.trino.label_rbac-catalog-permissions }}** выберите уровень доступа к объектам каталогов:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).

     1. (Опционально) Укажите, на какие каталоги распространяется правило:
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name }}** — выберите имена каталогов. Можно выбрать только каталоги, добавленные в блоке **{{ ui-key.yacloud.trino.title_catalogs }}**.
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name-regexp }}** — введите регулярное выражение для имен каталогов.
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-empty }}** — правило распространяется на все каталоги кластера.

  1. При необходимости добавьте другие правила аналогичным образом.
  1. Чтобы удалить правило, добавленное по ошибке, в строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/trash-bin.svg).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы задать правила доступа к объектам каталогов:

  1. Создайте файл `access_control.yaml` и добавьте в него следующее содержимое:

     ```yaml
     catalogs:
       # Правило 1
       - permission: <уровень_доступа>
         catalog:
           name_regexp: <регулярное_выражение>
         groups: [<список_идентификаторов_групп>]
         users: [<список_идентификаторов_пользователей>]
         description: <описание_правила>
       # Правило 2
       - <параметры_правила_2>
       ...
       # Правило N
       - <параметры_правила_n>
     ```

     Где:

     * `catalogs` — список правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

     * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
       * `NONE` — запрещены любые операции над объектами каталога.
       * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
       * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

     * `catalog` — каталоги кластера, на которые распространяется правило. Задаются с помощью параметра `name_regexp` (регулярное выражение для имен каталогов). Если блок `catalog` не указан, правило распространяется на все каталоги кластера.

     {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Посмотрите описание команды CLI для создания кластера:

     ```bash
     {{ yc-mdb-tr }} cluster create --help
     ```

  1. Выполните команду:

     ```bash
     {{ yc-mdb-tr }} cluster create \
       ... \
       --access-control-from-file access_control.yaml
     ```

     Вместо `...` укажите [параметры создания кластера](cluster-create.md#create-cluster).

- {{ TF }} {#tf}

  1. Создайте конфигурационный файл {{ TF }} с [планом инфраструктуры](cluster-create.md).

  1. Добавьте в конфигурационный файл ресурс `yandex_trino_access_control`, содержащий список правил `catalogs`.

     ```hcl
     resource "yandex_trino_cluster" "<имя_кластера>" {
       ...
     }

     resource "yandex_trino_catalog" "<имя_каталога_1>" {
       ...
     }

     resource "yandex_trino_catalog" "<имя_каталога_2>" {
       ...
     }

     ...

     resource "yandex_trino_catalog" "<имя_каталога_n>" {
       ...
     }

     resource "yandex_trino_access_control" "trino_access_control" {
       ...
       cluster_id  = yandex_trino_cluster.<имя_кластера>.id
       catalogs = [
         # Правило 1
         {
           permission    = "<уровень_доступа>"
           catalog       = {
             ids         = [
               yandex_trino_catalog.<имя_каталога_1>.id,
               yandex_trino_catalog.<имя_каталога_2>.id,
               ...
               yandex_trino_catalog.<имя_каталога_n>.id
             ]
           }
           users         = ["<список_идентификаторов_пользователей>"]
           groups        = ["<список_идентификаторов_групп>"]
           description   = "<описание_правила>"
         },
         # Правило 2
         {
           ...
         },
         ...
         # Правило N
         {
           ...
         }
       ]
       ...
     }
     ```

     Где:

     * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

     * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
       * `NONE` — запрещены любые операции над объектами каталога.
       * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
       * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

     * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
       * `ids` — список идентификаторов каталогов. Указанные каталоги должны создаваться в том же манифесте.
       * `name_regexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

       Укажите один способ выбора каталогов. Для выбора по регулярному выражению используйте этот вариант `catalog`.

       ```hcl
       catalog = {
         name_regexp = "<регулярное_выражение>"
       }
       ```

     {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Проверьте корректность настроек.

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Подтвердите изменение ресурсов.

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

  Подробнее в [документации провайдера {{ TF }}]({{ tf-provider-mtr-access }}).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Подготовьте файл `body.json` для [создания кластера](cluster-create.md#create-cluster). Если в правиле указаны имена каталогов, добавьте [описания этих каталогов](catalog-create.md#catalog-settings) в массив `trino.catalogs` того же запроса.
  1. Задайте правила доступа в поле `trino.accessControl`, как в этом фрагменте `body.json`:

      ```json
      {
        "trino": {
          "accessControl": {
            "catalogs": [
              {
                "permission": "<уровень_доступа>",
                "catalog": {
                  "names": {
                    "any": [
                      "<имя_каталога>"
                    ]
                  }
                },
                "users": [
                  "<идентификатор_пользователя_1>",
                  "<идентификатор_пользователя_2>"
                ],
                "groups": [
                  "<идентификатор_группы_1>",
                  "<идентификатор_группы_2>"
                ]
              }
            ]
          }
        }
      }
      ```

      Где:

      * `accessControl` — конфигурация прав доступа в рамках кластера.

      * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

      * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

      * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
        * `names` — список имен каталогов. Каталоги должны создаваться в этом же вызове метода REST API [create](../api-ref/Cluster/create.md) для ресурса [Cluster](../api-ref/Cluster/index.md).
        * `nameRegexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

        Блок `catalog` должен содержать либо вложенный блок `names`, либо параметр `nameRegexp`. Чтобы выбрать каталоги по регулярному выражению, укажите в `catalog` объект `{"nameRegexp": "<регулярное_выражение>"}`.

      {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Воспользуйтесь методом REST API [create](../api-ref/Cluster/create.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters' \
          --data '@body.json'
      ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Подготовьте файл `body.json` для [создания кластера](cluster-create.md#create-cluster). Если в правиле указаны имена каталогов, добавьте [описания этих каталогов](catalog-create.md#catalog-settings) в массив `trino.catalogs` того же запроса.
  1. Задайте правила доступа в поле `trino.access_control`, как в этом фрагменте `body.json`:

      ```json
      {
        "trino": {
          "access_control": {
            "catalogs": [
              {
                "permission": "<уровень_доступа>",
                "catalog": {
                  "names": {
                    "any": [
                      "<имя_каталога>"
                    ]
                  }
                },
                "users": [
                  "<идентификатор_пользователя_1>",
                  "<идентификатор_пользователя_2>"
                ],
                "groups": [
                  "<идентификатор_группы_1>",
                  "<идентификатор_группы_2>"
                ]
              }
            ]
          }
        }
      }
      ```

      Где:

      * `access_control` — конфигурация прав доступа в рамках кластера.

      * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

      * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

      * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
        * `names` — список имен каталогов. Каталоги должны создаваться в этом же вызове gRPC API [ClusterService/Create](../api-ref/grpc/Cluster/create.md).
        * `name_regexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

        Блок `catalog` должен содержать либо вложенный блок `names`, либо параметр `name_regexp`. Чтобы выбрать каталоги по регулярному выражению, укажите в `catalog` объект `{"name_regexp": "<регулярное_выражение>"}`.

      {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Воспользуйтесь вызовом gRPC API [ClusterService/Create](../api-ref/grpc/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ClusterService.Create \
          < body.json
      ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation).

{% endlist %}

## Назначить правила для существующего кластера {#set-at-update}

Перед изменением [проверьте текущие правила доступа](access-control-get.md). Учитывайте порядок правил. {{ TR }} применяет [первое подходящее правило](../concepts/access-control.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите на имя нужного кластера.
  1. Перейдите в блок **{{ ui-key.yacloud.trino.ClusterView.RBACView.label_rbac-settings_o2F64 }}** → **{{ ui-key.yacloud.trino.label_rbac-catalog }}**.
  1. Чтобы добавить правило, нажмите кнопку **{{ ui-key.yacloud.trino.label_rbac-add-rule }}** и в открывшемся окне задайте параметры правила:

     1. {% include [description-console](../../_includes/managed-trino/description-console.md) %}

     1. {% include [users-console](../../_includes/managed-trino/users-console.md) %}

     1. {% include [groups-console](../../_includes/managed-trino/groups-console.md) %}

     1. В поле **{{ ui-key.yacloud.trino.label_rbac-catalog-permissions }}** выберите уровень доступа к объектам каталогов:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).

     1. (Опционально) Укажите, на какие каталоги распространяется правило:
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-id }}** — выберите идентификаторы каталогов. Можно выбрать только те каталоги, которые есть в кластере.
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name }}** — выберите имена каталогов. Можно выбрать только те каталоги, которые есть в кластере.
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name-regexp }}** — введите регулярное выражение для имен каталогов.
        * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-empty }}** — правило распространяется на все каталоги кластера.

  1. При необходимости добавьте другие правила аналогичным образом.
  1. Чтобы отредактировать правило:
     1. В строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/pencil.svg).
     1. Измените параметры правила и нажмите кнопку **{{ ui-key.yacloud.common.update }}**.
  1. Чтобы удалить ненужное правило, в строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/trash-bin.svg).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы задать правила доступа к объектам каталогов:

  1. Если правила доступа еще не заданы, создайте файл `access_control.yaml` и добавьте в него следующее содержимое:

     ```yaml
     catalogs:
       # Правило 1
       - permission: <уровень_доступа>
         catalog:
           ids:
             any: [<список_идентификаторов_каталогов>]
           names:
             any: [<список_имен_каталогов>]
           name_regexp: <регулярное_выражение>
         groups: [<список_идентификаторов_групп>]
         users: [<список_идентификаторов_пользователей>]
         description: <описание_правила>
       # Правило 2
       - <параметры_правила_2>
       ...
       # Правило N
       - <параметры_правила_n>
     ```

     Где:

     * `catalogs` — список правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

     * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
       * `NONE` — запрещены любые операции над объектами каталога.
       * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
       * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

     * `catalog` — каталоги, на которые распространяется правило. Если параметр `catalog` не указан, правило распространяется на все каталоги кластера.
       * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
       * `names` — список имен каталогов. Указанные каталоги должны существовать.
       * `name_regexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

       Вы можете указать только один из параметров: `ids`, `names` или `name_regexp`.

     {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Если правила уже заданы, внесите изменения в файл `access_control.yaml` с полным набором действующих правил. Вы можете:

     * добавить новые правила;
     * изменить параметры существующих правил;
     * удалить ненужные правила.

  1. Выполните команду:

     ```bash
     {{ yc-mdb-tr }} cluster set-access-control <имя_или_идентификатор_кластера> \
       --from-file access_control.yaml
     ```

     Идентификатор и имя кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- {{ TF }} {#tf}

  1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

      Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

  1. Если правила доступа еще не заданы, добавьте ресурс `yandex_trino_access_control`, содержащий список правил `catalogs`.

     ```hcl
     resource "yandex_trino_cluster" "<имя_кластера>" {
       ...
     }

     resource "yandex_trino_catalog" "<имя_каталога_1>" {
       ...
     }

     resource "yandex_trino_catalog" "<имя_каталога_2>" {
       ...
     }

     ...

     resource "yandex_trino_catalog" "<имя_каталога_n>" {
       ...
     }

     resource "yandex_trino_access_control" "trino_access_control" {
       ...
       cluster_id  = yandex_trino_cluster.<имя_кластера>.id
       catalogs = [
         # Правило 1
         {
           permission    = "<уровень_доступа>"
           catalog       = {
             ids         = [
               yandex_trino_catalog.<имя_каталога_1>.id,
               yandex_trino_catalog.<имя_каталога_2>.id,
               ...
               yandex_trino_catalog.<имя_каталога_n>.id
             ]
           }
           users         = ["<список_идентификаторов_пользователей>"]
           groups        = ["<список_идентификаторов_групп>"]
           description   = "<описание_правила>"
         },
         # Правило 2
         {
           ...
         },
         ...
         # Правило N
         {
           ...
         }
       ]
       ...
     }
     ```

     Где:

     * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

     * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
       * `NONE` — запрещены любые операции над объектами каталога.
       * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
       * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

     * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
       * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать или создаваться в том же манифесте.
       * `name_regexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

       Укажите один способ выбора каталогов. Для выбора по регулярному выражению используйте этот вариант `catalog`.

       ```hcl
       catalog = {
         name_regexp = "<регулярное_выражение>"
       }
       ```

     {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Если правила доступа уже заданы, внесите правки в описание ресурса `yandex_trino_access_control`. Вы можете:

     * добавить новые правила;
     * изменить параметры существующих правил;
     * удалить ненужные правила.

  1. Проверьте корректность настроек.

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Подтвердите изменение ресурсов.

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

  Подробнее в [документации провайдера {{ TF }}]({{ tf-provider-mtr-access }}).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Если правила этого типа еще не заданы, создайте файл `body.json` на основе примера:

      ```json
      {
        "updateMask": "trino.accessControl.catalogs",
        "trino": {
          "accessControl": {
            "catalogs": [
              {
                "permission": "<уровень_доступа>",
                "catalog": {
                  "names": {
                    "any": [
                      "<имя_каталога_1>",
                      "<имя_каталога_2>"
                    ]
                  }
                },
                "users": [
                  "<идентификатор_пользователя_1>",
                  "<идентификатор_пользователя_2>"
                ],
                "groups": [
                  "<идентификатор_группы_1>",
                  "<идентификатор_группы_2>"
                ]
              }
            ]
          }
        }
      }
      ```

      Где:

      * `updateMask` — перечень изменяемых параметров в строку через запятую.

          {% note warning %}

          В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

          {% endnote %}

      * `accessControl` — конфигурация прав доступа в рамках кластера.

      * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

      * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

      * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
        * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
        * `names` — список имен каталогов. Указанные каталоги должны существовать.
        * `nameRegexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

        Блок `catalog` должен содержать либо один из вложенных блоков `ids` или `names`, либо параметр `nameRegexp`. Чтобы выбрать каталоги по регулярному выражению, укажите в `catalog` объект `{"nameRegexp": "<регулярное_выражение>"}`.

      {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Если правила этого типа уже заданы, включите в `body.json` весь список правил этого типа и внесите изменения. Вы можете:

     * добавить новые правила;
     * изменить параметры существующих правил;
     * удалить ненужные правила.

  1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request PATCH \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>' \
        --data '@body.json'
      ```

      Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Если правила этого типа еще не заданы, создайте файл `body.json` на основе примера:

      ```json
      {
        "cluster_id": "<идентификатор_кластера>",
        "update_mask": {
          "paths": [
            "trino.access_control.catalogs"
          ]
        },
        "trino": {
          "access_control": {
            "catalogs": [
              {
                "permission": "<уровень_доступа>",
                "catalog": {
                  "names": {
                    "any": [
                      "<имя_каталога_1>",
                      "<имя_каталога_2>"
                    ]
                  }
                },
                "users": [
                  "<идентификатор_пользователя_1>",
                  "<идентификатор_пользователя_2>"
                ],
                "groups": [
                  "<идентификатор_группы_1>",
                  "<идентификатор_группы_2>"
                ]
              }
            ]
          }
        }
      }
      ```

      Где:

      * `cluster_id` — идентификатор кластера.

          Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

      * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

          {% cut "Формат перечисления настроек" %}

          ```yaml
          "update_mask": {
            "paths": [
              "<настройка_1>",
              "<настройка_2>",
              ...
              "<настройка_n>"
            ]
          }
          ```

          {% endcut %}

          {% note warning %}

          В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

          {% endnote %}

      * `access_control` — конфигурация прав доступа в рамках кластера.

      * `catalogs` — список блоков правил для каталогов. Каждое правило включает в себя обязательный параметр `permission`, а также опциональные параметры `catalog`, `groups`, `users` и `description`.

      * `permission` — уровень доступа пользователя или группы к каталогам в рамках правила:
        * `NONE` — запрещены любые операции над объектами каталога.
        * `READ_ONLY` — разрешены только операции чтения (например, чтение данных из таблицы).
        * `ALL` — разрешены любые операции. В этом случае доступ пользователей к объектам каталога определяется более гранулярными правилами, например правилами для таблиц.

      * `catalog` — каталоги, на которые распространяется правило. Если блок `catalog` не указан, правило распространяется на все каталоги кластера.
        * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
        * `names` — список имен каталогов. Указанные каталоги должны существовать.
        * `name_regexp` — регулярное выражение. Правило распространяется на каталоги, имена которых соответствуют регулярному выражению.

        Блок `catalog` должен содержать либо один из вложенных блоков `ids` или `names`, либо параметр `name_regexp`. Чтобы выбрать каталоги по регулярному выражению, укажите в `catalog` объект `{"name_regexp": "<регулярное_выражение>"}`.

      {% include [groups-users-description](../../_includes/managed-trino/groups-users-description.md) %}

  1. Если правила этого типа уже заданы, включите в `body.json` весь список правил этого типа и внесите изменения. Вы можете:

     * добавить новые правила;
     * изменить параметры существующих правил;
     * удалить ненужные правила.

  1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d @ \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.ClusterService.Update \
        < body.json
      ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Пример назначения правил доступа к объектам каталогов {#example}

Допустим, вам нужно настроить правила доступа к объектам в каталогах кластера {{ TR }}:

1. Запретить любые действия над объектами во всех каталогах кластера пользователям из группы с идентификатором `banned_group_id`.
1. Разрешить любые операции над объектами в каталогах с идентификаторами `cat1_id` и `cat2_id` пользователям с идентификаторами `user1_id` и `user2_id`, если они входят в группу с идентификатором `analytics_group_id`.
1. Разрешить всем пользователям чтение объектов в каталогах с именами, удовлетворяющими регулярному выражению `.*_prod`.

{% list tabs group=instructions %}

- CLI {#cli}

  Файл `access_control.yaml` для такого набора правил выглядит так:

  ```yaml
  catalogs:
    - permission: NONE
      groups:
        - banned_group_id

    - permission: ALL
      catalog:
        ids:
          any:
            - cat1_id
            - cat2_id
      groups:
        - analytics_group_id
      users:
        - user1_id
        - user2_id

    - permission: READ_ONLY
      catalog:
        name_regexp: ".*_prod"
  ```

- {{ TF }} {#tf}

  Конфигурационный файл для такого набора правил выглядит так:

  ```hcl
  resource "yandex_trino_access_control" "trino_access_control" {
    ...
    cluster_id  = <идентификатор_кластера>
    catalogs = [
      {
        permission    = "NONE"
        groups        = ["banned_group_id"]
      },
      {
        permission    = "ALL"
        catalog       = {
          ids         = ["cat1_id", "cat2_id"]
        }
        users         = ["user1_id", "user2_id"]
        groups        = ["analytics_group_id"]
      },
      {
        permission    = "READ_ONLY"
        catalog       = {
          name_regexp = ".*_prod"
        }
      }
    ]
    ...
  }
  ```

- REST API {#api}

  Файл `body.json` для такого набора правил выглядит так:

  ```json
  {
    "updateMask": "trino.accessControl.catalogs",
    "trino": {
      "accessControl": {
        "catalogs": [
          {
            "permission": "NONE",
            "groups": [
              "banned_group_id"
            ]
          },
          {
            "permission": "ALL",
            "catalog": {
              "ids": {
                "any": [
                  "cat1_id",
                  "cat2_id"
                ]
              }
            },
            "users": [
              "user1_id",
              "user2_id"
            ],
            "groups": [
              "analytics_group_id"
            ]
          },
          {
            "permission": "READ_ONLY",
            "catalog": {
              "nameRegexp": ".*_prod"
            }
          }
        ]
      }
    }
  }
  ```

- gRPC API {#grpc-api}

  Файл `body.json` для такого набора правил выглядит так:

  ```json
  {
    "cluster_id": "<идентификатор_кластера>",
    "update_mask": {
      "paths": [
        "trino.access_control.catalogs"
      ]
    },
    "trino": {
      "access_control": {
        "catalogs": [
          {
            "permission": "NONE",
            "groups": [
              "banned_group_id"
            ]
          },
          {
            "permission": "ALL",
            "catalog": {
              "ids": {
                "any": [
                  "cat1_id",
                  "cat2_id"
                ]
              }
            },
            "users": [
              "user1_id",
              "user2_id"
            ],
            "groups": [
              "analytics_group_id"
            ]
          },
          {
            "permission": "READ_ONLY",
            "catalog": {
              "name_regexp": ".*_prod"
            }
          }
        ]
      }
    }
  }
  ```

{% endlist %}
