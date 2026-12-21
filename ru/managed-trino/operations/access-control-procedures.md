---
title: Управление доступом к процедурам в {{ mtr-full-name }}
description: Правила определяют, какие действия пользователи могут совершать над пользовательскими процедурами.
alternate:
  - href: ru/managed-trino/operations/access-control-procedures.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом к процедурам в {{ mtr-name }}

Правила доступа к процедурам определяют, какие действия пользователи могут совершать над пользовательскими процедурами в кластере {{ mtr-name }}.

{% note info %}

Нельзя ограничить выполнение процедур, вызываемых через схему `system` (системных процедур {{ TR }}).

{% endnote %}

Для каждой пары пользователь-процедура правила применяются следующим образом:

* Правила проверяются в порядке их объявления. Применяется первое найденное правило, которое соответствует паре пользователь-процедура.
* Если ни одно из заданных правил не соответствует паре пользователь-процедура, пользователю запрещаются любые действия над процедурой.
* Если не задано ни одно правило доступа к процедурам, каждый пользователь может выполнять только системные процедуры.
* Правила доступа к процедурам применяются совместно с общими [правилами доступа к объектам каталогов](./access-control-catalogs.md).

## Назначить правила при создании кластера {#set-at-create}

Правила доступа к процедурам можно назначить одновременно с созданием кластера {{ mtr-name }}.

{% note warning %}

