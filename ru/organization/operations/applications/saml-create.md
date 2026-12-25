---
title: Как создать SAML-приложение в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете создать SAML-приложение в {{ org-full-name }} для аутентификации пользователей вашей организации во внешних приложениях с помощью технологии единого входа по стандарту SAML.
alternate:
  - href: ru/organization/operations/applications/saml-create.md
    type: text/markdown
    title: Markdown version
---

# Создать SAML-приложение в {{ org-full-name }}


Чтобы пользователи вашей [организации](../../concepts/organization.md) могли аутентифицироваться во внешних приложениях с помощью технологии единого входа по стандарту [SAML](https://ru.wikipedia.org/wiki/SAML), создайте [SAML-приложение](../../concepts/applications/saml.md) в {{ org-full-name }} и настройте его на стороне {{ org-full-name }} и на стороне поставщика услуг.

{% include [saml-app-admin-role](../../../_includes/organization/saml-app-admin-role.md) %}

## Создайте приложение {#create-app}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В правом верхнем углу страницы нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:
      1. Выберите способ подключения приложения **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.saml-title_kyofk }}**.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** задайте имя приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}). Имя должно быть уникальным в пределах организации и соответствовать требованиям:

          {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

      1. (Опционально) В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-description_kzkNB }}** задайте описание приложения.
      1. {% include [app-create-choose-icon](../../../_includes/organization/app-create-choose-icon.md) %}
      1. (Опционально) Добавьте [метки](../../../resource-manager/concepts/labels.md):

          1. Нажмите **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
          1. Введите метку в формате `ключ: значение`.
          1. Нажмите **Enter**.
      1. Нажмите кнопку **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания SAML-приложения:

     ```bash
     yc organization-manager idp application saml application create --help
     ```

  1. Создайте SAML-приложение:

     ```bash
     yc organization-manager idp application saml application create \
       --organization-id <идентификатор_организации> \
       --name <имя_приложения> \
       --description <описание_приложения> \
       --visible-in-my-apps=true \
       --display-name "<название_приложения>" \
       --labels <ключ>=<значение>[,<ключ>=<значение>]
     ```

     Где:

     * `--organization-id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать SAML-приложение. Обязательный параметр.
     * `--name` — имя SAML-приложения. Обязательный параметр. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `--description` — описание SAML-приложения. Необязательный параметр.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках поставщика услуг](#setup-idp). Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.
     * `--labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр. Можно указать одну или несколько меток через запятую в формате `<ключ1>=<значение1>,<ключ2>=<значение2>`.

     Результат:

     ```text
     id: ek0o663g4rs2********
     name: saml-app
     organization_id: bpf2c65rqcl8********
     group_claims_settings:
       group_distribution_type: NONE
     status: ACTIVE
     created_at: "2025-10-21T10:51:28.790866Z"
     updated_at: "2025-10-21T12:37:19.274522Z"
     ```

     Сохраните значение поля `id`, оно понадобится для настройки приложения.

  1. (Опционально) Получите информацию о сертификатах приложения:

     ```bash
     yc organization-manager idp application saml signature-certificate list \
       --application-id <идентификатор_приложения>
     ```

     При создании SAML-приложения автоматически создается сертификат для проверки подписи SAML-ответов.

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры SAML-приложения:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
       organization_id = "<идентификатор_организации>"
       name            = "<имя_приложения>"
       description     = "<описание_приложения>"
       visible_in_my_apps = true
       display_name       = "<название_приложения>"
       labels          = {
         "<ключ>" = "<значение>"
       }
     }
     ```

     Где:

     * `organization_id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать SAML-приложение. Обязательный параметр.
     * `name` — имя SAML-приложения. Обязательный параметр. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

         {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `description` — описание SAML-приложения. Необязательный параметр.
     * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках поставщика услуг](#setup-idp). Чтобы скрыть приложение, укажите `false`.
     * `display_name` — название приложения на портале. Необязательный параметр.
     * `labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_saml_application` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application).

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

   При создании SAML-приложения автоматически создается сертификат для проверки подписи SAML-ответов.

