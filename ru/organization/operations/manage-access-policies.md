---
title: Управлять политиками авторизации организации
description: Из статьи вы узнаете, как просматривать политики авторизации {{ iam-full-name }}, созданные для организации, а также создавать и удалять такие политики.
alternate:
  - href: ru/organization/operations/manage-access-policies.md
    type: text/markdown
    title: Markdown version
---

# Управлять политиками авторизации организации

{% include [access-policies-instruction-intro](../../_includes/iam/access-policies-instruction-intro.md) %}

Управлять политиками авторизации [организации](../concepts/organization.md) может пользователь, которому назначена роль [`organization-manager.admin`](../security/index.md#organization-manager-admin) или [`admin`](../../iam/roles-reference.md#admin) на эту организацию.

## Создать политику авторизации для организации {#assign}

{% include [access-policies-assign-org](../../_includes/iam/access-policies-assign-org.md) %}

## Посмотреть список политик авторизации организации {#view-assigned}

{% include [access-policies-view-assigned-org](../../_includes/iam/access-policies-view-assigned-org.md) %}


## Изменить параметры политики авторизации организации {#update-parameters}

Чтобы изменить политику, созданную на основе [шаблона с параметрами](../../iam/concepts/access-control/access-policies.md#customizable):

{% list tabs group=instructions %}

- {{ TF }} {#tf}

  1. В конфигурации существующего [ресурса]({{ tf-provider-resources-link }}/organization_manager_organization_iam_policy_binding) `yandex_organization_manager_organization_iam_policy_binding` измените значения в атрибуте `parameters`. Сохраните параметры, которые должны остаться без изменений.

      ```hcl
      parameters = {
        "<имя_параметра>" = "<новое_значение>"
      }
      ```

  1. Проверьте план изменений. Убедитесь, что {{ TF }} обновит параметры политики без удаления ресурса, и примените изменения:

      {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [updateAccessPolicyBindingParameters](../api-ref/Organization/updateAccessPolicyBindingParameters.md) для ресурса [Organization](../api-ref/Organization/index.md) или вызовом gRPC API [OrganizationService/UpdateAccessPolicyBindingParameters](../api-ref/grpc/Organization/updateAccessPolicyBindingParameters.md).

    {% include [update-access-policy-parameters](../../_includes/iam/update-access-policy-parameters.md) %}

{% endlist %}


## Удалить политику авторизации, созданную для организации {#revoke}

{% include [access-policies-revoke-org](../../_includes/iam/access-policies-revoke-org.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../iam/concepts/access-control/access-policies.md)
