Справа сверху нажмите кнопку ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-entity-id_snAsX }}** укажите уникальный идентификатор поставщика услуг (Service Provider).

    Значение должно совпадать на стороне поставщика услуг и на стороне {{ org-full-name }}.
1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-acs-urls_eQcJr }}** укажите URL-адрес, на который {{ org-full-name }} будет отправлять SAML-ответ.

    {% include [saml-app-acs-url-paragraph](./saml-app-acs-url-paragraph.md) %}

    При необходимости воспользуйтесь кнопкой **{{ ui-key.yacloud_org.organization.apps.SamlAppAcsUrlsField.add-acs-url_eMunC }}**, чтобы указать несколько URL/индексов ACS.

    {% include [saml-app-acs-url-warn](./saml-app-acs-url-warn.md) %}

1. (Опционально) В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-logout-url_sLuRl }}** задайте адрес, по которому поставщик удостоверений будет отправлять SAML-ответ после успешного выхода пользователя из системы.
1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-signature-mode_ipXQ7 }}** выберите элементы SAML-ответа, которые будут подписываться электронной подписью:

    {% include [saml-app-sign-mode](./saml-app-sign-mode.md) %}

1. (Опционально) Настройте видимость приложения на [портале «Мой аккаунт»](../../organization/concepts/my-account.md):

    1. Включите опцию **Видимость приложения**, чтобы отображать его у пользователей в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на [портале «Мой аккаунт»](../../organization/concepts/my-account.md).
    1. В поле **Sign On URL** укажите точку входа в приложение, которая будет открываться у пользователей при переходе по ссылке с портала «Мой аккаунт».

        {% include [app-no-sign-on-url](./app-no-sign-on-url.md) %}

    1. В поле **Отображаемое название** задайте название, которое будет отображаться для приложения у пользователей на портале «Мой аккаунт».

          {% include [app-no-display-name](./app-no-display-name.md) %}


1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.