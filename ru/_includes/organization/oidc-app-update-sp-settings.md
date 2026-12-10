Справа сверху нажмите кнопку ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

1. В блоке **{{ ui-key.yacloud_org.application.overview.oauth_service_section_title }}** в поле **{{ ui-key.yacloud_org.application.overview.oauth_field_redirect_uri }}** укажите полученный у поставщика услуг адрес.

    Используйте кнопку **{{ ui-key.yacloud_org.organization.apps.OauthAppRedirectUrlsField.add-redirect-url_rS5jw }}**, чтобы указать одновременно несколько адресов Redirect URI.
1. (Опционально) В поле **Post Logout Redirect URI** укажите полученный у поставщика услуг [адрес Post Logout Redirect URI](../../organization/concepts/applications/oidc.md#oidc-post-logout-redirect-uri).

    Можно указать несколько адресов. К ним применяются те же требования, что и к [Redirect URI](../../organization/concepts/applications/oidc.md#oidc-redirect-uri).
1. (Опционально) Настройте видимость приложения на [портале «Мой аккаунт»](../../organization/concepts/my-account.md):

    1. Включите опцию **Видимость приложения**, чтобы отображать его у пользователей в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на [портале «Мой аккаунт»](../../organization/concepts/my-account.md).
    1. В поле **Initiate login URI** укажите точку входа в приложение, которая будет открываться у пользователей при переходе по ссылке с портала «Мой аккаунт».

        {% include [app-no-initiale-login-url](./app-no-initiale-login-url.md) %}

    1. В поле **Отображаемое название** задайте название, которое будет отображаться для приложения у пользователей на портале «Мой аккаунт».

          {% include [app-no-display-name](./app-no-display-name.md) %}

1. {% include [oidc-app-update-security-settings](./oidc-app-update-security-settings.md) %}
1. В поле **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-scopes_hEuar }}** выберите набор атрибутов пользователей, которые будут доступны поставщику услуг:

    {% include [oidc-app-attribute-scopes](./oidc-app-attribute-scopes.md) %}

1. Если выбран атрибут `groups`, в поле **Значение для групп** выберите, какое значение группы будет передаваться поставщику услуг:

    {% include [app-group-attribute-values](./app-group-attribute-values.md) %}

1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

[*pkce_info]: PKCE — это расширение безопасности, применяемое в стандарте OAuth 2.0 с целью минимизировать риски перехвата аутентификационных данных. Подробнее читайте в разделе [{#T}](../../organization/concepts/applications/oidc.md#pkce).