- API {#api}

    Воспользуйтесь методом REST API [create](../../idp/application/saml/api-ref/Application/create.md) для ресурса [Application](../../idp/application/saml/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Create](../../idp/application/saml/api-ref/grpc/Application/create.md).



{% endlist %}

## Настройте приложение {#setup-application}

Чтобы настроить интеграцию внешнего приложения с созданным SAML-приложением в {{ org-full-name }}, выполните настройки на стороне поставщика услуг и на стороне {{ org-full-name }}.

### Задайте настройки интеграции на стороне поставщика услуг {#setup-sp}

Значения настроек интеграции, которые нужно задать на стороне поставщика услуг, доступны на странице с информацией о приложении в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}/apps).

В зависимости от возможностей вашего поставщика услуг вы можете выполнить необходимые настройки вручную или автоматически, загрузив файл с метаданными или указав URL с метаданными:

{% list tabs %}

- Настройка вручную

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** скопируйте значения параметров, которые необходимо задать на стороне поставщика услуг:

      {% include [saml-app-sp-parameter-list](../../../_includes/organization/saml-app-sp-parameter-list.md) %}

  1. Скачайте сертификат приложения в блоке **{{ ui-key.yacloud_org.application.overview.certificate_section_title }}**, нажав кнопку **{{ ui-key.yacloud_org.application.overview.certificate_action_download_cert }}**.
  1. На стороне поставщика услуг настройте интеграцию с SAML-приложением {{ org-full-name }}, указав скопированные параметры и добавив скачанный сертификат. При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

