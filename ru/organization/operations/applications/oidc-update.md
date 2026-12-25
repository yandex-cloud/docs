---
title: Как изменить OIDC-приложение в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете изменить OIDC-приложение в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/oidc-update.md
    type: text/markdown
    title: Markdown version
---

# Изменить OIDC-приложение в {{ org-full-name }}


{% include [oidc-app-admin-role](../../../_includes/organization/oidc-app-admin-role.md) %}

{% include [oidc-app-types-ui-notice](../../../_includes/organization/oidc-app-types-ui-notice.md) %}

## Измените базовые настройки приложения {#update-basic-settings}

Чтобы изменить базовые настройки [OIDC-приложения](../../concepts/applications/oidc.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

      1. В поле **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-name_kxMrU }}** измените имя приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}). Имя должно быть уникальным в пределах организации и соответствовать требованиям:

          {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

      1. В поле **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-description_fcXBi }}** измените описание приложения.
      1. {% include [app-update-change-icon-console](../../../_includes/organization/app-update-change-icon-console.md) %}
      1. В поле **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-labels_kc4MN }}** добавьте новые [метки](../../../resource-manager/concepts/labels.md) с помощью кнопки **{{ ui-key.yacloud.component.label-set.button_add-label }}**. Чтобы удалить существующую метку, используйте значок ![xmark](../../../_assets/console-icons/xmark.svg).
      1. В блоке **{{ ui-key.yacloud_org.application.overview.oauth_service_section_title }}** включите или отключите опцию **Видимость приложения**, чтобы, соответственно, отобразить или скрыть приложение у пользователей на портале [Мой аккаунт](../../concepts/my-account.md).

          Если видимость приложения включена:

          1. В поле **Initiate login URI** задайте или измените точку входа в приложение, которая будет открываться у пользователей при переходе по ссылке из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).

              {% include [app-no-initiale-login-url](../../../_includes/organization/app-no-initiale-login-url.md) %}

          1. В поле **Отображаемое название** задайте или измените название, которое будет отображаться для приложения у пользователей на портале [Мой аккаунт](../../concepts/my-account.md).

              {% include [app-no-display-name](../../../_includes/organization/app-no-display-name.md) %}

      1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для изменения OIDC-приложения:

     ```bash
     yc organization-manager idp application oauth application update --help
     ```
  
  1. Выполните команду:

     ```bash
     yc organization-manager idp application oauth application update \
       --id <идентификатор_приложения> \
       --new-name <имя_приложения> \
       --description <описание_приложения> \
       --visible-in-my-apps=true \
       --display-name "<название_приложения>" \
       --target-link-uri "<целевой_адрес>" \
       --client-id <идентификатор_OAuth-клиента> \
       --authorized-scopes <атрибут>[,<атрибут>] \
       --group-distribution-type all-groups \
       --group-claim-value id \
       --labels <ключ>=<значение>[,<ключ>=<значение>]
     ```

     Где:

     * `--id` — идентификатор OIDC-приложения. Обязательный параметр.
     * `--new-name` — новое имя OIDC-приложения. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `--description` — новое описание OIDC-приложения.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках OAuth-клиента](#update-sp). Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.
     * `--target-link-uri` — адрес, на который поставщик услуг может перенаправить пользователя после успешного входа. Необязательный параметр.
     * `--client-id` — идентификатор нового OAuth-клиента.
     * `--authorized-scopes` — новый набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов через запятую в формате `<атрибут1>,<атрибут2>`. Возможные атрибуты:
       * `openid` — идентификатор пользователя. Обязательный атрибут.
       * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
       * `email` — адрес электронной почты пользователя.
       * `address` — адрес жительства пользователя.
       * `phone` — номер телефона пользователя.
       * `groups` — [группы пользователей](../../concepts/groups.md) в организации.

         {% note warning %}
         
         Новый набор атрибутов пользователей сначала необходимо указать в [конфигурации поставщика услуг](#update-sp) с помощью параметра `--scopes`.
         
         {% endnote %}

     * `--group-distribution-type` — если при создании или изменении OAuth-клиента вы указали атрибут `groups`, измените группы пользователей, которые будут переданы поставщику услуг. Возможные значения:
       * `all-groups` — поставщику услуг будут переданы все группы, в которые входит пользователь.

          Максимальное количество передаваемых групп — 1 000. Если количество групп, в которые входит пользователь, превышает это число, на сторону поставщика услуг будет передана только первая тысяча групп.
       * `assigned-groups` — из всех групп, в которые входит пользователь, поставщику услуг будут переданы только те группы, которые [явно заданы](#users-and-groups).
       * `none` — поставщику услуг не будут переданы группы, в которые входит пользователь.
     * `--group-claim-value` — измените тип значения группы, которое будет передано поставщику услуг. Возможные значения:
       * `name` — имя группы. Используется по умолчанию.
       * `id` — идентификатор группы.
       * `external-id` — внешний идентификатор группы.
     * `--labels` — новый список [меток](../../../resource-manager/concepts/labels.md). Можно указать одну или несколько меток через запятую в формате `<ключ1>=<значение1>,<ключ2>=<значение2>`.

     Результат:

     ```text
     id: ek0o663g4rs2********
     name: oidc-app
     organization_id: bpf2c65rqcl8********
     group_claims_settings:
       group_distribution_type: NONE
     client_grant:
       client_id: ajeqqip130i1********
       authorized_scopes:
         - openid
     status: ACTIVE
     created_at: "2025-10-21T10:51:28.790866Z"
     updated_at: "2025-10-21T12:37:19.274522Z"
     ```

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В конфигурационном файле {{ TF }} измените параметры [OIDC-приложения](../../concepts/applications/oidc.md):

    ```hcl
    resource "yandex_organizationmanager_idp_application_oauth_application" "example_oidc_app" {
      application_id = "<идентификатор_приложения>"
      organization_id = "<идентификатор_организации>"
      name            = "<новое_имя_приложения>"
      description     = "<новое_описание_приложения>"
      visible_in_my_apps = true
      display_name       = "<название_приложения>"
      target_link_uri    = "<целевой_адрес>"
      
      client_grant = {
        client_id         = "<идентификатор_OAuth-клиента>"
        authorized_scopes = ["<атрибут1>", "<атрибут2>"]
      }
      
      group_claims_settings = {
        group_distribution_type = "ALL_GROUPS"
        group_claim_value       = "ID"
      }
      
      labels = {
        "<ключ1>" = "<значение1>"
        "<ключ2>" = "<значение2>"
      }
    }
    ```

    Где:

    * `application_id` — идентификатор OIDC-приложения. Обязательный параметр.
    * `organization_id` — [идентификатор организации](../organization-get-id.md), в которой находится OIDC-приложение. Обязательный параметр.
    * `name` — новое имя OIDC-приложения. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

      {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

    * `description` — новое описание OIDC-приложения. Необязательный параметр.
    * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках OAuth-клиента](#update-sp). Чтобы скрыть приложение, укажите `false`.
    * `display_name` — название приложения на портале. Необязательный параметр.
    * `target_link_uri` — адрес, на который поставщик услуг может перенаправить пользователя после успешного входа. Необязательный параметр.
    * `client_grant` — параметры подключения к OAuth-клиенту:
      * `client_id` — идентификатор OAuth-клиента. Обязательный параметр.
      * `authorized_scopes` — новый набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов в квадратных скобках. Возможные атрибуты:
        * `openid` — идентификатор пользователя. Обязательный атрибут.
        * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
        * `email` — адрес электронной почты пользователя.
        * `address` — место жительства пользователя.
        * `phone` — номер телефона пользователя.
        * `groups` — группы пользователей в организации.
    * `group_claims_settings` — настройки передачи групп пользователей поставщику услуг:
      * `group_distribution_type` — передаваемые группы. Возможные значения:
        * `ALL_GROUPS` — поставщику услуг будут переданы все группы, в которые входит пользователь.
        * `ASSIGNED_GROUPS` — из всех групп, в которые входит пользователь, поставщику услуг будут переданы только те группы, которые будут явно заданы.
        * `NONE` — поставщику услуг не будут переданы группы, в которые входит пользователь.
      * `group_claim_value` — тип значения группы, которое будет передано поставщику услуг. Возможные значения:
        * `NAME` — имя группы. Используется по умолчанию.
        * `ID` — идентификатор группы.
        * `EXTERNAL_ID` — внешний идентификатор группы.
    * `labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр.

    Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_oauth_application` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_oauth_application).

  1. Примените изменения:

    {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

    Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

    ```bash
    yc organization-manager idp application oauth application get <идентификатор_приложения>
    ```

- API {#api}

    Воспользуйтесь методом REST API [update](../../idp/application/oauth/api-ref/Application/update.md) для ресурса [Application](../../idp/application/oauth/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/oauth/api-ref/grpc/Application/update.md).



{% endlist %}

## Измените конфигурацию поставщика услуг {#update-sp}

Чтобы изменить конфигурацию поставщика услуг в OIDC-приложении:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. {% include [oidc-app-update-sp-settings](../../../_includes/organization/oidc-app-update-sp-settings.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для изменения OAuth-клиента:

      ```bash
      yc iam oauth-client update --help
      ```

  1. Выполните команду:

      ```bash
      yc iam oauth-client update \
        --id <идентификатор_OAuth-клиента> \
        --new-name <новое_имя_OAuth-клиента> \
        --redirect-uris <адрес>[,<адрес>] \
        --post-logout-redirect-uris <адрес>[,<адрес>] \
        --initiate-login-uri <адрес_входа> \
        --scopes <атрибут>[,<атрибут>]
      ```

      Где:

      * `--id` — идентификатор OAuth-клиента.
      * `--new-name` — новое имя OAuth-клиента.
      * `--scopes` — новый набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов через запятую в формате `<атрибут1>,<атрибут2>`. Возможные атрибуты:
          * `openid` — идентификатор пользователя. Обязательный атрибут.
          * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
          * `email` — адрес электронной почты пользователя.
          * `address` — место жительства пользователя.
          * `phone` — номер телефона пользователя.
          * `groups` — [группы пользователей](../../concepts/groups.md) в организации.

              {% note warning %}
              
              Новый набор атрибутов пользователей также необходимо указать в [базовых настройках приложения](#update-basic-settings) с помощью параметра `--authorized-scopes`.
              
              {% endnote %}

      * `--redirect-uris` — укажите полученный у поставщика услуг новый адрес Redirect URI или несколько адресов в формате `<адрес1>,<адрес2>`.
      * `--post-logout-redirect-uris` — укажите полученный у поставщика услуг новый адрес Post Logout Redirect URI или несколько адресов в формате `<адрес1>,<адрес2>`. Необязательный параметр.
      * `--initiate-login-uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.

      Результат:

      {% include [oauth-client-cli-result-redirect-uris](../../../_includes/organization/oauth-client-cli-result-redirect-uris.md) %}

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В конфигурационном файле {{ TF }} измените параметры OAuth-клиента:

    ```hcl
    resource "yandex_iam_oauth_client" "example_oauth_client" {
      oauth_client_id           = "<идентификатор_OAuth-клиента>"
      name                      = "<новое_имя_OAuth-клиента>"
      redirect_uris             = ["<адрес1>", "<адрес2>"]
      post_logout_redirect_uris = ["<адрес1>", "<адрес2>"]
      initiate_login_uri        = "<адрес_входа>"
      scopes                    = ["<атрибут1>", "<атрибут2>"]
    }
    ```

    Где:

    * `oauth_client_id` — идентификатор OAuth-клиента. Обязательный параметр.
    * `name` — новое имя OAuth-клиента. Необязательный параметр.
    * `redirect_uris` — новый список адресов Redirect URI. Укажите один или несколько адресов в квадратных скобках. Необязательный параметр.
    * `post_logout_redirect_uris` — новый список адресов Post Logout Redirect URI. Укажите один или несколько адресов в квадратных скобках. Необязательный параметр.
    * `initiate_login_uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
    * `scopes` — новый набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов в квадратных скобках. Возможные атрибуты:
      * `openid` — идентификатор пользователя. Обязательный атрибут.
      * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
      * `email` — адрес электронной почты пользователя.
      * `address` — место жительства пользователя.
      * `phone` — номер телефона пользователя.
      * `groups` — группы пользователей в организации.

    Подробнее о параметрах ресурса `yandex_iam_oauth_client` читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_oauth_client).

  1. Примените изменения:

    {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

    Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

    ```bash
    yc iam oauth-client get <идентификатор_OAuth-клиента>
    ```

- API {#api}

    Воспользуйтесь методом REST API [update](../../../iam/api-ref/OAuthClient/update.md) для ресурса [OAuthClient](../../../iam/api-ref/OAuthClient/index.md) или вызовом gRPC API [OAuthClientService/Update](../../../iam/api-ref/grpc/OAuthClient/update.md).

    Укажите идентификатор OAuth-клиента в параметре пути `oauthClientId` для REST API или в поле `oauth_client_id` для gRPC API. Чтобы изменить адрес входа и адреса перенаправления, передайте в теле запроса:

    * `redirectUris` — новый список [адресов Redirect URI](../../concepts/applications/oidc.md#oidc-redirect-uri). В gRPC API — `redirect_uris`. Необязательный параметр.
    * `postLogoutRedirectUris` — новый список [адресов Post Logout Redirect URI](../../concepts/applications/oidc.md#oidc-post-logout-redirect-uri). В gRPC API — `post_logout_redirect_uris`. Необязательный параметр.
    * `initiateLoginUri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале. В gRPC API — `initiate_login_uri`.

    В поле `updateMask` перечислите изменяемые поля, чтобы сохранить остальные настройки OAuth-клиента. В gRPC API используйте поле `update_mask`.

{% endlist %}

## Измените настройки безопасности приложения {#update-secret}

{% note info %}

Управлять настройками безопасности можно только в OIDC-приложениях [типа](*oidc_app_type) `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`.

{% endnote %}

Чтобы изменить настройки безопасности OIDC-приложения:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. {% include [oidc-app-update-security-settings](../../../_includes/organization/oidc-app-update-security-settings.md) %}
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для изменения OAuth-клиента:

      ```bash
      yc iam oauth-client update --help
      ```

  1. Выполните команду:

      ```bash
      yc iam oauth-client update \
        --id <идентификатор_OAuth-клиента> \
        --auth-methods <способ_передачи_секрета> \
        --pkce-required
      ```

      Где:

      * `--id` — идентификатор OAuth-клиента.
      * `--auth-methods` — [способы передачи секрета](../../concepts/applications/oidc.md#secret-delivery) приложения. Возможные значения:

          * `client_secret_basic` — секрет приложения передается в HTTP-заголовке `Authorization: Basic`.
          * `client_secret_post` — секрет приложения передается в теле POST-запроса.

          Чтобы OIDC-приложение могло использовать оба способа передачи секрета, задайте в параметре `--auth-methods` оба значения через запятую.
      * `--pkce-required` — параметр, позволяющий управлять требованием для поставщика услуг использовать [PKCE](../../concepts/applications/oidc.md#pkce):

          * Чтобы включить требование использовать PKCE, передайте в команде параметр `--pkce-required`.
          * Чтобы отключить требование использовать PKCE, передайте в команде параметр `--pkce-required=false`.

      Результат:

      {% include [oauth-client-cli-result](../../../_includes/organization/oauth-client-cli-result.md) %}

- API {#api}

    Воспользуйтесь методом REST API [update](../../../iam/api-ref/OAuthClient/update.md) для ресурса [OAuthClient](../../../iam/api-ref/OAuthClient/index.md) или вызовом gRPC API [OAuthClientService/Update](../../../iam/api-ref/grpc/OAuthClient/update.md).

{% endlist %}

### Измените секрет приложения {#update-secret}

{% note info %}

Управлять секретами можно только в OIDC-приложениях [типа](*oidc_app_type) `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`.

{% endnote %}

Посмотреть или изменить имеющийся в приложении [секрет](../../concepts/applications/oidc.md#oidc-secret) невозможно. Вместо этого вы можете сгенерировать новый секрет:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. {% include [oidc-generate-secret](../../../_includes/organization/oidc-generate-secret.md) %}
  1. Не забудьте указать новый секрет в настройках на стороне поставщика услуг. При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания нового секрета OIDC-приложения:

      ```bash
      yc iam oauth-client-secret create --help
      ```

  1. Выполните команду:

      ```bash
      yc iam oauth-client-secret create \
        --oauth-client-id <идентификатор_OAuth-клиента>
      ```

      Результат:

      ```text
      oauth_client_secret:
        id: aje0hjqp68u6********
        oauth_client_id: ajejklv8g9kh********
        masked_secret: yccs__9e1d5f6d5c****
        created_at: "2025-10-23T11:44:50.739768533Z"
      secret_value: yccs__9e1d5f6d5c********
      ```

      Не забудьте указать новый секрет в настройках на стороне поставщика услуг. При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В конфигурационном файле {{ TF }} создайте новый секрет OAuth-клиента:

    ```hcl
    resource "yandex_iam_oauth_client_secret" "example_oauth_client_secret" {
      oauth_client_id = "<идентификатор_OAuth-клиента>"
    }
    ```

    Где:

    * `oauth_client_id` — идентификатор OAuth-клиента, для которого создается новый секрет. Обязательный параметр.

    Подробнее о параметрах ресурса `yandex_iam_oauth_client_secret` читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_oauth_client_secret).

  1. Примените изменения:

    {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

    Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

    ```bash
    yc iam oauth-client-secret list --oauth-client-id <идентификатор_OAuth-клиента>
    ```

- API {#api}

    Воспользуйтесь методом REST API [create](../../../iam/api-ref/OAuthClientSecret/create.md) для ресурса [OAuthClientSecret](../../../iam/api-ref/OAuthClientSecret/index.md) или вызовом gRPC API [OAuthClientSecretService/Create](../../../iam/api-ref/grpc/OAuthClientSecret/create.md).

{% endlist %}

## Измените список пользователей и групп приложения {#users-and-groups}

Измените список пользователей вашей [организации](../../concepts/organization.md), которые могут аутентифицироваться во внешнем приложении с помощью OIDC-приложения:

{% include [oidc-app-update-users-groups](../../../_includes/organization/oidc-app-update-users-groups.md) %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](./oidc-create.md)
* [{#T}](./scim-create.md)
* [{#T}](./oidc-deactivate-remove.md)
* [{#T}](../add-account.md)
* [{#T}](../../concepts/applications/oidc.md)
* [{#T}](../manage-groups.md)

[*oidc_app_type]: Тип OIDC-приложения в {{ org-full-name }} (`{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`, `{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}` и `{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}`) определяет возможность использования секретов приложения и ряда других настроек. Подробнее читайте в разделе [{#T}](../../concepts/applications/oidc.md#oidc-application-types).
