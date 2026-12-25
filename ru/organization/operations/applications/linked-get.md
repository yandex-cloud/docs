---
title: Как получить информацию о приложении-ссылке в {{ org-full-name }}
description: Следуя данной инструкции, вы получите информацию о приложении-ссылке в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-get.md
    type: text/markdown
    title: Markdown version
---

# Получить информацию о приложении-ссылке в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Просматривать информацию о [приложениях-ссылках](../../concepts/applications/linked.md) может пользователь, которому назначена [роль](../../security/index.md#organization-manager-viewer) `organization-manager.viewer` или выше.

Чтобы получить информацию о приложении-ссылке:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением-ссылкой, о котором вы хотите получить информацию.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application get --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Получите информацию о приложении:

     ```bash
     yc organization-manager idp application linked application get <идентификатор_приложения>
     ```

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле [источник данных]({{ tf-provider-datasources-link }}/organizationmanager_idp_application_linked_application) и выведите сведения о приложении:

     ```hcl
     data "yandex_organizationmanager_idp_application_linked_application" "portal" {
       application_id = "<идентификатор_приложения>"
     }

     output "portal" {
       value = data.yandex_organizationmanager_idp_application_linked_application.portal
     }
     ```

  1. Примените конфигурацию:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Чтобы получить список приложений-ссылок, воспользуйтесь методом REST API [list](../../idp/application/linked/api-ref/Application/list.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/List](../../idp/application/linked/api-ref/grpc/Application/list.md).

    Чтобы получить информацию о приложении по его идентификатору, воспользуйтесь методом REST API [get](../../idp/application/linked/api-ref/Application/get.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Get](../../idp/application/linked/api-ref/grpc/Application/get.md).

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-deactivate-remove.md)
