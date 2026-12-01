---
title: Создание кластера {{ TR }}
description: Каждый кластер {{ mtr-name }} состоит из набора компонентов {{ TR }}, каждый из которых может быть представлен в нескольких экземплярах. Экземпляры могут находиться в разных зонах доступности.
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

Каждый [кластер](../../glossary/cluster.md) {{ mtr-name }} состоит из набора компонентов {{ TR }}: [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers), которые могут быть представлены в нескольких экземплярах.

## Роли для создания кластера {#roles}

Для создания кластера {{ mtr-name }} вашему аккаунту в {{ yandex-cloud }} нужны роли:

* [managed-trino.editor](../security.md#managed-trino-editor) — чтобы создать кластер;
* [{{ roles-vpc-user }}](../../vpc/security/index.md#vpc-user) — чтобы работать с [сетью](../../vpc/concepts/network.md#network) кластера;
* [{{ roles-logging-reader }}](../../logging/migration-to-monium.md) — чтобы просматривать логи кластера;
* [logging.editor](../../logging/migration-to-monium.md) — чтобы управлять настройками логирования кластера;
* [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) — чтобы привязать сервисный аккаунт к кластеру.

[Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должны быть назначены роли `managed-trino.integrationProvider` и `storage.editor`. Это даст кластеру нужные права для работы с пользовательскими ресурсами. Подробнее в разделе [Имперсонация](../concepts/impersonation.md).

О назначении ролей читайте в [документации {{ iam-full-name }}](../../iam/operations/roles/grant.md).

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

            Сервисному аккаунту должны быть назначены роли `managed-trino.integrationProvider` и `storage.editor`.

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
    1. (Опционально) В блоке **{{ ui-key.yacloud.trino.section_resource-management }}** задайте [конфигурацию ресурсных групп](../concepts/access-control.md). Подробнее в разделе [{#T}](manage-resource-groups.md).
    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}**:

        1. (Опционально) Включите защиту от удаления кластера.
        1. (Опционально) Выберите время [технического обслуживания](../concepts/maintenance.md) кластера:

            {% include [Maintenance window](../../_includes/mdb/console/maintenance-window-description.md) %}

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

        1. (Опционально) Настройте логирование:

            1. Включите настройку **{{ ui-key.yacloud.logging.field_logging }}**.
            1. Выберите место записи логов:

                * **{{ ui-key.yacloud.common.folder }}** — выберите каталог из списка. Логи будут записываться в лог-группу по умолчанию выбранного каталога.
                * **{{ ui-key.yacloud.logging.label_group }}** — выберите [лог-группу](../../logging/migration-to-monium.md) из списка или создайте новую.

            1. Выберите **{{ ui-key.yacloud.logging.label_minlevel }}** из списка.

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

    1. Укажите параметры кластера в команде создания (в примере приведены не все доступные параметры):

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
            * `minCount` — минимальное количество воркеров для автоматического масштабирования.
            * `maxCount` — максимальное количество воркеров для автоматического масштабирования.

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            Укажите либо фиксированное количество воркеров (`count`), либо минимальное и максимальное количество воркеров (`minCount`, `maxCount`) для автоматического масштабирования.

        * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

            Включенная защита от удаления не помешает подключиться к кластеру вручную и удалить его.

        * `--trusted-certs-from-files` — список путей к сертификатам, разделенных запятой.

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

           {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

    1. Чтобы включить отправку логов {{ TR }} в сервис [{{ cloud-logging-full-name }}](../../logging/migration-to-monium.md), задайте параметры логирования:

        ```bash
        {{ yc-mdb-tr }} cluster create <имя_кластера> \
           ...
           --log-enabled \
           --log-folder-id <идентификатор_каталога> \
           --log-min-level <уровень_логирования>
        ```

        Где:

        * `--log-enabled` — включает логирование.
        * `--log-folder-id` — идентификатор каталога. Логи будут записываться в [лог-группу](../../logging/migration-to-monium.md) по умолчанию для этого каталога.
        * `--log-group-id` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

            Вы можете указать только один из параметров: `--log-folder-id` или `--log-group-id`.

        * `--log-min-level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.

    1. Чтобы включить политику [отказоустойчивого выполнения запросов](../concepts/retry-policy.md), задайте параметры:

        ```bash
        {{ yc-mdb-tr }} cluster create <имя_кластера> \
           ...
           --retry-policy-enabled \
           --retry-policy \
           --retry-policy-additional-properties <список_дополнительных_параметров_политики_перезапросов> \
           --retry-policy-exchange-manager-service-s3 \
           --retry-policy-exchange-manager-s3-bucket <имя_пользовательского_бакета> \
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
        {{ yc-mdb-tr }} cluster create <имя_кластера> \
           ...
           --query-properties <список_настроек>
        ```

        Где:

        * `--query-properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `<ключ>=<значение>`.

          Подробнее о [настройках выделения ресурсов кластера для запросов]({{ tr.docs }}/admin/properties-resource-management.html) и о [настройках выполнения запросов]({{ tr.docs }}/admin/properties-query-management.html).

    1. Чтобы настроить время [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), передайте нужное значение в параметре `--maintenance-window`:

        ```bash
        {{ yc-mdb-tr }} cluster create <имя_кластера> \
           ...
           --maintenance-window type=<тип_технического_обслуживания>,`
                               `day=<день_недели>,`
                               `hour=<порядковый_номер_часового_интервала> \
        ```

        Где `type` — тип технического обслуживания:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

    1. Чтобы задать [правила доступа к объектам кластера](../concepts/access-control.md), создайте файл `access_control.yaml` с описанием правил и передайте его имя в параметре `--access-control-from-file`:

        ```bash
        {{ yc-mdb-tr }} cluster create <имя_кластера> \
           ...
           --access-control-from-file access_control.yaml
        ```

       Подробнее в разделе [{#T}](../operations/access-control.md).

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

    1. Чтобы включить отправку логов {{ TR }} в сервис [{{ cloud-logging-full-name }}](../../logging/migration-to-monium.md), добавьте к описанию кластера блок `logging`:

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
          "labels": { <список_меток> },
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
                  "serviceS3": {},
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additionalProperties": {<дополнительные_параметры_хранилища>}
              },
              "additionalProperties": {<дополнительные_параметры_перезапросов>}
            },
            "version": "<версия>",
            "resourceManagement": {
              "query": {
                "properties": {
                  <настройки_выполнения_запросов>,
                  <настройки_выделения_ресурсов_кластера_для_запросов>
                }
              }
            },
            "tls": {
              "trustedCertificates": [ <список_сертификатов> ]
            },
            "accessControl": { <конфигурация_правил_доступа> }
          },
          "network": {
            "subnetIds": [ <список_идентификаторов_подсетей> ],
            "securityGroupIds": [ <список_идентификаторов_групп_безопасности> ],
            "privateAccess": {
              "enabled": "<включить_приватный_доступ_к_кластеру>"
            }
          },
          "deletionProtection": "<защита_от_удаления>",
          "serviceAccountId": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": "<использование_логирования>",
            "folderId": "<идентификатор_каталога>",
            "minLevel": "<уровень_логирования>"
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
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

            * `accessControl` — конфигурация [правил доступа к объектам кластера](../concepts/access-control.md). Подробнее в разделе [{#T}](../operations/access-control.md).

        * `network` — сетевые настройки:

            * `subnetIds` — список идентификаторов подсетей.
            * `securityGroupIds` — список идентификаторов групп безопасности.
            * `privateAccess.enabled` — приватный доступ к кластеру: `true` или `false`. Включите этот параметр, чтобы кластер был доступен только через [сервисное подключение](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletionProtection` — позволяет включить защиту кластера от непреднамеренного удаления. Возможные значения: `true` или `false`.

            Включенная защита от удаления не помешает подключиться к кластеру вручную и удалить его.

        * `serviceAccountId` — идентификатор сервисного аккаунта.
        * `logging` — параметры логирования:

            * `enabled` — позволяет включить логирование. Логи, сгенерированные компонентами {{ TR }}, будут отправляться в {{ cloud-logging-full-name }}. Возможные значения: `true` или `false`.
            * `minLevel` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`.
            * `folderId` — идентификатор каталога. Логи будут записываться в [лог-группу](../../logging/migration-to-monium.md) по умолчанию для этого каталога.
            * `logGroupId` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

            Укажите один из двух параметров: `folderId` либо `logGroupId`.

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
          "labels": { <список_меток> },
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
                  "service_s3": "",
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additional_properties": {<дополнительные_параметры_хранилища>}
              },
              "additional_properties": {<дополнительные_параметры_перезапросов>}
            },
            "version": "<версия>",
            "resource_management": {
              "query": {
                "properties": {
                  <настройки_выполнения_запросов>,
                  <настройки_выделения_ресурсов_кластера_для_запросов>
                }
              }
            },
            "tls": {
              "trusted_certificates": [ <список_сертификатов> ]
            },
            "access_control": { <конфигурация_правил_доступа> }
          },
          "network": {
            "subnet_ids": [ <список_идентификаторов_подсетей> ],
            "security_group_ids": [ <список_идентификаторов_групп_безопасности> ],
            "private_access": {
              "enabled": "<включить_приватный_доступ_к_кластеру>"
            }
          },
          "deletion_protection": "<защита_от_удаления>",
          "service_account_id": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": "<использование_логирования>",
            "folder_id": "<идентификатор_каталога>",
            "min_level": "<уровень_логирования>"
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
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

            * `access_control` — конфигурация [правил доступа к объектам кластера](../concepts/access-control.md). Подробнее в разделе [{#T}](../operations/access-control.md).

        * `network` — сетевые настройки:

            * `subnet_ids` — список идентификаторов подсетей.
            * `security_group_ids` — список идентификаторов групп безопасности.
            * `private_access.enabled` — приватный доступ к кластеру: `true` или `false`. Включите этот параметр, чтобы кластер был доступен только через [сервисное подключение](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletion_protection` — позволяет включить защиту кластера от непреднамеренного удаления. Возможные значения: `true` или `false`.

            Включенная защита от удаления не помешает подключиться к кластеру вручную и удалить его.

        * `service_account_id` — идентификатор сервисного аккаунта.
        * `logging` — параметры логирования:

            * `enabled` — позволяет включить логирование. Логи, сгенерированные компонентами {{ TR }}, будут отправляться в {{ cloud-logging-full-name }}. Возможные значения: `true` или `false`.
            * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`.
            * `folder_id` — идентификатор каталога. Логи будут записываться в [лог-группу](../../logging/migration-to-monium.md) по умолчанию для этого каталога.
            * `log_group_id` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

            Укажите один из двух параметров: `folder_id` либо `log_group_id`.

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
