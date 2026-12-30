---
title: Настроить сопоставление групп федеративных пользователей
description: Настройте сопоставление групп поставщика удостоверений с группами {{ org-full-name }} через {{ cloud-center }} или Terraform.
alternate:
  - href: ru/organization/operations/federation-group-mapping.md
    type: text/markdown
    title: Markdown version
---

# Настроить сопоставление групп федеративных пользователей

Чтобы настроить права доступа пользователей к ресурсам {{ yandex-cloud }} с помощью [сопоставления групп](../concepts/add-federation.md#group-mapping):

1. [Создайте группы пользователей](./create-group.md) в {{ org-full-name }}.
1. [Настройте права доступа](./access-manage-group.md) этих групп к ресурсам {{ yandex-cloud }}.
1. Создайте группы пользователей в вашем [поставщике удостоверений](../concepts/add-federation.md#federation-usage) и добавьте в них пользователей.

    {% note info %}

    Вы можете использовать существующие группы пользователей.

    {% endnote %}

1. Задайте сопоставление групп пользователей в настройках SAML-атрибутов поставщика удостоверений. Чтобы узнать, как это сделать, обратитесь к документации или в службу технической поддержки используемого поставщика удостоверений.

    Инструкции по настройке сопоставления групп некоторых поставщиков удостоверений:

   * [{{ keycloak }}](../tutorials/federations/group-mapping/keycloak.md).
   * [{{ microsoft-idp.adfs-full }}](../tutorials/federations/group-mapping/adfs.md).
   * [{{ microsoft-idp.entra-id-full }}](../tutorials/federations/group-mapping/entra-id.md).
   * [Google](https://support.google.com/a/answer/11143403?sjid=815248229840499495-EU).

1. Задайте сопоставление групп пользователей в настройках федерации:

    {% include [group-mapping-roles-necessary](../../_includes/organization/group-mapping-roles-necessary.md) %}

    {% list tabs group=instructions %}

    - Интерфейс {{ cloud-center }} {#cloud-center}

      1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}) с учетной записью администратора или владельца организации.

      1. На панели слева выберите ![VectorSquare](../../_assets/console-icons/vector-square.svg) **{{ ui-key.yacloud_org.pages.federations }}**.

      1. Нажмите на строку с нужной федерацией и перейдите на вкладку **{{ ui-key.yacloud_org.form.group-mapping.note.tab-idp }}**.

      1. Если сопоставление групп еще не включено, нажмите кнопку **{{ ui-key.yacloud_org.form.group-mapping.action.enable-mapping }}**.

      1. Нажмите кнопку **{{ ui-key.yacloud_org.form.group-mapping.add-group-mapping }}** и задайте сопоставление:

          * **{{ ui-key.yacloud_org.form.group-mapping.field-external-group }}** — укажите имя группы поставщика удостоверений.
          * **{{ ui-key.yacloud_org.form.group-mapping.field-internal-group }}** — выберите группу {{ org-full-name }} из списка.

      1. Нажмите кнопку **{{ ui-key.yacloud_org.actions.add }}**.

      1. Повторите предыдущие два шага для всех сопоставляемых групп.

    - {{ TF }} {#tf}

      {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

      {% include [terraform-install](../../_includes/terraform-install.md) %}

      1. Опишите в конфигурационном файле {{ TF }} параметры ресурсов, которые необходимо создать:

          ```hcl
          # Включение сопоставления групп федеративных пользователей

          resource "yandex_organizationmanager_group_mapping" "my_group_map" {
           federation_id = "<идентификатор_федерации>"
           enabled       = true
          }

          # Настройка сопоставления групп федеративных пользователей

          resource "yandex_organizationmanager_group_mapping_item" "group_mapping_item" {
            federation_id     = "<идентификатор_федерации>"
            internal_group_id = "<группа_Cloud_Organization>"
            external_group_id = "<группа_поставщика_удостоверений>"

          depends_on = [yandex_organizationmanager_group_mapping.my_group_map]
          }

          resource "yandex_organizationmanager_group_mapping_item" "group_mapping_item-2" {
            federation_id     = "<идентификатор_федерации>"
            internal_group_id = "<группа_Cloud_Organization>"
            external_group_id = "<группа_поставщика_удостоверений>"

          depends_on = [yandex_organizationmanager_group_mapping.my_group_map]
          }
          ```

          Где:
          * `federation_id` — идентификатор федерации.
          * `internal_group_id` — идентификатор группы {{ org-full-name }}.
          * `external_group_id` — имя группы поставщика удостоверений.

          Подробнее о параметрах ресурса `yandex_organizationmanager_group_mapping_item` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_group_mapping_item).
      1. Создайте ресурсы:

          {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

          {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

    - API {#api}

        1. Если сопоставление групп еще не настроено, воспользуйтесь методом REST API [create](../api-ref/GroupMapping/create.md) для ресурса [GroupMapping](../api-ref/GroupMapping/index.md) или вызовом gRPC API [GroupMappingService/Create](../api-ref/grpc/GroupMapping/create.md). Передайте идентификатор федерации в поле `federationId` (`federation_id` в gRPC API) и значение `true` в поле `enabled`.

           Если сопоставление уже настроено, но отключено, включите его с помощью метода REST API [update](../api-ref/GroupMapping/update.md) или вызова gRPC API [GroupMappingService/Update](../api-ref/grpc/GroupMapping/update.md). Укажите `enabled` в поле `updateMask` (`update_mask` в gRPC API) и передайте `enabled: true`.
        1. Чтобы добавить сопоставления, воспользуйтесь методом REST API [updateItems](../api-ref/GroupMapping/updateItems.md) для ресурса [GroupMapping](../api-ref/GroupMapping/index.md) или вызовом gRPC API [GroupMappingService/UpdateItems](../api-ref/grpc/GroupMapping/updateItems.md). Укажите идентификатор федерации. Для каждой пары групп добавьте в массив `groupMappingItemDeltas` (`group_mapping_item_deltas` в gRPC API) элемент с полями:

           * `action` — `ADD` для добавления сопоставления или `REMOVE` для удаления.
           * `item.externalGroupId` (`item.external_group_id` в gRPC API) — идентификатор группы, который передает поставщик удостоверений.
           * `item.internalGroupId` (`item.internal_group_id` в gRPC API) — идентификатор группы в {{ org-full-name }}.

    {% endlist %}
