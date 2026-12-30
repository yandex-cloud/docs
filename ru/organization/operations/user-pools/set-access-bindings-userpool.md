---
title: Как предоставить доступ к пулу пользователей в {{ org-full-name }}
description: Из этой статьи вы узнаете, как настроить доступ к пулу пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/user-pools/set-access-bindings-userpool.md
    type: text/markdown
    title: Markdown version
---

# Настроить доступ к пулу пользователей


Чтобы предоставить доступ к [пулу](../../concepts/user-pools.md), назначьте [роли](../../../iam/concepts/access-control/roles.md) субъектам. [Узнайте](../../security/index.md#roles-list), какие роли действуют в сервисе, чтобы назначить нужные.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}) с учетной записью администратора или владельца организации.
  1. На панели слева нажмите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите пул пользователей.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.userpools.UserpoolPageLayout.title_userpool_acl_5rdMM }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud_components.acl.action.assign-roles }}**.
  1. В открывшемся окне выберите группу, пользователя или сервисный аккаунт, которым нужно предоставить доступ к пулу пользователей.
  1. Нажмите кнопку ![image](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_components.acl.button.add-role }}** и выберите роль. При необходимости добавьте другие роли.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

   1. Посмотрите описание команды CLI для назначения ролей на [пул пользователей](../../concepts/user-pools.md):

      ```bash
      yc organization-manager idp userpool update-access-bindings --help
      ```

   1. Получите список пулов пользователей и их идентификаторы:

      ```bash
      yc organization-manager idp userpool list --organization-id <идентификатор_организации>
      ```

      Где `--organization-id` — [идентификатор организации](../organization-get-id.md), в которой нужно получить список пулов пользователей.

   1. Получите идентификатор [пользователя](../../../organization/operations/users-get.md), [сервисного аккаунта](../../../iam/operations/sa/get-id.md) или группы, которым нужно предоставить доступ к пулу пользователей.
   1. Назначьте субъекту роль на пул пользователей:

      ```bash
      yc organization-manager idp userpool update-access-bindings \
        --id <идентификатор_пула> \
        --role <идентификатор_роли> \
        --subject <тип_субъекта>:<идентификатор_субъекта>
      ```

      Где:

      * `--id` — идентификатор пула пользователей, к которому нужно предоставить доступ.
      * `--role` — идентификатор роли, которую нужно назначить.
      * `--subject` — обозначение [субъекта](../../../iam/concepts/access-control/index.md#subject), которому назначается роль.

          {% cut "Обозначения субъектов" %}

          {% include [subjects-designations-terraform](../../../_includes/iam/subjects-designations-terraform.md) %}

          {% endcut %}

      Чтобы назначить еще одну роль, повторите команду с другим значением параметра `--role`.

   1. Проверьте список назначенных ролей:

      ```bash
      yc organization-manager idp userpool list-access-bindings <идентификатор_пула>
      ```

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры назначения роли на пул пользователей:

      ```hcl
      resource "yandex_organizationmanager_idp_userpool_iam_member" "userpool-access" {
        userpool_id = "<идентификатор_пула_пользователей>"
        role        = "<идентификатор_роли>"
        member      = "<тип_субъекта>:<идентификатор_субъекта>"
      }
      ```

      Где:

      * `userpool_id` — идентификатор пула пользователей, к которому нужно предоставить доступ.
      * `role` — идентификатор назначаемой [роли](../../security/index.md#roles-list). В одном ресурсе `yandex_organizationmanager_idp_userpool_iam_member` можно назначить одну роль одному субъекту.
      * `member` — обозначение [субъекта](../../../iam/concepts/access-control/index.md#subject), которому назначается роль.

          {% cut "Обозначения субъектов" %}

          {% include [subjects-designations-terraform](../../../_includes/iam/subjects-designations-terraform.md) %}

          {% endcut %}

      Подробнее о параметрах ресурса `yandex_organizationmanager_idp_userpool_iam_member` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool_iam_member).

  1. Создайте ресурсы:

      {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

      Назначенные роли можно проверить в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

      ```bash
      yc organization-manager idp userpool list-access-bindings <идентификатор_пула_пользователей>
      ```

- API {#api}

    Чтобы назначить или отозвать роль, воспользуйтесь методом REST API [updateAccessBindings](../../idp/api-ref/Userpool/updateAccessBindings.md) для ресурса [Userpool](../../idp/api-ref/Userpool/index.md) или вызовом gRPC API [UserpoolService/UpdateAccessBindings](../../idp/api-ref/grpc/Userpool/updateAccessBindings.md).

    Укажите идентификатор пула пользователей в параметре пути `resourceId` (`resource_id` в gRPC API). Для каждого изменения добавьте элемент в массив `accessBindingDeltas` (`access_binding_deltas` в gRPC API).

    В поле `action` укажите `ADD`, чтобы назначить роль, или `REMOVE`, чтобы отозвать ее. В объекте `accessBinding` (`access_binding` в gRPC API) передайте:

    * `roleId` (`role_id` в gRPC API) — идентификатор роли.
    * `subject.id` — идентификатор [субъекта](../../../iam/concepts/access-control/index.md#subject).
    * `subject.type` — тип субъекта.

        {% cut "Обозначения субъектов" %}

        {% include [subjects-designations-api](../../../_includes/iam/subjects-designations-api.md) %}

        {% endcut %}

{% endlist %}
