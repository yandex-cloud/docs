---
title: Создание кластера {{ TR }}
description: Как создать кластер {{ mtr-name }}, настроить координатор и выбрать способ масштабирования воркеров.
keywords:
  - создание кластера {{ TR }}
  - кластер {{ TR }}
  - '{{ TR }}'
alternate:
  - href: ru/managed-trino/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Создание кластера {{ TR }}

Каждый [кластер](../../glossary/cluster.md) {{ mtr-name }} состоит из набора компонентов {{ TR }}: [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers). В кластере один координатор. Количество воркеров зависит от [настроек масштабирования](../concepts/index.md#workers).

## Роли для создания кластера {#roles}

Для создания кластера {{ mtr-name }} вашему аккаунту в {{ yandex-cloud }} нужны роли:

* [managed-trino.editor](../security.md#managed-trino-editor) — чтобы создать кластер;
* [{{ roles-vpc-user }}](../../vpc/security/index.md#vpc-user) — чтобы работать с [сетью](../../vpc/concepts/network.md#network) кластера;
* [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) — чтобы привязать сервисный аккаунт к кластеру.

[Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера назначьте роль [managed-trino.integrationProvider](../security.md#managed-trino-integrationProvider) на каталог {{ yandex-cloud }}, в котором создаете кластер. Эта роль позволяет отправлять метрики и логи в {{ monium-name }}.

Если для [Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage) вы используете собственный бакет {{ objstorage-name }}, назначьте сервисному аккаунту роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет. Для служебного бакета эта роль не нужна. Права для других интеграций перечислены в разделе [Имперсонация](../concepts/impersonation.md).

О назначении ролей читайте в [документации {{ iam-full-name }}](../../iam/operations/roles/grant.md).

{% include [logging-roles](../../_includes/managed-trino/logging-roles.md) %}

## Создать кластер {#create-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер {{ mtr-name }}.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_base }}**:

        1. Задайте имя кластера. Имя должно быть уникальным в рамках каталога.
        1. (Опционально) Введите описание кластера.
        1. (Опционально) Создайте [метки](../../resource-manager/concepts/labels.md):

            1. Нажмите кнопку **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
            1. Введите метку в формате `ключ: значение`.
            1. Нажмите **Enter**.

        1. Выберите существующий [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) или [создайте новый](../../iam/operations/sa/create.md).

            Чтобы создать новый сервисный аккаунт, нужна роль [iam.serviceAccounts.admin](../../iam/security/index.md#iam-serviceAccounts-admin) на каталог. Проверьте [роли выбранного сервисного аккаунта](#roles).

        1. Выберите [версию {{ TR }}](../concepts/versions.md#available-versions).

            {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network-settings }}**:

        1. Выберите [сеть](../../vpc/operations/network-create.md), [подсеть](../../vpc/operations/subnet-create.md) и [группу безопасности](../../vpc/concepts/security-groups.md) для кластера.
        1. (Опционально) Включите параметр **{{ ui-key.yacloud.trino.label_private-access }}**, чтобы кластер был доступен только через [сервисное подключение](../concepts/network.md#private-endpoint).

            {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

    1. (Опционально) В блоке **Политика перезапросов** задайте параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md):

        {% note warning %}

        Настройка влияет на производительность запросов.

        {% endnote %}

        1. Выберите **Тип объекта для перезапроса**:

           * **Задача** — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
           * **Запрос** — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

        1. (Опционально) В поле **Параметры перезапросов** задайте дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).
        1. (Опционально) В поле **{{ ui-key.yacloud.trino.field_retry-storage-properties }}** задайте дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).
        1. Выберите **{{ ui-key.yacloud.trino.field_retry-storage-type }}** для Exchange Manager:

            * `serviceS3` — служебный бакет на стороне {{ mtr-name }}.
            * `s3` — пользовательский [бакет {{ objstorage-name }}](../../storage/concepts/bucket.md). В поле **{{ ui-key.yacloud.trino.field_retry-storage-s3-bucket }}** укажите имя бакета. [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

            Подробнее о типах хранилища в разделе [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

    1. Задайте конфигурацию [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers).

        {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

    1. (Опционально) В блоке **{{ ui-key.yacloud.trino.title_catalogs }}** добавьте [каталоги Trino](../concepts/index.md#catalog). Вы можете сделать это как при создании кластера, так и позже. Подробнее в разделе [Создание каталога {{ TR }}](catalog-create.md).
    1. (Опционально) В блоке **{{ ui-key.yacloud.trino.ClusterView.RBACView.label_rbac-settings_o2F64 }}** задайте [правила доступа к объектам кластера](../concepts/access-control.md). Подробнее в разделе [{#T}](../operations/access-control.md).
    1. (Опционально) В блоке **{{ ui-key.yacloud.trino.section_resource-management }}** задайте [конфигурацию ресурсных групп](../concepts/resource-groups.md). Подробнее в разделе [{#T}](manage-resource-groups.md).
    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}**:

        1. (Опционально) Включите защиту от удаления кластера. Защита кластера от удаления не распространяется на данные в подключенных источниках.
        1. (Опционально) Выберите время [технического обслуживания](../concepts/maintenance.md) кластера:

            {% include [Maintenance window](../../_includes/mdb/console/maintenance-windows.md) %}

        1. (Опционально) Задайте параметры [TLS](../../glossary/tls.md).

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

           Загрузите один или несколько пользовательских сертификатов в PEM-формате:

           * самоподписанный сертификат;
           * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов. Сертификат вместе с цепочкой сертификатов необходимо загружать в одном поле.

              {% cut "Пример" %}

              ```text
              -----BEGIN CERTIFICATE-----
              <сертификат>
              -----END CERTIFICATE-----
              -----BEGIN CERTIFICATE-----
              <промежуточный_сертификат_1>
              -----END CERTIFICATE-----
              ...
              -----BEGIN CERTIFICATE-----
              <промежуточный_сертификат_n>
              -----END CERTIFICATE-----
              -----BEGIN CERTIFICATE-----
              <корневой_сертификат>
              -----END CERTIFICATE-----
              ```

              {% endcut %}

           {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

        1. (Опционально) Чтобы настроить отправку логов в {{ monium-name }}, воспользуйтесь вкладкой {{ TF }}, REST API или gRPC API.

    1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы создать кластер {{ mtr-name }}:

    1. Проверьте, есть ли в каталоге подсети для хостов кластера:

        ```bash
        yc vpc subnet list
        ```

        Если ни одной подсети в каталоге нет, [создайте нужные подсети](../../vpc/operations/subnet-create.md) в сервисе {{ vpc-short-name }}.

    1. Посмотрите описание команды CLI для создания кластера:

        ```bash
        {{ yc-mdb-tr }} cluster create --help
        ```

    1. Подготовьте команду создания кластера. Если нужны дополнительные настройки, добавьте параметры из следующих примеров в эту же команду.

        ```bash
        {{ yc-mdb-tr }} cluster create \
           --name <имя_кластера> \
           --version <версия> \
           --service-account-id <идентификатор_сервисного_аккаунта> \
           --subnet-ids <список_идентификаторов_подсетей> \
           --security-group-ids <список_идентификаторов_групп_безопасности> \
           --private-access \
           --coordinator resource-preset-id=<класс_вычислительных_ресурсов> \
           --worker resource-preset-id=<класс_вычислительных_ресурсов>,count=<количество_воркеров> \
           --deletion-protection \
           --trusted-certs-from-files <список_путей_к_сертификатам>
        ```

        Где:

        * `--name` — имя кластера. Оно должно быть уникальным в рамках каталога.
        * `--version` — версия {{ TR }}.

          {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

        * `--service-account-id` — идентификатор сервисного аккаунта.
        * `--subnet-ids` — список идентификаторов подсетей.
        * `--security-group-ids` — список идентификаторов групп безопасности.
        * `--private-access` — приватный доступ к кластеру. Используйте этот параметр, чтобы кластер был доступен только через [сервисное подключение](../concepts/network.md#private-endpoint).

          {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `--coordinator` — конфигурация [координатора](../concepts/index.md#coordinator):

            * `resource-preset-id` — [класс вычислительных ресурсов](../concepts/instance-types.md) координатора.

        * `--worker` — конфигурация [воркера](../concepts/index.md#workers):

            * `resource-preset-id` — [класс вычислительных ресурсов](../concepts/instance-types.md) воркера.
            * `count` — фиксированное количество воркеров.

            Чтобы настроить автоматическое масштабирование, вместо `count` укажите минимальное (`min-count`) и максимальное (`max-count`) количество воркеров:

            ```bash
            --worker resource-preset-id=<класс_вычислительных_ресурсов>,min-count=<минимальное_количество_воркеров>,max-count=<максимальное_количество_воркеров>
            ```

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

        * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `--trusted-certs-from-files` — список путей к сертификатам, разделенных запятой.

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

           {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

    1. Чтобы включить политику [отказоустойчивого выполнения запросов](../concepts/retry-policy.md), задайте параметры:

        ```bash
        {{ yc-mdb-tr }} cluster create \
          --name <имя_кластера> \
          --service-account-id <идентификатор_сервисного_аккаунта> \
          --subnet-ids <идентификатор_подсети> \
          --coordinator resource-preset-id=<класс_хостов> \
          --worker resource-preset-id=<класс_хостов>,count=1 \
           --retry-policy-enabled \
           --retry-policy <тип_объекта_для_перезапроса> \
           --retry-policy-additional-properties <список_дополнительных_параметров_политики_перезапросов> \
           --retry-policy-exchange-manager-service-s3 \
           --retry-policy-exchange-manager-additional-properties <список_дополнительных_параметров_хранилища>
        ```

        Где:

        * `--retry-policy-enabled` — включает политику перезапросов.
        * `--retry-policy` — способ повторного выполнения запросов. Возможные значения:

            * `task` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
            * `query` — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

        * `--retry-policy-additional-properties` — дополнительные параметры повторного выполнения запросов в формате `<ключ>=<значение>`. Подробнее о параметрах в [документации {{ TR }}]({{ tr.docs }}/admin/fault-tolerant-execution.html#advanced-configuration).
        * Параметры хранилища для Exchange Manager. Укажите один из двух параметров:

            * `--retry-policy-exchange-manager-service-s3` — использовать служебный бакет на стороне {{ mtr-name }}.
            * `--retry-policy-exchange-manager-s3-bucket` — использовать пользовательский [бакет {{ objstorage-name }}](../../storage/concepts/bucket.md). Укажите имя бакета. [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

            Подробнее о типах хранилища в разделе [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

        * `--retry-policy-exchange-manager-additional-properties` — дополнительные параметры хранилища в формате `<ключ>=<значение>`. Подробнее о параметрах в [документации {{ TR }}]({{ tr.docs }}/admin/fault-tolerant-execution.html#id1).

    1. Чтобы добавить настройки выполнения запросов и выделения ресурсов для запросов, задайте параметр:

        ```bash
        {{ yc-mdb-tr }} cluster create \
          --name <имя_кластера> \
          --service-account-id <идентификатор_сервисного_аккаунта> \
          --subnet-ids <идентификатор_подсети> \
          --coordinator resource-preset-id=<класс_хостов> \
          --worker resource-preset-id=<класс_хостов>,count=1 \
           --query-properties <список_настроек>
        ```

        Где:

        * `--query-properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `<ключ>=<значение>`.

          Подробнее о [настройках выделения ресурсов кластера для запросов]({{ tr.docs }}/admin/properties-resource-management.html) и о [настройках выполнения запросов]({{ tr.docs }}/admin/properties-query-management.html).

    1. Чтобы настроить время [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), передайте нужное значение в параметре `--maintenance-window`:

        ```bash
        {{ yc-mdb-tr }} cluster create \
          --name <имя_кластера> \
          --service-account-id <идентификатор_сервисного_аккаунта> \
          --subnet-ids <идентификатор_подсети> \
          --coordinator resource-preset-id=<класс_хостов> \
          --worker resource-preset-id=<класс_хостов>,count=1 \
           --maintenance-window type=weekly,day=<день_недели>,hour=<порядковый_номер_часового_интервала>
        ```

        Где `type` — тип технического обслуживания:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

    1. Чтобы задать [правила доступа к объектам кластера](../concepts/access-control.md), создайте файл `access_control.yaml` с описанием правил и передайте его имя в параметре `--access-control-from-file`:

        ```bash
        {{ yc-mdb-tr }} cluster create \
          --name <имя_кластера> \
          --service-account-id <идентификатор_сервисного_аккаунта> \
          --subnet-ids <идентификатор_подсети> \
          --coordinator resource-preset-id=<класс_хостов> \
          --worker resource-preset-id=<класс_хостов>,count=1 \
           --access-control-from-file access_control.yaml
        ```

        Подробнее в разделе [{#T}](../operations/access-control.md).

    1. Выполните подготовленную команду.
    1. [Запросите список кластеров](cluster-list.md#list-clusters). Когда кластер будет готов к работе, в столбце `STATUS` появится значение `RUNNING`, а в столбце `HEALTH` — `ALIVE`.

- {{ TF }} {#tf}

    {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../_includes/terraform-install.md) %}

    Чтобы создать кластер {{ mtr-name }}:

    1. Опишите в конфигурационном файле создаваемые ресурсы:

        * Кластер {{ mtr-name }} — описание кластера.

        * Каталог {{ mtr-name }} — описание каталога.

        * {% include [Terraform network description](../../_includes/mdb/terraform/network.md) %}

        * {% include [Terraform subnet description](../../_includes/mdb/terraform/subnet.md) %}

        {% include [Terraform cluster parameters description](../../_includes/managed-trino/terraform/cluster-parameters.md) %}

        {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

    1. Чтобы создать в кластере [каталоги {{ TR }}](../concepts/index.md#catalog), добавьте в конфигурационный файл нужное количество ресурсов `yandex_trino_catalog`. Вы можете сделать это как при создании кластера, так и позже. Подробнее в разделе [Создание каталога {{ TR }}](catalog-create.md).

    1. Чтобы включить отправку логов {{ TR }} в {{ monium-name }}, добавьте к описанию кластера блок `logging`:

        {% include [Terraform logging parameters description](../../_includes/managed-trino/terraform/logging-parameters.md) %}

    1. Чтобы включить политику [отказоустойчивого выполнения запросов](../concepts/retry-policy.md), добавьте к описанию кластера блок `retry_policy`:

        {% include [Terraform retry policy parameters description](../../_includes/managed-trino/terraform/retry-policy-parameters.md) %}

    1. Чтобы задать настройки выполнения запросов и выделения ресурсов для запросов, добавьте к описанию кластера блок `query_properties`:

        {% include [Terraform query properties description](../../_includes/managed-trino/terraform/query-properties.md) %}

    1. Чтобы настроить время [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), добавьте к описанию кластера блок `maintenance_window`:

        {% include [Terraform maintenance window parameters description](../../_includes/managed-trino/terraform/maintenance-window-parameters.md) %}

    1. Задайте параметры [TLS](../../glossary/tls.md):

       {% include [tls description](../../_includes/managed-trino/terraform/tls.md) %}

    1. Чтобы задать [правила доступа к объектам кластера](../concepts/access-control.md), добавьте к описанию кластера ресурс `yandex_trino_access_control`, содержащий список правил. Подробнее в разделе [{#T}](../operations/access-control.md).

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

    Подробная информация о ресурсах, которые вы можете создать с помощью {{ TF }}, в [документации провайдера]({{ tf-provider-mtr }}).

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

       {% note info %}

       В примере приведены не все доступные параметры. Полный список параметров приведен в [документации по API](../api-ref/Cluster/create.md#yandex.cloud.trino.v1.CreateClusterRequest).

       {% endnote %}

        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "description": "<описание_кластера>",
          "labels": {"<ключ>": "<значение>"},
          "trino": {
            "coordinatorConfig": {
              "resources": {
                "resourcePresetId": "<класс_вычислительных_ресурсов>"
              }
            },
            "workerConfig": {
              "resources": {
                "resourcePresetId": "<класс_вычислительных_ресурсов>"
              },
              "scalePolicy": {
                "autoScale": {
                  "minCount": "<минимальное_количество_экземпляров>",
                  "maxCount": "<максимальное_количество_экземпляров>"
                }
              }
            },
            "retryPolicy": {
              "policy": "<тип_объекта_для_перезапроса>",
              "exchangeManager": {
                "storage": {
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additionalProperties": {}
              },
              "additionalProperties": {}
            },
            "version": "<версия>",
            "resourceManagement": {
              "query": {
                "properties": {}
              }
            },
            "tls": {
              "trustedCertificates": ["<сертификат_pem>"]
            },
            "accessControl": {}
          },
          "network": {
            "subnetIds": ["<идентификатор_подсети>"],
            "securityGroupIds": ["<идентификатор_группы_безопасности>"],
            "privateAccess": {
              "enabled": "<включить_приватный_доступ_к_кластеру>"
            }
          },
          "deletionProtection": "<защита_от_удаления>",
          "serviceAccountId": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "monium": {},
            "minLevel": "<уровень_логирования>"
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```

        Где:

        * `folderId` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `description` — описание кластера.
        * `labels` — список меток. Метки задаются в формате `"<ключ>": "<значение>"`.
        * `trino` — конфигурация [компонентов](../concepts/index.md#cluster-architecture) кластера {{ TR }}.

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            * `coordinatorConfig` — конфигурация координатора.

               * `resources.resourcePresetId` — [класс вычислительных ресурсов](../concepts/instance-types.md) координатора.

            * `workerConfig` — конфигурация воркера.

               * `resources.resourcePresetId` — [класс вычислительных ресурсов](../concepts/instance-types.md) воркера.

               * `scalePolicy` — политика масштабирования воркеров:

                  * `fixedScale` — фиксированная политика масштабирования.

                     * `count` — количество воркеров.

                  * `autoScale` — автоматическая политика масштабирования.

                      * `minCount` — минимальное количество воркеров.
                      * `maxCount` — максимальное количество воркеров.

                  Укажите один из двух параметров: `fixedScale` либо `autoScale`.

            * `retryPolicy` — параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md).

               * `policy` — способ повторного выполнения запросов. Возможные значения:

                  * `TASK` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
                  * `QUERY` — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

               * `exchangeManager.storage` — тип бакета в качестве хранилища Exchange Manager. Укажите один из двух параметров:

                  * `serviceS3` — использовать служебный бакет на стороне {{ mtr-name }}. Оставьте объект пустым: `"serviceS3": {}`.
                  * `s3.bucket` — имя пользовательского [бакета {{ objstorage-name }}](../../storage/concepts/bucket.md). [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

                  Подробнее о типах хранилища в разделе [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

               * `exchangeManager.additionalProperties` — дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

               * `additionalProperties` — дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

            * `version` — версия {{ TR }}.

               {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

            * `resourceManagement.query.properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `ключ: значение`.

              Подробнее о [настройках выделения ресурсов кластера для запросов]({{ tr.docs }}/admin/properties-resource-management.html) и о [настройках выполнения запросов]({{ tr.docs }}/admin/properties-query-management.html).

            * `tls` — параметры [TLS](../../glossary/tls.md).

               {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

               * `trustedCertificates` — список сертификатов, разделенных запятой.

                  {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

               {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

            * `accessControl` — конфигурация [правил доступа к объектам кластера](../concepts/access-control.md). Чтобы задать правила при создании кластера, заполните этот объект по [инструкции](../operations/access-control.md).

        * `network` — сетевые настройки:

            * `subnetIds` — список идентификаторов подсетей.
            * `securityGroupIds` — список идентификаторов групп безопасности.
            * `privateAccess.enabled` — приватный доступ к кластеру. Укажите `true` или `false` без кавычек. Выберите `true`, чтобы кластер был доступен только через [сервисное подключение](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletionProtection` — защита кластера от непреднамеренного удаления. Укажите `true` или `false` без кавычек.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `serviceAccountId` — идентификатор сервисного аккаунта.
        * `logging` — параметры отправки логов в {{ monium-name }}:

            * `monium` — для отправки логов в кластер {{ monium-name }} по умолчанию укажите пустой объект `{}`.
            * `minLevel` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`.

        * `maintenanceWindow` — расписание окна [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание проводится в любое время.
            * `weeklyMaintenanceWindow` — техническое обслуживание проводится раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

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

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

       {% note info %}

       В примере приведены не все доступные параметры. Полный список параметров приведен в [документации по API](../api-ref/grpc/Cluster/create.md#yandex.cloud.trino.v1.CreateClusterRequest).

       {% endnote %}

        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "description": "<описание_кластера>",
          "labels": {"<ключ>": "<значение>"},
          "trino": {
            "coordinator_config": {
              "resources": {
                "resource_preset_id": "<класс_вычислительных_ресурсов>"
              }
            },
            "worker_config": {
              "resources": {
                "resource_preset_id": "<класс_вычислительных_ресурсов>"
              },
              "scale_policy": {
                "auto_scale": {
                  "min_count": "<минимальное_количество_экземпляров>",
                  "max_count": "<максимальное_количество_экземпляров>"
                }
              }
            },
            "retry_policy": {
              "policy": "<тип_объекта_для_перезапроса>",
              "exchange_manager": {
                "storage": {
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additional_properties": {}
              },
              "additional_properties": {}
            },
            "version": "<версия>",
            "resource_management": {
              "query": {
                "properties": {}
              }
            },
            "tls": {
              "trusted_certificates": ["<сертификат_pem>"]
            },
            "access_control": {}
          },
          "network": {
            "subnet_ids": ["<идентификатор_подсети>"],
            "security_group_ids": ["<идентификатор_группы_безопасности>"],
            "private_access": {
              "enabled": "<включить_приватный_доступ_к_кластеру>"
            }
          },
          "deletion_protection": "<защита_от_удаления>",
          "service_account_id": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "monium": {},
            "min_level": "<уровень_логирования>"
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```

        Где:

        * `folder_id` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `description` — описание кластера.
        * `labels` — список меток. Метки задаются в формате `"<ключ>": "<значение>"`.
        * `trino` — конфигурация [компонентов](../concepts/index.md#cluster-architecture) кластера {{ TR }}.

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            * `coordinator_config` — конфигурация координатора.

               * `resources.resource_preset_id` — [класс вычислительных ресурсов](../concepts/instance-types.md) координатора.

            * `worker_config` — конфигурация воркера.

               * `resources.resource_preset_id` — [класс вычислительных ресурсов](../concepts/instance-types.md) воркера.

               * `scale_policy` — политика масштабирования воркеров:

                   * `fixed_scale` — фиксированная политика масштабирования.

                      * `count` — количество воркеров.

                   * `auto_scale` — автоматическая политика масштабирования.

                      * `min_count` — минимальное количество воркеров.
                      * `max_count` — максимальное количество воркеров.

                    Укажите один из двух параметров: `fixed_scale` либо `auto_scale`.

            * `retry_policy` — параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md).

               * `policy` — способ повторного выполнения запросов. Возможные значения:

                  * `TASK` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
                  * `QUERY` — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

               * `exchange_manager.storage` — тип бакета в качестве хранилища Exchange Manager. Укажите один из двух параметров:

                  * `service_s3` — использовать служебный бакет на стороне {{ mtr-name }}. Оставьте значение пустым: `"service_s3": ""`.
                  * `s3.bucket` — имя пользовательского [бакета {{ objstorage-name }}](../../storage/concepts/bucket.md). [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

                  Подробнее о типах хранилища в разделе [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

               * `exchange_manager.additional_properties` — дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

               * `additional_properties` — дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации {{ TR }}](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

            * `version` — версия {{ TR }}.

               {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

            * `resource_management.query.properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `ключ: значение`.

              Подробнее о [настройках выделения ресурсов кластера для запросов]({{ tr.docs }}/admin/properties-resource-management.html) и о [настройках выполнения запросов]({{ tr.docs }}/admin/properties-query-management.html).

            * `tls` — параметры [TLS](../../glossary/tls.md).

               {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

               * `trusted_certificates` — список сертификатов, разделенных запятой.

                  {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

               {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

            * `access_control` — конфигурация [правил доступа к объектам кластера](../concepts/access-control.md). Чтобы задать правила при создании кластера, заполните этот объект по [инструкции](../operations/access-control.md).

        * `network` — сетевые настройки:

            * `subnet_ids` — список идентификаторов подсетей.
            * `security_group_ids` — список идентификаторов групп безопасности.
            * `private_access.enabled` — приватный доступ к кластеру. Укажите `true` или `false` без кавычек. Выберите `true`, чтобы кластер был доступен только через [сервисное подключение](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletion_protection` — защита кластера от непреднамеренного удаления. Укажите `true` или `false` без кавычек.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `service_account_id` — идентификатор сервисного аккаунта.
        * `logging` — параметры отправки логов в {{ monium-name }}:

            * `monium` — для отправки логов в кластер {{ monium-name }} по умолчанию укажите пустой объект `{}`.
            * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`.

        * `maintenance_window` — расписание окна [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание проводится в любое время.
            * `weekly_maintenance_window` — техническое обслуживание проводится раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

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

## Примеры {#examples}

{% list tabs group=instructions %}

- CLI {#cli}

    Создайте кластер {{ mtr-name }} с тестовыми характеристиками:

    * Имя — `mytr`.
    * Сервисный аккаунт — `ajev56jp96ji********`.
    * Подсеть — `{{ subnet-id }}`.
    * Группа безопасности — `{{ security-group }}`.
    * [Класс вычислительных ресурсов](../concepts/instance-types.md) координатора — `c4-m16`.
    * Четыре воркера с [классом вычислительных ресурсов](../concepts/instance-types.md) `c4-m16`.
    * Защита от непреднамеренного удаления.

    Выполните следующую команду:

    ```bash
    {{ yc-mdb-tr }} cluster create \
       --name mytr \
       --service-account-id ajev56jp96ji******** \
       --subnet-ids {{ subnet-id }} \
       --security-group-ids {{ security-group }} \
       --coordinator resource-preset-id=c4-m16 \
       --worker resource-preset-id=c4-m16,count=4 \
       --deletion-protection
    ```

- {{ TF }} {#tf}

    Создайте кластер {{ mtr-name }} и сеть для него с тестовыми характеристиками:

    * Имя — `mytr`.
    * Сервисный аккаунт — `ajev56jp96ji********`.
    * Сеть — `mtr-network`.
    * Подсеть — `mtr-subnet`. Зона доступности подсети — `ru-central1-a`, диапазон — `10.1.0.0/16`.
    * [Класс вычислительных ресурсов](../concepts/instance-types.md) координатора — `c4-m16`.
    * Четыре воркера с [классом вычислительных ресурсов](../concepts/instance-types.md) `c4-m16`.
    * Защита от непреднамеренного удаления.

    Конфигурационный файл для такого кластера выглядит так:

    ```hcl
    resource "yandex_trino_cluster" "mytr" {
      name                = "mytr"
      service_account_id  = "ajev56jp96ji********"
      deletion_protection = true
      subnet_ids          = [yandex_vpc_subnet.mtr-subnet.id]

      coordinator = {
        resource_preset_id = "c4-m16"
      }

      worker = {
        fixed_scale = {
          count = 4
        }
        resource_preset_id = "c4-m16"
      }
    }

    resource "yandex_vpc_network" "mtr-network" {
      name = "mtr-network"
    }

    resource "yandex_vpc_subnet" "mtr-subnet" {
      name           = "mtr-subnet"
      zone           = "ru-central1-a"
      network_id     = yandex_vpc_network.mtr-network.id
      v4_cidr_blocks = ["10.1.0.0/16"]
    }
    ```

{% endlist %}