- Файл с метаданными

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** нажмите кнопку **{{ ui-key.yacloud_org.application.overview.idp_section_download_metadata_action }}**.

      Скачанный [XML](https://ru.wikipedia.org/wiki/XML)-файл содержит значения всех необходимых настроек и сертификат, который используется для проверки подписи SAML-ответов. Загрузите скачанный файл на стороне поставщика услуг, если ваш поставщик услуг поддерживает конфигурирование приложения с помощью файла с метаданными. При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

- URL с метаданными

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** скопируйте значение поля **{{ ui-key.yacloud_org.application.overview.saml_field_metadata }}**.

      По ссылке доступны значения всех необходимых настроек и сертификат, который используется для проверки подписи SAML-ответов. Укажите полученную ссылку в настройках на стороне поставщика услуг, если ваш поставщик услуг поддерживает конфигурирование приложения с помощью URL с метаданными. При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

{% endlist %}

### Настройте SAML-приложение на стороне {{ org-full-name }} {#setup-idp}

Прежде чем настраивать SAML-приложение на стороне {{ org-full-name }}, получите необходимые значения настроек у вашего поставщика услуг. Затем перейдите к настройкам SAML-приложения в {{ org-full-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. {% include [saml-app-update-sp-settings](../../../_includes/organization/saml-app-update-sp-settings.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для настройки SAML-приложения:

     ```bash
     yc organization-manager idp application saml application update --help
     ```

  1. Выполните команду для настройки параметров поставщика услуг:

     ```bash
     yc organization-manager idp application saml application update \
       --id <идентификатор_приложения> \
       --entity-id <идентификатор_поставщика_услуг> \
       --acs-url <url> \
       --sign-on-url <адрес_входа> \
       --signature-mode <режим_подписи>
     ```

     Где:

     * `--id` — идентификатор SAML-приложения. Обязательный параметр.
     * `--entity-id` — уникальный идентификатор поставщика услуг (Service Provider). Значение должно совпадать на стороне поставщика услуг и на стороне {{ org-full-name }}.
     * `--acs-url` — URL-адрес, на который {{ org-full-name }} будет отправлять SAML-ответ. Чтобы указать несколько адресов, повторите параметр: `--acs-url <url_1> --acs-url <url_2>`. ACS URL должен соответствовать схеме `https`. Использовать протокол без шифрования допускается только в целях тестирования на локальном хосте (значения `http://127.0.0.1` и `http://localhost`).
     * `--sign-on-url` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
     * `--signature-mode` — элементы SAML-ответа, которые будут подписываться электронной подписью. Возможные значения:
       * `assertions` — только передаваемые атрибуты пользователя;
       * `response` — весь SAML-ответ целиком;
       * `response-and-assertions` — целиком весь SAML-ответ и (отдельно) передаваемые атрибуты.

     Результат:

     ```text
     id: ek0o663g4rs2********
     name: saml-app
     organization_id: bpf2c65rqcl8********
     sp_entity_id: https://example.com/saml
     acs_urls:
       - url: https://example.com/saml/acs
     signature_mode: RESPONSE_AND_ASSERTION
     group_claims_settings:
       group_distribution_type: NONE
     status: ACTIVE
     created_at: "2025-10-21T10:51:28.790866Z"
     updated_at: "2025-10-21T12:37:19.274522Z"
     ```

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В конфигурационном файле дополните описание SAML-приложения. Сохраните ранее заданные параметры, в том числе `visible_in_my_apps` и `display_name`:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
       organization_id = "<идентификатор_организации>"
       name            = "<имя_приложения>"

       service_provider = {
         sign_on_url = "<адрес_входа>"
         entity_id = "<идентификатор_поставщика_услуг>"
         acs_urls  = [
           {
             url = "URL"
           }
         ]
       }

       security_settings = {
         signature_mode = "RESPONSE_AND_ASSERTIONS"
       }
     }
     ```

     Где:

     * `organization_id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать SAML-приложение. Обязательный параметр.
     * `entity_id` — уникальный идентификатор поставщика услуг (Service Provider). Значение должно совпадать на стороне поставщика услуг и на стороне {{ org-full-name }}.
     * `acs_urls` — список URL-адресов, на которые {{ org-full-name }} будет отправлять SAML-ответ. ACS URL должен соответствовать схеме `https`. Использовать протокол без шифрования допускается только в целях тестирования на локальном хосте (значения `http://127.0.0.1` и `http://localhost`).
     * `sign_on_url` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
     * `signature_mode` — элементы SAML-ответа, которые будут подписываться электронной подписью. Возможные значения:
       * `ASSERTIONS` — только передаваемые атрибуты пользователя;
       * `RESPONSE` — весь SAML-ответ целиком;
       * `RESPONSE_AND_ASSERTIONS` — весь SAML-ответ и отдельно передаваемые атрибуты.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_saml_application` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application).

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

- API {#api}

    Воспользуйтесь методом REST API [update](../../idp/application/saml/api-ref/Application/update.md) для ресурса [Application](../../idp/application/saml/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/saml/api-ref/grpc/Application/update.md).



{% endlist %}

### Настройте атрибуты пользователей и групп {#setup-attributes}

Вы можете настроить атрибуты, которые будут передаваться из {{ org-full-name }} поставщику услуг:

{% include [saml-app-update-assertions](../../../_includes/organization/saml-app-update-assertions.md) %}

### Настройте пользователей и группы {#users-and-groups}

Чтобы пользователи вашей организации могли аутентифицироваться во внешнем приложении с помощью SAML-приложения {{ org-full-name }}, необходимо явно добавить в SAML-приложение нужных пользователей и/или [группы пользователей](../../concepts/groups.md):

{% note info %}

Управлять пользователями и группами, добавленными в SAML-приложение, может пользователь, которому назначена [роль](../../security/index.md#organization-manager-samlApplications-userAdmin) `organization-manager.samlApplications.userAdmin` или выше.

{% endnote %}

{% include [saml-app-update-users-groups](../../../_includes/organization/saml-app-update-users-groups.md) %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

## Убедитесь в корректной работе приложения {#validate}

Чтобы убедиться в корректной работе SAML-приложения и интеграции с поставщиком услуг, выполните аутентификацию во внешнем приложении от имени одного из добавленных в приложение пользователей.

#### Полезные ссылки {#see-also}

* [{#T}](./saml-update.md)
* [{#T}](./scim-create.md)
* [{#T}](./saml-deactivate-remove.md)
* [{#T}](../add-account.md)
* [{#T}](../../concepts/applications/saml.md)
* [{#T}](../manage-groups.md)
