---
title: Как создать пул пользователей в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете создать пул пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/user-pools/create-userpool.md
    type: text/markdown
    title: Markdown version
---

# Создать пул пользователей


{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}**.  
  1. Нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.organization.userpools.action_create-userpool }}**.
  1. Задайте имя и описание [пула пользователей](../../concepts/user-pools.md).

      Имя должно быть уникальным в рамках организации и соответствовать требованиям:

      {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

  1. В поле **{{ ui-key.yacloud_org.form.userpool.caption.domain }}** добавьте [домен](../../concepts/domains.md), который будет использоваться, если к пулу не привязаны другие домены.
  1. (Опционально) Добавьте метки:
     1. Нажмите **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
     1. Введите метку в формате `ключ: значение`.
     1. Нажмите **Enter**.
  1. (Опционально) В поле **{{ ui-key.yacloud_org.form.userpool.caption.settings-data }}** выберите пользовательские настройки, доступные для изменения на портале [Мой аккаунт](../../concepts/my-account.md). По умолчанию разрешено управление паролем. От этих настроек зависит, какие данные пользователи смогут изменять самостоятельно, например [аватар](../manage-account.md#edit-avatar). Администратор может [загрузить аватар за пользователя](edit-user.md#user-avatar) независимо от настроек пула.
  1. В поле **{{ ui-key.yacloud_org.form.userpool.caption.session-lifetime }}** задайте период времени, в течение которого будут действительны [сессии](../../concepts/sessions.md) пользователя и не будет требоваться повторная аутентификация в {{ org-full-name }}.
  1. Нажмите кнопку **{{ ui-key.yacloud_org.form.userpool.create.action.create }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания [пула пользователей](../../concepts/user-pools.md):

     ```bash
     yc organization-manager idp userpool create --help
     ```

  1. Выполните команду:

     ```bash
     yc organization-manager idp userpool create \
       --organization-id <идентификатор_организации> \
       --userpool-name <название_пула> \
       --description <описание_пула> \
       --default-subdomain <домен_по_умолчанию> \
       --labels <ключ>=<значение>[,<ключ>=<значение>]
     ```

     Где:
     
     * `--organization-id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать пул пользователей.
     * `--userpool-name` — название пула пользователей. Название должно быть уникальным в рамках организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `--description` — описание пула пользователей. Необязательный параметр.
     * `--default-subdomain` — [домен](../../concepts/domains.md) по умолчанию. Будет использоваться, если к пулу не привязаны другие домены.
     * `--labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр. Можно указать одну или несколько меток через запятую в формате `<ключ1>=<значение1>,<ключ2>=<значение2>`.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры [пула пользователей](../../concepts/user-pools.md):

     ```hcl
     resource "yandex_organizationmanager_idp_userpool" "example_userpool" {
       organization_id   = "<идентификатор_организации>"
       name              = "<название_пула>"
       description       = "<описание_пула>"
       default_subdomain = "<домен_по_умолчанию>"
       labels            = {
         <ключ> = "<значение>"
       }
       user_settings {
          allow_edit_self_contacts = <true_или_false>
          allow_edit_self_info = <true_или_false>
          allow_edit_self_login = <true_или_false>
          allow_edit_self_password = <true_или_false>
       }
     }
     ```

     Где:

     * `organization_id` — идентификатор организации, в которой нужно создать пул пользователей.
     * `name` — название пула пользователей. Название должно быть уникальным в рамках организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `description` — описание пула пользователей. Необязательный параметр.
     * `default_subdomain` — [домен](../../concepts/domains.md) по умолчанию. Будет использоваться, если к пулу не привязаны другие домены.
     * `labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр.
     * `user_settings` — доступные для изменения пользовательские данные на портале [Мой аккаунт](../../concepts/my-account.md). По умолчанию разрешено управление паролем. Необязательный параметр. Включает следующие опции:
       * `allow_edit_self_contacts` — изменение контактной информации.
       * `allow_edit_self_info` — изменение персональных данных.
       * `allow_edit_self_login` — изменение логина.
       * `allow_edit_self_password` — изменение пароля.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_userpool` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool).

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

     ```bash
     yc organization-manager idp userpool list --organization-id <идентификатор_организации>
     ```

- API {#api}

  Воспользуйтесь методом REST API [Userpool.Create](../../idp/api-ref/Userpool/create.md) для ресурса [Userpool](../../idp/api-ref/Userpool/index.md) или вызовом gRPC API [UserpoolService/Create](../../idp/api-ref/grpc/Userpool/create.md).

{% endlist %}
#### Полезные ссылки {#see-also}

* [{#T}](../add-account.md#add-local-user)
* [{#T}](add-domain.md)
