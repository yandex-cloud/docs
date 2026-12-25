---
title: Как деактивировать пользователя в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете деактивировать пользователя в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/user-pools/deactivate-user.md
    type: text/markdown
    title: Markdown version
---

# Деактивировать пользователя

Чтобы временно ограничить пользователям доступ к ресурсам организации, вы можете деактивировать их. Деактивация приведет к завершению всех сеансов работы пользователя, и он потеряет доступ к ресурсам организации до повторной [активации](activate-user.md).

{% include [activate-deactivate-passport-user-notice](../../../_includes/organization/activate-deactivate-passport-user-notice.md) %}

## Деактивировать федеративного пользователя {#deactivate-federated}

Чтобы деактивировать аккаунт федеративного пользователя:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  {% include [deactivate-user-ui](../../../_includes/organization/deactivate-user-ui.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для деактивации федеративных пользователей:

     ```bash
     yc organization-manager federation saml suspend-user-accounts --help
     ```

  1. Получите список федераций в организации:

     ```bash
     yc organization-manager federation saml list \
       --organization-id <идентификатор_организации>
     ```

     Где `--organization-id` — [идентификатор организации](../organization-get-id.md), в которой нужно получить список федераций.

  1. Получите список пользователей федерации:

     ```bash
     yc organization-manager federation saml list-user-accounts <идентификатор_федерации> \
       --organization-id <идентификатор_организации>
     ```

     Где:

     * `<идентификатор_федерации>` — идентификатор федерации, в которой нужно получить список пользователей.
     * `--organization-id` — идентификатор организации, в которой находится федерация.

  1. Выберите из списка только тех пользователей, которых нужно деактивировать. Проверьте их текущий статус в интерфейсе {{ cloud-center }}. Не передавайте в команду весь список пользователей федерации.
  1. Чтобы деактивировать выбранных пользователей, передайте их идентификаторы в команде:

     ```bash
     yc organization-manager federation saml suspend-user-accounts <идентификатор_федерации> \
       --subject-ids <идентификатор_пользователя_1>,<идентификатор_пользователя_2>,...,<идентификатор_пользователя_N> \
       --organization-id <идентификатор_организации> \
       --reason <причина_деактивации>
     ```

     Где:
     
     * `<идентификатор_федерации>` — идентификатор федерации, в которой нужно деактивировать пользователей.
     * `--subject-ids` — список идентификаторов пользователей, которых нужно деактивировать.
     * `--organization-id` — идентификатор организации, в которой находится федерация.
     * `--reason` — причина деактивации. Необязательный параметр.

- API {#api}

  Воспользуйтесь методом REST API [Federation.Suspend](../../saml/api-ref/Federation/suspendUserAccounts.md) для ресурса [Federation](../../saml/api-ref/Federation/index.md) или вызовом gRPC API [FederationService/Suspend](../../saml/api-ref/grpc/Federation/suspendUserAccounts.md).

{% endlist %}

## Деактивировать локального пользователя {#deactivate-local}


Чтобы деактивировать аккаунт локального пользователя:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  {% include [deactivate-user-ui](../../../_includes/organization/deactivate-user-ui.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для деактивации пользователя [пула](../../concepts/user-pools.md):

     ```bash
     yc organization-manager idp user suspend --help
     ```
  1. {% include [cli-list-userpools](../../../_includes/organization/cli-list-userpools.md) %}
  1. {% include [cli-userpool-list-users](../../../_includes/organization/cli-userpool-list-users.md) %}
  1. Чтобы деактивировать пользователя, передайте его идентификатор в команде:

     ```bash
     yc organization-manager idp user suspend <идентификатор_пользователя> \
       --reason <причина_деактивации> \
       --expires-at <дата_и_время>
     ```

     Где:

     * `--reason` — причина деактивации. Необязательный параметр.
     * `--expires-at` — дата и время в формате [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) (например, `2028-01-01T00:00:00Z`), при наступлении которых учетная запись пользователя будет автоматически заблокирована. Необязательный параметр.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры пользователя:

     ```hcl
     resource "yandex_organizationmanager_idp_user" "example_user" {
       userpool_id = "<идентификатор_пула>"
       username    = "<имя_пользователя>"
       full_name   = "<полное_имя_пользователя>"
       is_active   = false
     }
     ```

     Где:

     * `userpool_id` — идентификатор [пула](../../concepts/user-pools.md), в котором находится нужный пользователь.
     * `username` — имя пользователя.
     * `full_name` — полное имя пользователя.
     * `is_active` — флаг активации. Установите `false` для деактивации пользователя.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_user` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_user).

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов и их настройки можно в [{{ org-full-name }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

     ```bash
     yc organization-manager idp user get <идентификатор_пользователя>
     ```

- API {#api}

  Воспользуйтесь методом REST API [User.Suspend](../../idp/api-ref/User/suspend.md) для ресурса [User](../../idp/api-ref/User/index.md) или вызовом gRPC API [UserService/Suspend](../../idp/api-ref/grpc/User/suspend.md).

{% endlist %}

#### Полезные ссылки {#see-also}

[{#T}](activate-user.md)
