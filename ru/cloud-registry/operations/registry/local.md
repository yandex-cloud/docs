---
title: Создание локального реестра в {{ cloud-registry-full-name }}
description: Следуя данной инструкции, вы сможете создать локальный реестр в {{ cloud-registry-name }}.
alternate:
  - href: ru/cloud-registry/operations/registry/local.md
    type: text/markdown
    title: Markdown version
---

# Создать локальный реестр

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором хотите создать локальный реестр.
    1. [Перейдите]({{ link-console-main }}/link/cloud-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cloud-registry }}**.
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud.cloud-registry.title_registries }}**.
    1. В правом верхнем углу нажмите кнопку **{{ ui-key.yacloud.cloud-registry.action_registry-create }}**.
    1. Выберите формат реестра.
    1. В поле **Тип реестра** выберите `Local`.
    1. Если вы выбрали формат реестра:

        * `Docker`:

            1. Укажите политику неизменяемости артефактов:

                * `Disabled` — не использовать политику.
                * `Simple` — запретить перезаписывать артефакты.
                * `Full` — запретить перезаписывать артефакты, даже если артефакт удален.

            1. В блоке **Безопасность** включите опцию:

                {% include [scanning](../../../_includes/cloud-registry/scanning.md) %}

        * `Maven`, укажите политику версий:

            * `Mixed` — сочетание политик `Release` и `Snapshot` для гибкости.
            * `Release` — стабильные версии.
            * `Snapshot` — разработка с частыми обновлениями.

        * `Debian`, при необходимости настройте подпись метаданных реестра:

            Включите опцию **Подпись реестра** и укажите секрет [{{ lockbox-full-name }}](../../../lockbox/), содержащий GPG-ключ для подписи. Подробнее о подготовке GPG-ключа и создании секрета в разделе [{#T}](../debian/installation.md#prepare-gpg-key).

    1. {% include [private-endpoints](../../../_includes/cloud-registry/private-endpoints.md) %}

    1. {% include [registry-info](../../../_includes/cloud-registry/registry-info.md) %}

    1. Нажмите **{{ ui-key.yacloud.common.create }}**.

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

        * `signingGpgKeySecretId` — идентификатор секрета {{ lockbox-full-name }}, содержащего GPG-ключ для подписи метаданных. Поддерживается только для формата реестра `debian`. Подробнее о подготовке GPG-ключа и создании секрета в разделе [{#T}](../debian/installation.md#prepare-gpg-key).

        * {% include [private-endpoints-cli](../../../_includes/cloud-registry/private-endpoints-cli.md) %}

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

- {{ TF }} {#tf}

    {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../../_includes/terraform-install.md) %}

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
           * `signingGpgKeySecretId` — идентификатор секрета {{ lockbox-full-name }}, содержащего GPG-ключ для подписи метаданных. Поддерживается только для формата реестра `DEBIAN`. Подробнее о подготовке GPG-ключа и создании секрета в разделе [{#T}](../debian/installation.md#prepare-gpg-key).

           * {% include [private-endpoints-cli](../../../_includes/cloud-registry/private-endpoints-cli.md) %}

       Более подробная информация о параметрах ресурса `yandex_cloudregistry_registry` в [документации провайдера]({{ tf-provider-resources-link }}/cloudregistry_registry).

    1. Создайте реестр:

       {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Чтобы создать локальный реестр, воспользуйтесь методом REST API [create](../../api-ref/Registry/create.md) для ресурса [Registry](../../api-ref/Registry/index.md) или вызовом gRPC API [RegistryService/Create](../../api-ref/grpc/Registry/create.md).

    В поле `type` укажите `LOCAL`.

{% endlist %}
