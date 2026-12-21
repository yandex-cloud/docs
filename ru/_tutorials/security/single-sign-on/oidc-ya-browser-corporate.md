# Создать OIDC-приложение в {{ org-full-name }} для интеграции с консолью управления Яндекс Браузера для организаций


[Яндекс Браузер для организаций](https://browser.yandex.ru/corp/) — это корпоративный браузер, основанный на последней версии стандартного браузера и доработанный с учетом потребностей бизнеса и акцентом на информационную безопасность. Для централизованного администрирования браузера используется [консоль управления](https://browser.yandex.ru/corp/builds). Консоль управления поддерживает аутентификацию по протоколу [OpenID Connect](https://ru.wikipedia.org/wiki/OpenID#OpenID_Connect) (OIDC) для обеспечения безопасного единого входа пользователей организации.

Чтобы пользователи вашей [организации](../../../organization/concepts/organization.md) могли аутентифицироваться в консоли управления Яндекс Браузера для организаций с помощью технологии единого входа по стандарту OpenID Connect, создайте [OIDC-приложение](../../../organization/concepts/applications/oidc.md) в {{ org-full-name }} и настройте его на стороне {{ org-full-name }} и на стороне Яндекс Браузера для организаций.

{% include [oidc-app-admin-role](../../../_includes/organization/oidc-app-admin-role.md) %}

{% note info %}

Для одного домена в консоли управления может быть активно только одно SSO-подключение. Если вы меняете подключение, предупредите пользователей: им придется заново войти в консоль и зарегистрировать браузеры по SSO.

{% endnote %}

Чтобы предоставить пользователям доступ к консоли управления Яндекс Браузера для организаций:

1. [Создайте приложение](#create-app).
1. [Настройте интеграцию](#setup-integration).
1. [Добавьте пользователей](#add-users).
1. [Убедитесь в корректной работе приложения](#validate).

## Создайте приложение {#create-app}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
    1. Нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:
        1. Выберите метод единого входа **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.oauth-title_uUs4x }}**.
        1. {% include [org-oidc-app-select-web-type-step](../../../_tutorials/_tutorials_includes/org-oidc-app-select-web-type-step.md) %}
        1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** задайте имя создаваемого приложения: `browser-cloud-oidc`.
        1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-folder_rANM4 }}** выберите каталог, в котором будет создан OAuth-клиент для приложения.
        1. (Опционально) В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-description_kzkNB }}** задайте описание приложения.
        1. (Опционально) Добавьте [метки](../../../resource-manager/concepts/labels.md):
            1. Нажмите **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
            1. Введите метку в формате `ключ: значение`.
            1. Нажмите **Enter**.
        1. Нажмите **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.

{% endlist %}

## Настройте интеграцию {#setup-integration}

Чтобы интегрировать Яндекс Браузер для организаций с созданным OIDC-приложением в {{ org-full-name }}, выполните настройки на стороне {{ org-full-name }} и на стороне Яндекс Браузера для организаций.

### Получите учетные данные и создайте секрет приложения {#get-credentials-secret}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите приложение `browser-cloud-oidc`.
    1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** скопируйте значение параметра **{{ ui-key.yacloud_org.application.overview.oauth_field_client_id }}**.
    1. {% include [oidc-generate-secret](../../../_includes/organization/oidc-generate-secret.md) %}

{% endlist %}

### Настройте OIDC-аутентификацию на стороне Яндекс Браузера для организаций {#setup-sp}

{% note info %}

Настройку OIDC-аутентификации в Яндекс Браузере для организаций может проводить пользователь с правами администратора организации.

{% endnote %}

Чтобы настроить OIDC-аутентификацию на стороне Яндекс Браузера для организаций:

