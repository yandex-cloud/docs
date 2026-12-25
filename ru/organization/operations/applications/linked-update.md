---
title: Как изменить приложение-ссылку в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете изменить приложение-ссылку в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-update.md
    type: text/markdown
    title: Markdown version
---

# Изменить приложение-ссылку в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [linked-app-management-role](../../../_includes/organization/linked-app-management-role.md) %}

## Измените базовые настройки приложения {#update-basic-settings}

Чтобы изменить базовые настройки [приложения-ссылки](../../concepts/applications/linked.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное приложение-ссылку.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

      1. В поле **Имя** измените [имя](*name) приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}).
      1. В поле **Описание** задайте произвольное описание приложения.
      1. В поле **Ссылка на приложение** измените адрес страницы, которая будет открываться у пользователей при переходе в приложение по ссылке из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).
      1. {% include [app-update-change-icon-console](../../../_includes/organization/app-update-change-icon-console.md) %}
      1. В поле **Метки** добавьте новые [метки](../../../resource-manager/concepts/labels.md) с помощью кнопки **{{ ui-key.yacloud.component.label-set.button_add-label }}**. Чтобы удалить существующую метку, используйте значок ![xmark](../../../_assets/console-icons/xmark.svg).
      1. {% include [app-update-turn-visibility-onoff-console](../../../_includes/organization/app-update-turn-visibility-onoff-console.md) %}
      1. {% include [app-update-display-name-console](../../../_includes/organization/app-update-display-name-console.md) %}
      1. Нажмите кнопку **Сохранить**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application update --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Измените настройки приложения-ссылки:

     ```bash
     yc organization-manager idp application linked application update \
       --id <идентификатор_приложения> \
       --link "https://example.com/portal" \
       --visible-in-my-apps=true \
       --display-name "Корпоративный портал"
     ```

     Где:

     * `--id` — идентификатор приложения, который вы получили на предыдущем шаге.
     * `--link` — адрес страницы, которая откроется при переходе из приложения-ссылки.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.

     Укажите только те параметры, которые хотите изменить. Чтобы переименовать приложение, используйте `--new-name`.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В описании ресурса `yandex_organizationmanager_idp_application_linked_application` измените нужные параметры. Например, чтобы изменить адрес и название приложения на портале [Мой аккаунт](../../concepts/my-account.md) и включить его видимость, задайте значения:

     ```hcl
     link               = "https://example.com/new-portal"
     display_name       = "Новый портал"
     visible_in_my_apps = true
     ```

     Подробнее о параметрах ресурса читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_linked_application).

  1. Примените конфигурацию:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [update](../../idp/application/linked/api-ref/Application/update.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/linked/api-ref/grpc/Application/update.md).

{% endlist %}

## Измените список пользователей и групп приложения {#users-and-groups}

Чтобы изменить список пользователей и [групп пользователей](../../concepts/groups.md), у которых приложение-ссылка будет отображаться в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md):

{% include [linked-app-update-users-groups](../../../_includes/organization/linked-app-update-users-groups.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-get.md)
* [{#T}](./linked-deactivate-remove.md)

[*name]: {% include [name-format](../../../_popups/name-format-general.md) %}