Указанные в правилах имена процедур и схем не проверяются на валидность. Ошибка в имени процедуры или схемы приведет к некорректной работе правила.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер {{ mtr-name }}.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}** и задайте параметры кластера.
  1. В блоке **{{ ui-key.yacloud.trino.section_rbac }}** нажмите на значок ![image](../../_assets/console-icons/chevron-down.svg).
  1. В поле **{{ ui-key.yacloud.trino.label_rbac-procedure }}** нажмите кнопку **{{ ui-key.yacloud.trino.label_rbac-add-rule }}**.
  1. В открывшемся окне задайте параметры правила:

     1. {% include [description-console](../../_includes/managed-trino/description-console.md) %}

     1. {% include [users-console](../../_includes/managed-trino/users-console.md) %}

     1. {% include [groups-console](../../_includes/managed-trino/groups-console.md) %}

     1. (Опционально) В поле **{{ ui-key.yacloud.trino.label_rbac-procedure-privileges }}** выберите `EXECUTE`, чтобы разрешить вызов процедуры. Если привилегии не выбраны, правило запрещает выполнение любых действий над процедурами.

     1. (Опционально) Задайте полные имена процедур, к которым будет применяться правило, в формате `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Каждая часть имени задается с помощью отдельного поля.

        1. {% include [calatogs-description-console](../../_includes/managed-trino/calatogs-description-console.md) %}

        1. {% include [schemas-description-console](../../_includes/managed-trino/schemas-description-console.md) %}

        1. Выберите, в каком формате указать процедуры:
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name }}** — выберите имена процедур.
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name-regexp }}** — введите регулярное выражение для имен процедур.
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-empty }}** — в поле `<имя_процедуры>` может быть любое значение.

  1. При необходимости добавьте другие правила аналогичным образом.
  1. Чтобы удалить правило, добавленное по ошибке, в строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/trash-bin.svg).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы задать правила доступа к процедурам:

  1. Создайте файл `access_control.yaml` и добавьте в него следующее содержимое:

     ```yaml
     procedures:
       # Правило 1
       - privileges: [<список_разрешений>]
         catalog:
           name_regexp: <регулярное_выражение>
         schema:
           names:
             any: [<список_имен_схем>]
           name_regexp: <регулярное_выражение>
         procedure:
           names:
             any: [<список_имен_процедур>]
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

     * `procedures` — список правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

     * `privileges` — разрешенные действия над процедурами:
       * `EXECUTE` — разрешен вызов процедуры.

       {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

     * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

       * `catalog` — каталоги, задаваемые с помощью параметра `name_regexp` (регулярное выражение для имен каталогов).

         Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

       * `schema` — схемы, задаваемые одним из параметров:
         * `names` — список имен схем.
         * `name_regexp` — регулярное выражение для имен схем.

         Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

       * `procedure` — процедуры, задаваемые одним из параметров:
         * `names` — список имен процедур.
         * `name_regexp` — регулярное выражение для имен процедур.

         Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

       {% note info %}

       В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

       {% endnote %}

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

  1. Добавьте в конфигурационный файл ресурс `yandex_trino_access_control`, содержащий список правил `procedures`.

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
       procedures = [
         # Правило 1
         {
           privileges    = ["<список_разрешений>"]
           catalog       = {
             ids         = [
               yandex_trino_catalog.<имя_каталога_1>.id,
               yandex_trino_catalog.<имя_каталога_2>.id,
               ...
               yandex_trino_catalog.<имя_каталога_n>.id
             ]
             name_regexp = "<регулярное_выражение>"
           }
           schema        = {
             names       = ["<список_имен_схем>"]
             name_regexp = "<регулярное_выражение>"
           }
           procedure     = {
             names       = ["<список_имен_процедур>"]
             name_regexp = "<регулярное_выражение>"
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

     * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

     * `privileges` — разрешенные действия над процедурами:
       * `EXECUTE` — разрешен вызов процедуры.

       {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

     * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

       * `catalog` — каталоги, задаваемые одним из параметров:
         * `ids` — список идентификаторов каталогов. Указанные каталоги должны создаваться в том же манифесте.
         * `name_regexp` — регулярное выражение для имен каталогов.

         Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

       * `schema` — схемы, задаваемые одним из параметров:
         * `names` — список имен схем.
         * `name_regexp` — регулярное выражение для имен схем.

         Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

       * `procedure` — процедуры, задаваемые одним из параметров:
         * `names` — список имен процедур.
         * `name_regexp` — регулярное выражение для имен процедур.

         Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

       {% note info %}

       В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

       {% endnote %}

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
            "procedures": [
              {
                "privileges": [
                  "<разрешенное_действие>"
                ],
                "schema": {
                  "names": {
                    "any": [
                      "<имя_схемы>"
                    ]
                  }
                },
                "procedure": {
                  "names": {
                    "any": [
                      "<имя_процедуры>"
                    ]
                  }
                },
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

      * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

      * `privileges` — разрешенные действия над процедурами:
        * `EXECUTE` — разрешен вызов процедуры.

        {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

      * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

        * `catalog` — каталоги, задаваемые одним из параметров:
          * `names` — список имен каталогов. Каталоги должны создаваться в этом же вызове метода REST API [create](../api-ref/Cluster/create.md) для ресурса [Cluster](../api-ref/Cluster/index.md).
          * `nameRegexp` — регулярное выражение для имен каталогов.

          Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

        * `schema` — схемы, задаваемые одним из параметров:
          * `names` — список имен схем.
          * `nameRegexp` — регулярное выражение для имен схем.

          Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

        * `procedure` — процедуры, задаваемые одним из параметров:
          * `names` — список имен процедур.
          * `nameRegexp` — регулярное выражение для имен процедур.

          Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

        {% note info %}

        В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

        {% endnote %}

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
            "procedures": [
              {
                "privileges": [
                  "<разрешенное_действие>"
                ],
                "schema": {
                  "names": {
                    "any": [
                      "<имя_схемы>"
                    ]
                  }
                },
                "procedure": {
                  "names": {
                    "any": [
                      "<имя_процедуры>"
                    ]
                  }
                },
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

      * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

      * `privileges` — разрешенные действия над процедурами:
        * `EXECUTE` — разрешен вызов процедуры.

        {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

      * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

        * `catalog` — каталоги, задаваемые одним из параметров:
          * `names` — список имен каталогов. Каталоги должны создаваться в этом же вызове gRPC API [ClusterService/Create](../api-ref/grpc/Cluster/create.md).
          * `name_regexp` — регулярное выражение для имен каталогов.

          Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

        * `schema` — схемы, задаваемые одним из параметров:
          * `names` — список имен схем.
          * `name_regexp` — регулярное выражение для имен схем.

          Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

        * `procedure` — процедуры, задаваемые одним из параметров:
          * `names` — список имен процедур.
          * `name_regexp` — регулярное выражение для имен процедур.

          Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

        {% note info %}

        В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

        {% endnote %}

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

{% note warning %}

Указанные в правилах имена процедур и схем не проверяются на валидность. Ошибка в имени процедуры или схемы приведет к некорректной работе правила.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите на имя нужного кластера.
  1. Перейдите в блок **{{ ui-key.yacloud.trino.ClusterView.RBACView.label_rbac-settings_o2F64 }}** → **{{ ui-key.yacloud.trino.label_rbac-procedure }}**.
  1. Чтобы добавить правило, нажмите кнопку **{{ ui-key.yacloud.trino.label_rbac-add-rule }}** и в открывшемся окне задайте параметры правила:

     1. {% include [description-console](../../_includes/managed-trino/description-console.md) %}

     1. {% include [users-console](../../_includes/managed-trino/users-console.md) %}

     1. {% include [groups-console](../../_includes/managed-trino/groups-console.md) %}

     1. (Опционально) В поле **{{ ui-key.yacloud.trino.label_rbac-procedure-privileges }}** выберите `EXECUTE`, чтобы разрешить вызов процедуры. Если привилегии не выбраны, правило запрещает выполнение любых действий над процедурами.

     1. (Опционально) Задайте полные имена процедур, к которым будет применяться правило, в формате `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Каждая часть имени задается с помощью отдельного поля.

        1. {% include [calatogs-description-ID-console](../../_includes/managed-trino/calatogs-description-ID-console.md) %}

        1. {% include [schemas-description-console](../../_includes/managed-trino/schemas-description-console.md) %}

        1. Выберите, в каком формате указать процедуры:
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name }}** — выберите имена процедур.
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-name-regexp }}** — введите регулярное выражение для имен процедур.
           * **{{ ui-key.yacloud.trino.rbac-catalog-match-by-empty }}** — в поле `<имя_процедуры>` может быть любое значение.

  1. При необходимости добавьте другие правила аналогичным образом.
  1. Чтобы отредактировать правило:
     1. В строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/pencil.svg).
     1. Измените параметры правила и нажмите кнопку **{{ ui-key.yacloud.common.update }}**.
  1. Чтобы удалить ненужное правило, в строке этого правила нажмите на значок ![trash-bin](../../_assets/console-icons/trash-bin.svg).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы задать правила доступа к процедурам:

  1. Если правила доступа еще не заданы, создайте файл `access_control.yaml` и добавьте в него следующее содержимое:

     ```yaml
     procedures:
       # Правило 1
       - privileges: [<список_разрешений>]
         catalog:
           ids:
             any: [<список_идентификаторов_каталогов>]
           names:
             any: [<список_имен_каталогов>]
           name_regexp: <регулярное_выражение>
         schema:
           names:
             any: [<список_имен_схем>]
           name_regexp: <регулярное_выражение>
         procedure:
           names:
             any: [<список_имен_процедур>]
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

     * `procedures` — список правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

     * `privileges` — разрешенные действия над процедурами:
       * `EXECUTE` — разрешен вызов процедуры.

       {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

     * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.
       * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
       * `names` — список имен каталогов. Указанные каталоги должны существовать.
       * `name_regexp` — регулярное выражение для имен каталогов.

         Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

       * `schema` — схемы, задаваемые одним из параметров:
         * `names` — список имен схем.
         * `name_regexp` — регулярное выражение для имен схем.

         Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

       * `procedure` — процедуры, задаваемые одним из параметров:
         * `names` — список имен процедур.
         * `name_regexp` — регулярное выражение для имен процедур.

         Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

       {% note info %}

       В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

       {% endnote %}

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

  1. Если правила доступа еще не заданы, добавьте ресурс `yandex_trino_access_control`, содержащий список правил `procedures`.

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
       procedures = [
         # Правило 1
         {
           privileges    = ["<список_разрешений>"]
           catalog       = {
             ids         = [
               yandex_trino_catalog.<имя_каталога_1>.id,
               yandex_trino_catalog.<имя_каталога_2>.id,
               ...
               yandex_trino_catalog.<имя_каталога_n>.id
             ]
             name_regexp = "<регулярное_выражение>"
           }
           schema        = {
             names       = ["<список_имен_схем>"]
             name_regexp = "<регулярное_выражение>"
           }
           procedure     = {
             names       = ["<список_имен_процедур>"]
             name_regexp = "<регулярное_выражение>"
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

     * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

     * `privileges` — разрешенные действия над процедурами:
       * `EXECUTE` — разрешен вызов процедуры.

       {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

     * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

       * `catalog` — каталоги, задаваемые одним из параметров:
         * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать или создаваться в том же манифесте.
         * `name_regexp` — регулярное выражение для имен каталогов.

         Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

       * `schema` — схемы, задаваемые одним из параметров:
         * `names` — список имен схем.
         * `name_regexp` — регулярное выражение для имен схем.

         Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

       * `procedure` — процедуры, задаваемые одним из параметров:
         * `names` — список имен процедур.
         * `name_regexp` — регулярное выражение для имен процедур.

         Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

       {% note info %}

       В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

       {% endnote %}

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
        "updateMask": "trino.accessControl.procedures",
        "trino": {
          "accessControl": {
            "procedures": [
              {
                "privileges": [
                  "<разрешенное_действие>"
                ],
                "schema": {
                  "names": {
                    "any": [
                      "<имя_схемы>"
                    ]
                  }
                },
                "procedure": {
                  "names": {
                    "any": [
                      "<имя_процедуры>"
                    ]
                  }
                },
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

      * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

      * `privileges` — разрешенные действия над процедурами:
        * `EXECUTE` — разрешен вызов процедуры.

        {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

      * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

        * `catalog` — каталоги, задаваемые одним из параметров:
          * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
          * `names` — список имен каталогов. Указанные каталоги должны существовать.
          * `nameRegexp` — регулярное выражение для имен каталогов.

          Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

        * `schema` — схемы, задаваемые одним из параметров:
          * `names` — список имен схем.
          * `nameRegexp` — регулярное выражение для имен схем.

          Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

        * `procedure` — процедуры, задаваемые одним из параметров:
          * `names` — список имен процедур.
          * `nameRegexp` — регулярное выражение для имен процедур.

          Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

        {% note info %}

        В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

        {% endnote %}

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
            "trino.access_control.procedures"
          ]
        },
        "trino": {
          "access_control": {
            "procedures": [
              {
                "privileges": [
                  "<разрешенное_действие>"
                ],
                "schema": {
                  "names": {
                    "any": [
                      "<имя_схемы>"
                    ]
                  }
                },
                "procedure": {
                  "names": {
                    "any": [
                      "<имя_процедуры>"
                    ]
                  }
                },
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

      * `procedures` — список блоков правил для процедур. Все параметры правила являются опциональными: `privileges`, `catalog`, `schema`, `procedure`, `groups`, `users` и `description`.

      * `privileges` — разрешенные действия над процедурами:
        * `EXECUTE` — разрешен вызов процедуры.

        {% include notitle [procedures-privileges](../../_includes/managed-trino/access-control-src.md#procedures-privileges) %}

      * `catalog`, `schema` и `procedure` — совместно определяют процедуры, к которым будет применяться правило. Каждый из параметров является опциональным.

        * `catalog` — каталоги, задаваемые одним из параметров:
          * `ids` — список идентификаторов каталогов. Указанные каталоги должны существовать.
          * `names` — список имен каталогов. Указанные каталоги должны существовать.
          * `name_regexp` — регулярное выражение для имен каталогов.

          Если блок `catalog` не указан, это равносильно регулярному выражению `.*`.

        * `schema` — схемы, задаваемые одним из параметров:
          * `names` — список имен схем.
          * `name_regexp` — регулярное выражение для имен схем.

          Если блок `schema` не указан, это равносильно регулярному выражению `.*`.

        * `procedure` — процедуры, задаваемые одним из параметров:
          * `names` — список имен процедур.
          * `name_regexp` — регулярное выражение для имен процедур.

          Если блок `procedure` не указан, это равносильно регулярному выражению `.*`.

        {% note info %}

        В {{ mtr-name }} полное имя процедуры формируется по шаблону `<имя_каталога>.<имя_схемы>.<имя_процедуры>`. Правило применяется к процедуре, только если ее полное имя соответствует всем заданным параметрам.

        {% endnote %}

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

## Пример назначения правил доступа к процедурам {#example}

Допустим, вам нужно настроить правила доступа к пользовательским процедурам в кластере {{ TR }}:

1. Запретить любые действия над процедурами пользователю с идентификатором `banned_user_id`.
1. Разрешить пользователям из группы с идентификатором `admins_group_id` вызывать процедуры.
1. Запретить любые действия над процедурами всем остальным пользователям.

{% list tabs group=instructions %}

- CLI {#cli}

  Файл `access_control.yaml` для такого набора правил выглядит так:

  ```yaml
  procedures:
    - users:
        - banned_user_id

    - groups:
        - admins_group_id
      privileges:
        - EXECUTE
  ```

- {{ TF }} {#tf}

  Конфигурационный файл для такого набора правил выглядит так:

  ```hcl
  resource "yandex_trino_access_control" "trino_access_control" {
    ...
    cluster_id  = <идентификатор_кластера>
    procedures = [
      {
        users         = ["banned_user_id"]
      },
      {
        groups        = ["admins_group_id"]
        privileges    = ["EXECUTE"]
      },
    ]
    ...
  }
  ```

- REST API {#api}

  Файл `body.json` для такого набора правил выглядит так:

  ```json
  {
    "updateMask": "trino.accessControl.procedures",
    "trino": {
      "accessControl": {
        "procedures": [
          {
            "users": [
              "banned_user_id"
            ]
          },
          {
            "groups": [
              "admins_group_id"
            ],
            "privileges": [
              "EXECUTE"
            ]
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
        "trino.access_control.procedures"
      ]
    },
    "trino": {
      "access_control": {
        "procedures": [
          {
            "users": [
              "banned_user_id"
            ]
          },
          {
            "groups": [
              "admins_group_id"
            ],
            "privileges": [
              "EXECUTE"
            ]
          }
        ]
      }
    }
  }
  ```

{% endlist %}
