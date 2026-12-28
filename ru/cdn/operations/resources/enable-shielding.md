---
title: Как включить или отключить экранирование источников в {{ cdn-full-name }}
description: Следуя данной инструкции, вы сможете включить или отключить экранирование источников.
alternate:
  - href: ru/cdn/operations/resources/enable-shielding.md
    type: text/markdown
    title: Markdown version
---

# Включить или отключить экранирование источников


{% include [cdn-shielding-intro](../../../_includes/cdn/cdn-shielding-intro.md) %}

Чтобы включить или отключить экранирование источников:

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [enable-shielding-console](../../../_includes/cdn/enable-shielding-console.md) %}

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В файле конфигурации {{ TF }} найдите блок ресурса [`yandex_cdn_resource`]({{ tf-provider-resources-link }}/cdn_resource) и измените его:

     * Чтобы включить экранирование, укажите в параметре `shielding` идентификатор локации экранирующего сервера из таблицы выше. Для локации `Russia / Moscow / msk` добавьте строку:

       ```hcl
       shielding = "1"
       ```

     * Чтобы отключить экранирование, удалите параметр `shielding` из блока ресурса.

  1. Проверьте конфигурацию и примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Получите [идентификатор CDN-ресурса](./get-resources-info.md) и [IAM-токен](../../api-ref/authentication.md).

    Чтобы включить экранирование:

    1. Получите список доступных локаций вызовом gRPC API [ShieldingService/ListAvailableLocations](../../api-ref/grpc/Shielding/listAvailableLocations.md). Передайте [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md) в поле `folder_id` и идентификатор CDN-ресурса в поле `resource_id`.
    1. Вызовите [ShieldingService/Activate](../../api-ref/grpc/Shielding/activate.md). Передайте идентификатор ресурса `resource_id` и идентификатор выбранной локации `location_id`.
    1. Дождитесь завершения операции.

    Чтобы отключить экранирование, вызовите [ShieldingService/Deactivate](../../api-ref/grpc/Shielding/deactivate.md) с идентификатором ресурса `resource_id` и дождитесь завершения операции.

{% endlist %}


## Применение настроек {#apply-settings}

{% include [after-changes-tip](../../../_includes/cdn/after-changes-tip.md) %}

{% include [configuration-validation-note](../../../_includes/cdn/configuration-validation-note.md) %}

#### Полезные ссылки {#see-also}

[{#T}](../../concepts/origins-shielding.md)
