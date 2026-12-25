---
title: Как создать OIDC-приложение в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете создать OIDC-приложение в {{ org-full-name }} для аутентификации пользователей вашей организации во внешних приложениях с помощью технологии единого входа по стандарту OpenID Connect.
alternate:
  - href: ru/organization/operations/applications/oidc-create.md
    type: text/markdown
    title: Markdown version
---

# Создать OIDC-приложение в {{ org-full-name }}


Чтобы пользователи вашей [организации](../../concepts/organization.md) могли аутентифицироваться во внешних приложениях с помощью технологии единого входа по стандарту [OpenID Connect](https://ru.wikipedia.org/wiki/OpenID#OpenID_Connect) (OIDC), создайте [OIDC-приложение](../../concepts/applications/oidc.md) в {{ org-full-name }} и настройте его на стороне {{ org-full-name }} и на стороне поставщика услуг.

{% include [oidc-app-admin-role](../../../_includes/organization/oidc-app-admin-role.md) %}

{% include [oidc-app-types-ui-notice](../../../_includes/organization/oidc-app-types-ui-notice.md) %}

## Создайте приложение {#create-app}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В правом верхнем углу страницы нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:
      1. Выберите способ подключения приложения **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.oauth-title_uUs4x }}**.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.section-app-type_mbu85 }}** выберите [тип](*oidc_app_type) создаваемого приложения:

          * [{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}](../../concepts/applications/oidc.md#oidc-web) — оптимально для аутентификации пользователей во внешних веб-приложениях, имеющих серверную часть (бэкенд);
          * [{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}](../../concepts/applications/oidc.md#oidc-single-page) — оптимально для аутентификации пользователей во внешних приложениях, построенных по технологии [SPA](https://ru.wikipedia.org/wiki/Одностраничное_приложение);
          * [{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}](../../concepts/applications/oidc.md#oidc-native) — оптимально для аутентификации пользователей во внешних мобильных или настольных приложениях, установленных на устройствах пользователей.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** задайте имя приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}). Имя должно быть уникальным в пределах организации и соответствовать требованиям:

          {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

      1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-folder_rANM4 }}** выберите каталог, в котором будет создан OAuth-клиент для приложения.

          OAuth-клиент является необходимым компонентом при создании OIDC-приложения, создается и удаляется одновременно с OIDC-приложением и неразрывно с ним связан.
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

  1. Посмотрите описание команды CLI для создания OAuth-клиента:

      ```bash
      yc iam oauth-client create --help
      ```
  1. Определите [тип](*oidc_app_type) OAuth-клиента (OIDC-приложения), который вы будете создавать. Выбор типа зависит от способности поставщика услуг безопасно хранить секрет приложения.
  
      {% note warning %}

      Тип OAuth-клиента задается при его создании и не может быть изменен позднее.

      {% endnote %}

  1. Создайте OAuth-клиент:

      ```bash
      yc iam oauth-client create \
        --name <имя_OAuth-клиента> \
        --redirect-uris <адрес>[,<адрес>] \
        --post-logout-redirect-uris <адрес>[,<адрес>] \
        --initiate-login-uri <адрес_входа> \
        --scopes <атрибут>[,<атрибут>] \
        --profile-id <тип_OAuth-клиента>
      ```

      Где:

      * `--name` — имя OAuth-клиента.
      * `--redirect-uris` — полученный у поставщика услуг [адрес Redirect URI](../../concepts/applications/oidc.md#oidc-redirect-uri) или несколько адресов через запятую. Необязательный параметр.
      * `--post-logout-redirect-uris` — полученный у поставщика услуг [адрес Post Logout Redirect URI](../../concepts/applications/oidc.md#oidc-post-logout-redirect-uri) или несколько адресов через запятую. Необязательный параметр.
      * `--initiate-login-uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
      * `--scopes` — набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов через запятую в формате `<атрибут1>,<атрибут2>`. Возможные атрибуты:

          * `openid` — идентификатор пользователя. Обязательный атрибут.
          * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
          * `email` — адрес электронной почты пользователя.
          * `groups` — [группы пользователей](../../concepts/groups.md) в организации.
      * `--profile-id` — тип OAuth-клиента. Возможные значения:

          * `web` — тип [{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}](../../concepts/applications/oidc.md#oidc-web), оптимально подходит для аутентификации пользователей во внешних веб-приложениях, имеющих серверную часть (бэкенд).
          * `user-agent` — тип [{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}](../../concepts/applications/oidc.md#oidc-single-page), оптимально подходит для аутентификации пользователей во внешних приложениях, построенных по технологии [SPA](https://ru.wikipedia.org/wiki/Одностраничное_приложение).
          * `native` — тип [{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}](../../concepts/applications/oidc.md#oidc-native), оптимально подходит для аутентификации пользователей во внешних мобильных или настольных приложениях, установленных на устройствах пользователей.

      Результат:

      {% include [oauth-client-cli-result](../../../_includes/organization/oauth-client-cli-result.md) %}

      Сохраните значение поля `id`, оно понадобится для создания и настройки приложения.
  1. Если вы создаете OAuth-клиент типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`, создайте секрет для OAuth-клиента:

      {% note info %}

      Для OAuth-клиентов типов `{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}` и `{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}` создать секрет нельзя.

      {% endnote %}
  
      ```bash
      yc iam oauth-client-secret create \
        --oauth-client-id <идентификатор_OAuth-клиента>
      ```

      Результат:

      ```text
      oauth_client_secret:
        id: ajedt5kmvp3u********
        oauth_client_id: ajejvqe2ahei********
        masked_secret: yccs__1db656e68e****
        created_at: "2026-07-16T09:24:10.547Z"
      secret_value: yccs__1db656e68e********
      ```

      Сохраните значение поля `secret_value`, оно понадобится для [настроек приложения](#setup-application) на стороне поставщика услуг.
  1. Посмотрите описание команды CLI для создания OIDC-приложения:

      ```bash
      yc organization-manager idp application oauth application create --help
      ```

  1. Создайте OIDC-приложение:

      ```bash
      yc organization-manager idp application oauth application create \
        --organization-id <идентификатор_организации> \
        --name <имя_приложения> \
        --description <описание_приложения> \
        --visible-in-my-apps=true \
        --display-name "<название_приложения>" \
        --target-link-uri "<целевой_адрес>" \
        --client-id <идентификатор_OAuth-клиента> \
        --authorized-scopes <атрибут>[,<атрибут>] \
        --group-distribution-type all-groups \
        --group-claim-value name \
        --labels <ключ>=<значение>[,<ключ>=<значение>]
      ```

      Где:

      * `--organization-id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать OIDC-приложение. Обязательный параметр.
      * `--name` — имя OIDC-приложения. Обязательный параметр. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

          {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

      * `--description` — описание OIDC-приложения. Необязательный параметр.
      * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках OAuth-клиента](#setup-idp). Чтобы скрыть приложение, укажите `false`.
      * `--display-name` — название приложения на портале. Необязательный параметр.
      * `--target-link-uri` — адрес, на который поставщик услуг может перенаправить пользователя после успешного входа. Необязательный параметр.
      * `--client-id` — идентификатор OAuth-клиента, полученный на втором шаге. Обязательный параметр.
      * `--authorized-scopes` — укажите те же атрибуты, которые были указаны при создании OAuth-клиента.
      * `--group-distribution-type` — если при создании OAuth-клиента вы указали атрибут `groups`, укажите, какие группы пользователей будут переданы поставщику услуг. Возможные значения:
          * `all-groups` — поставщику услуг будут переданы все группы, в которые входит пользователь.

              Максимальное количество передаваемых групп — 1 000. Если количество групп, в которые входит пользователь, превышает это число, на сторону поставщика услуг будет передана только первая тысяча групп.
          * `assigned-groups` — из всех групп, в которые входит пользователь, поставщику услуг будут переданы только те группы, которые будут явно [заданы](#users-and-groups).
          * `none` — поставщику услуг не будут переданы группы, в которые входит пользователь.
      * `--group-claim-value` — тип значения группы, которое будет передано поставщику услуг. Возможные значения:
          * `name` — имя группы. Используется по умолчанию.
          * `id` — идентификатор группы.
          * `external-id` — внешний идентификатор группы.
      * `--labels` — список [меток](../../../resource-manager/concepts/labels.md). Необязательный параметр. Можно указать одну или несколько меток через запятую в формате `<ключ1>=<значение1>,<ключ2>=<значение2>`.

      Результат:

      ```text     
      id: ek0op26034ug********
      name: oidc-app
      organization_id: bpf2c65rqcl8********
      group_claims_settings:
        group_distribution_type: ALL_GROUPS
      client_grant:
        client_id: ajejvqe2ahei********
        authorized_scopes:
          - openid
          - profile
          - groups
          - email
      status: ACTIVE
      created_at: "2026-07-16T08:22:45.446107Z"
      updated_at: "2026-07-16T08:22:46.489330Z"
      ```

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле {{ TF }} параметры [OAuth-клиента](../../concepts/applications/oidc.md):

     ```hcl
     resource "yandex_iam_oauth_client" "example_oauth_client" {
       name                      = "<имя_OAuth-клиента>"
       folder_id                 = "<идентификатор_каталога>"
       redirect_uris             = ["<адрес1>", "<адрес2>"]
       post_logout_redirect_uris = ["<адрес1>", "<адрес2>"]
       initiate_login_uri        = "<адрес_входа>"
       scopes                    = ["<атрибут1>", "<атрибут2>"]
     }
     ```

     Где:

     * `name` — имя OAuth-клиента.
     * `folder_id` — идентификатор каталога, в котором будет создан OAuth-клиент.
     * `redirect_uris` — список полученных у поставщика услуг [адресов Redirect URI](../../concepts/applications/oidc.md#oidc-redirect-uri). Необязательный параметр.
     * `post_logout_redirect_uris` — список полученных у поставщика услуг [адресов Post Logout Redirect URI](../../concepts/applications/oidc.md#oidc-post-logout-redirect-uri). Необязательный параметр.
     * `initiate_login_uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
     * `scopes` — набор атрибутов пользователей, которые будут доступны поставщику услуг. Укажите один или несколько атрибутов в квадратных скобках. Возможные атрибуты:
       * `openid` — идентификатор пользователя. Обязательный атрибут.
       * `profile` — дополнительная информация о пользователе, такая как имя, фамилия, аватар.
       * `email` — адрес электронной почты пользователя.
       * `groups` — группы пользователей в организации.

     Подробнее о параметрах ресурса `yandex_iam_oauth_client` читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_oauth_client).

  1. Опишите в конфигурационном файле {{ TF }} параметры [секрета](../../concepts/applications/oidc.md#oidc-secret) OAuth-клиента:

     ```hcl
     resource "yandex_iam_oauth_client_secret" "example_oauth_client_secret" {
       oauth_client_id = "<идентификатор_OAuth-клиента>"
     }
     ```

     Где:

     * `oauth_client_id` — идентификатор OAuth-клиента, для которого создается секрет.

     Подробнее о параметрах ресурса `yandex_iam_oauth_client_secret` читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_oauth_client_secret).

  1. Опишите в конфигурационном файле {{ TF }} параметры [OIDC-приложения](../../concepts/applications/oidc.md):

     ```hcl
     resource "yandex_organizationmanager_idp_application_oauth_application" "example_oidc_app" {
       organization_id = "<идентификатор_организации>"
       name            = "<имя_приложения>"
       description     = "<описание_приложения>"
       visible_in_my_apps = true
       display_name       = "<название_приложения>"
       target_link_uri    = "<целевой_адрес>"
       
       client_grant = {
         client_id         = "<идентификатор_OAuth-клиента>"
         authorized_scopes = ["<атрибут1>", "<атрибут2>"]
       }
       
       group_claims_settings = {
         group_distribution_type = "ALL_GROUPS"
         group_claim_value       = "NAME"
       }
       
       labels = {
         "<ключ1>" = "<значение1>"
         "<ключ2>" = "<значение2>"
       }
     }
     ```

     Где:

     * `organization_id` — [идентификатор организации](../organization-get-id.md), в которой нужно создать OIDC-приложение. Обязательный параметр.
     * `name` — имя OIDC-приложения. Обязательный параметр. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `description` — описание OIDC-приложения. Необязательный параметр.
     * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках OAuth-клиента](#setup-idp). Чтобы скрыть приложение, укажите `false`.
     * `display_name` — название приложения на портале. Необязательный параметр.
     * `target_link_uri` — адрес, на который поставщик услуг может перенаправить пользователя после успешного входа. Необязательный параметр.
     * `client_grant` — параметры подключения к OAuth-клиенту:
       * `client_id` — идентификатор OAuth-клиента. Обязательный параметр.
       * `authorized_scopes` — укажите те же атрибуты, которые были указаны при создании OAuth-клиента.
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

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

     ```bash
     yc organization-manager idp application oauth application list --organization-id <идентификатор_организации>
     ```

- API {#api}

    1. Чтобы создать OAuth-клиент, воспользуйтесь методом REST API [create](../../../iam/api-ref/OAuthClient/create.md) для ресурса [OAuthClient](../../../iam/api-ref/OAuthClient/index.md) или вызовом gRPC API [OAuthClientService/Create](../../../iam/api-ref/grpc/OAuthClient/create.md).

        Чтобы задать адрес входа и адреса перенаправления при создании OAuth-клиента, передайте в теле запроса:

        * `redirectUris` — список полученных у поставщика услуг [адресов Redirect URI](../../concepts/applications/oidc.md#oidc-redirect-uri). В gRPC API — `redirect_uris`. Необязательный параметр.
        * `postLogoutRedirectUris` — список полученных у поставщика услуг [адресов Post Logout Redirect URI](../../concepts/applications/oidc.md#oidc-post-logout-redirect-uri). В gRPC API — `post_logout_redirect_uris`. Необязательный параметр.
        * `initiateLoginUri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале. В gRPC API — `initiate_login_uri`.

    1. Чтобы создать секрет OAuth-клиента, воспользуйтесь методом REST API [create](../../../iam/api-ref/OAuthClientSecret/create.md) для ресурса [OAuthClientSecret](../../../iam/api-ref/OAuthClientSecret/index.md) или вызовом gRPC API [OAuthClientSecretService/Create](../../../iam/api-ref/grpc/OAuthClientSecret/create.md).
    1. Чтобы создать OIDC-приложение, воспользуйтесь методом REST API [create](../../idp/application/oauth/api-ref/Application/create.md) для ресурса [Application](../../idp/application/oauth/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Create](../../idp/application/oauth/api-ref/grpc/Application/create.md).



{% endlist %}

## Настройте приложение {#setup-application}

Чтобы настроить интеграцию внешнего приложения с созданным OIDC-приложением в {{ org-full-name }}, выполните настройки на стороне поставщика услуг и на стороне {{ org-full-name }}.

### Задайте настройки интеграции на стороне поставщика услуг {#setup-sp}

Значения настроек интеграции, которые нужно задать на стороне поставщика услуг, доступны на странице с информацией о приложении в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}/apps).

В зависимости от возможностей вашего поставщика услуг вы можете выполнить необходимые настройки вручную или автоматически, указав URL с конфигурацией:

{% list tabs %}

- Настройка вручную

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** разверните секцию **{{ ui-key.yacloud_org.application.overview.idp_section_closed_text }}** и скопируйте значения параметров, которые необходимо задать на стороне поставщика услуг:

      {% include [oidc-app-sp-parameter-list](../../../_includes/organization/oidc-app-sp-parameter-list.md) %}

  1. {% include [oidc-generate-secret](../../../_includes/organization/oidc-generate-secret.md) %}
  1. На стороне поставщика услуг настройте интеграцию с OIDC-приложением {{ org-full-name }}, указав скопированные параметры и сгенерированный секрет (для приложений типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`). При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

- URL с конфигурацией

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное OIDC-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** скопируйте значение поля **{{ ui-key.yacloud_org.application.overview.oauth_field_open_id }}**.

      По ссылке доступны значения всех настроек, которые необходимо задать на стороне поставщика услуг (за исключением секрета).
  1. {% include [oidc-generate-secret](../../../_includes/organization/oidc-generate-secret.md) %}
  1. Если ваш поставщик услуг поддерживает конфигурирование приложения с помощью URL с конфигурацией, на стороне поставщика услуг настройте интеграцию с OIDC-приложением {{ org-full-name }}, указав скопированные ссылку и секрет (для приложений типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`). При необходимости обратитесь к документации или в службу поддержки вашего поставщика услуг.

{% endlist %}

### Настройте OIDC-приложение на стороне {{ org-full-name }} {#setup-idp}

{% include [oidc-app-types-ui-notice](../../../_includes/organization/oidc-app-types-ui-notice.md) %}

Прежде чем настраивать OIDC-приложение на стороне {{ org-full-name }}, получите адрес (адреса) Redirect URI и, при необходимости, Post Logout Redirect URI у вашего поставщика услуг. Затем перейдите к настройкам OIDC-приложения в {{ org-full-name }}:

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
        --redirect-uris <адрес>[,<адрес>] \
        --post-logout-redirect-uris <адрес>[,<адрес>] \
        --initiate-login-uri <адрес_входа> \
        --auth-methods <способ_передачи_секрета> \
        --pkce-required
      ```

      Где:

      * `--id` — идентификатор OAuth-клиента.
      * `--redirect-uris` — укажите полученный у поставщика услуг адрес Redirect URI или несколько адресов в формате `<адрес1>,<адрес2>`.
      * `--post-logout-redirect-uris` — укажите полученный у поставщика услуг адрес Post Logout Redirect URI или несколько адресов в формате `<адрес1>,<адрес2>`. Необязательный параметр.
      * `--initiate-login-uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
      * `--auth-methods` — [способы передачи секрета](../../concepts/applications/oidc.md#secret-delivery) приложения. Параметр доступен только для OAuth-клиентов типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`. Возможные значения:

          * `client_secret_basic` — секрет приложения передается в HTTP-заголовке `Authorization: Basic`.
          * `client_secret_post` — секрет приложения передается в теле POST-запроса.

          Чтобы OIDC-приложение могло использовать оба способа передачи секрета, задайте в параметре `--auth-methods` оба значения через запятую.
          
          По умолчанию при создании OAuth-клиента типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}` для него включены оба способа передачи секрета.
      * `--pkce-required` — параметр, позволяющий управлять требованием для поставщика услуг использовать [PKCE](../../concepts/applications/oidc.md#pkce):

          * Чтобы включить требование использовать PKCE, передайте в команде параметр `--pkce-required`.
          * Чтобы отключить требование использовать PKCE (только для OAuth-клиентов типа `{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`), передайте в команде параметр `--pkce-required=false`.

              {% note info %}

              Для OAuth-клиентов типов `{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}` и `{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}` отключить требование PKCE нельзя.

              {% endnote %}

      Результат:

      {% include [oauth-client-cli-result-redirect-uris](../../../_includes/organization/oauth-client-cli-result-redirect-uris.md) %}

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. В конфигурационном файле {{ TF }} для ресурса `yandex_iam_oauth_client` укажите адрес входа и адреса перенаправления:

     ```hcl
     resource "yandex_iam_oauth_client" "example_oauth_client" {
       name                      = "<имя_OAuth-клиента>"
       folder_id                 = "<идентификатор_каталога>"
       scopes                    = ["<атрибут1>", "<атрибут2>"]
       redirect_uris             = ["<адрес1>", "<адрес2>"]
       post_logout_redirect_uris = ["<адрес1>", "<адрес2>"]
       initiate_login_uri        = "<адрес_входа>"
     }
     ```

     Где:

     * `name` — имя OAuth-клиента.
     * `folder_id` — идентификатор каталога, в котором будет создан OAuth-клиент.
     * `scopes` — сохраните набор атрибутов, который указали при создании OAuth-клиента.
     * `redirect_uris` — укажите полученный у поставщика услуг адрес Redirect URI или несколько адресов в квадратных скобках.
     * `post_logout_redirect_uris` — укажите полученный у поставщика услуг адрес Post Logout Redirect URI или несколько адресов в квадратных скобках. Необязательный параметр.
     * `initiate_login_uri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.

     Подробнее о параметрах ресурса `yandex_iam_oauth_client` читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_oauth_client).

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}) или с помощью команды [CLI](../../../cli/):

     ```bash
     yc iam oauth-client get <идентификатор_OAuth-клиента>
     ```

- API {#api}

    Воспользуйтесь методом REST API [update](../../../iam/api-ref/OAuthClient/update.md) для ресурса [OAuthClient](../../../iam/api-ref/OAuthClient/index.md) или вызовом gRPC API [OAuthClientService/Update](../../../iam/api-ref/grpc/OAuthClient/update.md).

    Укажите идентификатор OAuth-клиента в параметре пути `oauthClientId` для REST API или в поле `oauth_client_id` для gRPC API. В теле запроса передайте:

    * `redirectUris` — список полученных у поставщика услуг [адресов Redirect URI](../../concepts/applications/oidc.md#oidc-redirect-uri). В gRPC API — `redirect_uris`.
    * `postLogoutRedirectUris` — список полученных у поставщика услуг [адресов Post Logout Redirect URI](../../concepts/applications/oidc.md#oidc-post-logout-redirect-uri). В gRPC API — `post_logout_redirect_uris`. Необязательный параметр.
    * `initiateLoginUri` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале. В gRPC API — `initiate_login_uri`.

    В поле `updateMask` перечислите изменяемые поля, чтобы сохранить остальные настройки OAuth-клиента. В gRPC API используйте поле `update_mask`.

{% endlist %}

### Настройте пользователей и группы {#users-and-groups}

Чтобы пользователи вашей организации могли аутентифицироваться во внешнем приложении с помощью OIDC-приложения {{ org-full-name }}, необходимо явно добавить в OIDC-приложение нужных пользователей и/или [группы пользователей](../../concepts/groups.md):

{% note info %}

Управлять пользователями и группами, добавленными в OIDC-приложение, может пользователь, которому назначена [роль](../../security/index.md#organization-manager-oauthApplications-userAdmin) `organization-manager.oauthApplications.userAdmin` или выше.

{% endnote %}

{% include [oidc-app-update-users-groups](../../../_includes/organization/oidc-app-update-users-groups.md) %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

## Убедитесь в корректной работе приложения {#validate}

Чтобы убедиться в корректной работе OIDC-приложения и интеграции с поставщиком услуг, выполните аутентификацию во внешнем приложении от имени одного из добавленных в приложение пользователей.

#### Полезные ссылки {#see-also}

* [{#T}](./oidc-update.md)
* [{#T}](./scim-create.md)
* [{#T}](./oidc-deactivate-remove.md)
* [{#T}](../add-account.md)
* [{#T}](../../concepts/applications/oidc.md)
* [{#T}](../manage-groups.md)

[*oidc_app_type]: Тип OIDC-приложения в {{ org-full-name }} (`{{ ui-key.yacloud_org.organization.apps.web-title_aeKTZ }}`, `{{ ui-key.yacloud_org.organization.apps.spa-title_1mhon }}` и `{{ ui-key.yacloud_org.organization.apps.native-title_1VrmN }}`) определяет возможность использования секретов приложения и ряда других настроек. Подробнее читайте в разделе [{#T}](../../concepts/applications/oidc.md#oidc-application-types).
