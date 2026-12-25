---
title: Как деактивировать или удалить приложение-ссылку в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете деактивировать, повторно активировать и удалить приложение-ссылку в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-deactivate-remove.md
    type: text/markdown
    title: Markdown version
---

# Деактивировать и удалить приложение-ссылку в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [linked-app-management-role](../../../_includes/organization/linked-app-management-role.md) %}

## Деактивируйте приложение {#deactivate}

Чтобы деактивировать [приложение-ссылку](../../concepts/applications/linked.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите деактивировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **{{ ui-key.yacloud_org.action.applications.components.action_deactivate }}**.
  1. В открывшемся окне подтвердите действие.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application suspend --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Деактивируйте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application suspend <идентификатор_приложения>
     ```

- API {#api}

    Воспользуйтесь методом REST API [suspend](../../idp/application/linked/api-ref/Application/suspend.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Suspend](../../idp/application/linked/api-ref/grpc/Application/suspend.md).

{% endlist %}

В результате приложение будет деактивировано (перейдет в статус `Suspended`) и исчезнет у пользователей из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).

## Активируйте приложение {#reactivate}

Чтобы активировать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите активировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **{{ ui-key.yacloud_org.action.applications.components.action_activate }}**.
  1. В открывшемся окне подтвердите действие.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application reactivate --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Активируйте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application reactivate <идентификатор_приложения>
     ```

- API {#api}

    Воспользуйтесь методом REST API [reactivate](../../idp/application/linked/api-ref/Application/reactivate.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Reactivate](../../idp/application/linked/api-ref/grpc/Application/reactivate.md).

{% endlist %}

В результате приложение будет активировано (перейдет в статус `Active`) и появится у добавленных пользователей в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md), если для этого приложения включена опция **Видимость приложения**.

## Удалите приложение {#delete}

Чтобы удалить приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите удалить, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне подтвердите действие.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application delete --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Удалите приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application delete <идентификатор_приложения>
     ```

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Удалите из конфигурационного файла блок ресурса `yandex_organizationmanager_idp_application_linked_application`, который описывает нужное приложение-ссылку. Удалите ссылки на этот ресурс из других блоков.
  1. Проверьте, что план изменений предусматривает удаление только нужного приложения, и примените конфигурацию:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [delete](../../idp/application/linked/api-ref/Application/delete.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Delete](../../idp/application/linked/api-ref/grpc/Application/delete.md).

{% endlist %}

В результате приложение будет удалено и исчезнет у пользователей из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-get.md)
