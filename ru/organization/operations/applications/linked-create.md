---
title: Как создать приложение-ссылку в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете создать в {{ org-full-name }} приложение-ссылку и добавить его для удобства пользователей в раздел Приложения на портале Мой аккаунт.
alternate:
  - href: ru/organization/operations/applications/linked-create.md
    type: text/markdown
    title: Markdown version
---

# Создать приложение-ссылку в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Чтобы добавить ссылку на корпоративный или иной нужный ресурс в раздел «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md) пользователей вашей организации, создайте [приложение-ссылку](../../concepts/applications/linked.md) и добавьте в него нужных пользователей или группы пользователей.

{% include [linked-app-management-role](../../../_includes/organization/linked-app-management-role.md) %}

## Создайте приложение {#create-app}

Чтобы создать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В правом верхнем углу страницы нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:

      1. Выберите способ подключения приложения **Приложение-ссылка**.
      1. В поле **Имя** задайте [имя](*name) приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}).
      1. (Опционально) В поле **Описание** задайте произвольное описание создаваемого приложения.
      1. В поле **Ссылка на приложение** укажите полный адрес страницы, которая будет открываться у пользователей при переходе в приложение по ссылке из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).
      1. {% include [app-create-choose-icon](../../../_includes/organization/app-create-choose-icon.md) %}
      1. (Опционально) Добавьте [метки](../../../resource-manager/concepts/labels.md):

          1. Нажмите **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
          1. Введите метку в формате `ключ: значение`.
          1. Нажмите **Enter**.
      1. (Опционально) Отключите опцию **Видимость приложения**, чтобы созданное приложение не отображалось у пользователей на портале [Мой аккаунт](../../concepts/my-account.md). Позднее вы сможете в любой момент [изменить](./linked-update.md) значение этого параметра.

          По умолчанию опция **Видимость приложения** включена.
      1. (Опционально) В поле **Отображаемое название** задайте название, которое будет отображаться для приложения у пользователей на портале [Мой аккаунт](../../concepts/my-account.md). Опция доступна, если включена видимость приложения.

          {% include [app-no-display-name](../../../_includes/organization/app-no-display-name.md) %}

      1. Нажмите кнопку **Создать приложение**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application create --help
     ```

  1. Создайте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application create \
       --organization-id <идентификатор_организации> \
       --name <имя_приложения> \
       --link "https://example.com/portal" \
       --visible-in-my-apps=true \
       --display-name "Корпоративный портал"
     ```

     Где:

     * `--organization-id` — [идентификатор организации](../organization-get-id.md). Обязательный параметр.
     * `--name` — уникальное в организации имя приложения. Обязательный параметр.
     * `--link` — адрес страницы, которая откроется при переходе из приложения-ссылки. Обязательный параметр.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле приложение-ссылку:

     ```hcl
     resource "yandex_organizationmanager_idp_application_linked_application" "portal" {
       organization_id    = "<идентификатор_организации>"
       name               = "corporate-portal"
       link               = "https://example.com/portal"
       visible_in_my_apps = true
       display_name       = "Корпоративный портал"
     }
     ```

     Где:

     * `organization_id` — [идентификатор организации](../organization-get-id.md).
     * `name` — уникальное в организации имя приложения.
     * `link` — адрес страницы, которую откроет пользователь.
     * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. По умолчанию в {{ TF }} приложение скрыто.
     * `display_name` — название приложения на портале. Необязательный параметр.

     Подробнее о параметрах ресурса читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_linked_application).

  1. Примените конфигурацию:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [create](../../idp/application/linked/api-ref/Application/create.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Create](../../idp/application/linked/api-ref/grpc/Application/create.md).

{% endlist %}

## Настройте пользователей и группы {#users-and-groups}

Чтобы созданное приложение-ссылка отображалось у пользователей вашей организации в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md), добавьте в это приложение нужных пользователей или [группы пользователей](../../concepts/groups.md):

{% include [linked-app-update-users-groups](../../../_includes/organization/linked-app-update-users-groups.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-get.md)
* [{#T}](./linked-deactivate-remove.md)

[*name]: {% include [name-format](../../../_popups/name-format-general.md) %}