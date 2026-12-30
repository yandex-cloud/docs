---
title: Управлять политиками авторизации каталога
description: Из статьи вы узнаете, как просматривать политики авторизации {{ iam-full-name }}, созданные для каталога, а также создавать и удалять такие политики.
alternate:
  - href: ru/resource-manager/operations/folder/manage-access-policies.md
    type: text/markdown
    title: Markdown version
---

# Управлять политиками авторизации каталога

{% include [access-policies-instruction-intro](../../../_includes/iam/access-policies-instruction-intro.md) %}

Назначать и отзывать политики авторизации [каталога](../../concepts/resources-hierarchy.md#folder) может пользователь, которому назначена роль [resource-manager.admin](../../security/index.md#resource-manager-admin) или [admin](../../../iam/roles-reference.md#admin) на этот каталог, либо роль с более широкими разрешениями.

## Создать политику авторизации для каталога {#assign}

{% include [access-policies-assign-folder](../../../_includes/iam/access-policies-assign-folder.md) %}

О том, как создать политику авторизации на основе шаблона [с параметрами](../../../iam/concepts/access-control/access-policies.md#customizable), читайте в разделе [{#T}](../../../iam/operations/access-policies/assign.md#examples).

## Посмотреть список политик авторизации каталога {#view-assigned}

Для просмотра политик авторизации достаточно роли [resource-manager.auditor](../../security/index.md#resource-manager-auditor) на каталог.

{% include [access-policies-view-assigned-folder](../../../_includes/iam/access-policies-view-assigned-folder.md) %}


## Изменить параметры политики авторизации каталога {#update-parameters}

Чтобы изменить политику, созданную на основе [шаблона с параметрами](../../../iam/concepts/access-control/access-policies.md#customizable):

{% list tabs group=instructions %}

- {{ TF }} {#tf}

  1. В конфигурации существующего [ресурса]({{ tf-provider-resources-link }}/resource_manager_folder_iam_policy_binding) `yandex_resource_manager_folder_iam_policy_binding` измените значения в атрибуте `parameters`. Сохраните параметры, которые должны остаться без изменений.

      ```hcl
      parameters = {
        "<имя_параметра>" = "<новое_значение>"
      }
      ```

  1. Проверьте план изменений. Убедитесь, что {{ TF }} обновит параметры политики без удаления ресурса, и примените изменения:

      {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [updateAccessPolicyBindingParameters](../../api-ref/Folder/updateAccessPolicyBindingParameters.md) для ресурса [Folder](../../api-ref/Folder/index.md) или вызовом gRPC API [FolderService/UpdateAccessPolicyBindingParameters](../../api-ref/grpc/Folder/updateAccessPolicyBindingParameters.md).

    {% include [update-access-policy-parameters](../../../_includes/iam/update-access-policy-parameters.md) %}

{% endlist %}


## Удалить политику авторизации, созданную для каталога {#revoke}

{% include [access-policies-revoke-folder](../../../_includes/iam/access-policies-revoke-folder.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../../iam/concepts/access-control/access-policies.md)