1. Войдите в [облачную консоль управления](https://browser.yandex.ru/corp/builds) или откройте консоль по адресу вашей установки.
1. Если вы используете облачную консоль, в разделе **Моя компания** укажите название и ИНН компании. Эти данные нужны для подтверждения домена.
1. Перейдите в раздел **Настройки** → **SSO**.
1. Если вы ранее не создавали подключений SSO, нажмите **Создать подключение**. Если уже создавали, в правом верхнем углу нажмите **Подключение**.
1. В разделе **Протокол подключения** выберите **OIDC**.
1. Заполните параметры подключения:

    * **Домен (без @)** — почтовый домен организации, например `example.ru`. После создания подключения домен изменить нельзя.
    * **Client ID** — значение **{{ ui-key.yacloud_org.application.overview.oauth_field_client_id }}**, скопированное из {{ org-full-name }}.
    * **Issuer URL** — адрес поставщика удостоверений: `https://auth.yandex.cloud`.
    * **Client secret** — секрет приложения, сгенерированный в {{ org-full-name }}.
    * **Проверка сессии через IdP** — оставьте значение `Не проверять`. В этом режиме при продлении доступа консоль не проверяет сессию у поставщика удостоверений. Для других [режимов проверки](https://yandex.ru/support2/browser-corporate/ru/constructor/oidc-sso-settings) поставщик должен выдать `refresh token` при входе.

1. Выключите опцию **Аутентификация по SSO/OIDC** в новом подключении. Вы включите ее после настройки приложения в {{ org-full-name }}.
1. Нажмите **Сохранить**.

{% note warning %}

При входе по SSO пользователь должен указать тот же адрес электронной почты, который {{ org-full-name }} передает в поле `email` ID-токена. Домен этого адреса должен совпадать с доменом подключения.

{% endnote %}


### Настройте Redirect URI и параметры безопасности в {{ org-full-name }} {#setup-redirect}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите приложение `browser-cloud-oidc`.
    1. Справа сверху нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:
        1. В поле **{{ ui-key.yacloud_org.application.overview.oauth_field_redirect_uri }}** укажите адрес обратного вызова:
            * `https://browser.yandex.ru/corp/api/sso/saml/callback` — для облачной версии консоли управления;
            * `https://<домен_консоли>/corp/api/sso/saml/callback` — для On-prem версии консоли управления.

            {% note info %}

            Адрес обратного вызова в консоли управления общий для протоколов SAML и OIDC, поэтому наличие `saml` в пути адреса — ожидаемо.

            {% endnote %}

        1. В разделе **{{ ui-key.yacloud_org.organization.apps.AppEditPage.section-security_vCS1Q }}** проверьте настройки:

            * В поле **{{ ui-key.yacloud_org.organization.apps.AppEditPage.field-authentication-methods_hsMDW }}** выберите `{{ ui-key.yacloud_org.organization.apps.AppEditPage.authentication-method-client-secret-post_2finZ }}`. Консоль передает идентификатор и секрет приложения в теле запроса. Вариант `{{ ui-key.yacloud_org.organization.apps.AppEditPage.authentication-method-client-secret-basic_vigV6 }}` можно оставить включенным.
            * Установите чекбокс **{{ ui-key.yacloud_org.organization.apps.AppEditPage.field-require-pkce_9rAab }}**. Консоль использует [PKCE](../../../organization/concepts/applications/oidc.md#pkce) с методом `S256`.

        1. В поле **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-scopes_hEuar }}** убедитесь, что выбраны атрибуты `openid`, `email` и `profile`. Для входа в консоль ID-токен должен содержать идентификатор пользователя `sub` и адрес электронной почты `email`.
        1. Нажмите **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

Чтобы активировать подключение, вернитесь в консоль управления Яндекс Браузера:

1. Откройте раздел **Настройки** → **SSO**.
1. Если вы меняете подключение, отключите аутентификацию по SSO в старом подключении.
1. В новом подключении включите опцию **Аутентификация по SSO/OIDC**.
1. Если вы используете облачную консоль, дождитесь подтверждения домена. Статус можно проверить в разделе **Настройки** → **SSO**.


## Добавьте пользователей {#add-users}

Добавьте пользователей или [группы пользователей](../../../organization/concepts/groups.md) в OIDC-приложение. В консоли управления Яндекс Браузера добавьте каждого пользователя в список администраторов и назначьте ему роли. Роли из {{ org-full-name }} не переносятся в консоль автоматически.

{% include [oidc-manage-users](../../../_includes/organization/oidc-manage-users.md) %}

Добавьте пользователей в приложение:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите приложение `browser-cloud-oidc`.
    1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}**.
    1. Нажмите ![person-plus](../../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
    1. В открывшемся окне выберите нужного пользователя или группу пользователей.
    1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

Добавьте администраторов:

1. В консоли управления Яндекс Браузера перейдите в раздел **Настройки** → **Администраторы**.
1. Нажмите кнопку **Добавить**.
1. Укажите рабочий адрес электронной почты пользователя и назначьте ему роли с нужными правами.
1. Повторите эти действия для каждого пользователя, которому нужен доступ к консоли.

## Убедитесь в корректной работе приложения {#validate}

Чтобы убедиться в корректной работе OIDC-приложения и интеграции с консолью управления Яндекс Браузера для организаций, выполните аутентификацию от имени одного из добавленных администраторов. Для этого:

1. Откройте [страницу входа в облачную консоль](https://browser.yandex.ru/corp/login) или страницу входа по адресу вашей установки.
1. Если вы были авторизованы ранее, выйдите из профиля.
1. На странице аутентификации нажмите **Войти через SSO**.
1. В поле **Почта** укажите рабочий адрес электронной почты и нажмите **Продолжить**.
1. Войдите в учетную запись организации. Если потребуется, пройдите дополнительную проверку.
1. Убедитесь, что в консоли управления отображается ваша рабочая учетная запись и вы можете открыть разделы, доступные вам по роли.

#### Полезные ссылки {#see-also}

* [Настройка входа SSO в Консоль управления по OIDC](https://yandex.ru/support2/browser-corporate/ru/constructor/oidc-sso-settings) — справка Яндекс Браузера для организаций.
* [Создать OIDC-приложение в {{ org-full-name }}](../../../organization/operations/applications/oidc-create.md).
