# Создать SAML-приложение в {{ org-full-name }} для интеграции с MWS


[МТС Web Services (MWS)](https://mws.ru/) — это экосистема сервисов и платформенных решений для построения IT-инфраструктуры и управления ею. MWS поддерживает SAML-аутентификацию для единого входа пользователей организации.

Чтобы пользователи вашей [организации](../../../organization/concepts/organization.md) могли входить в MWS по стандарту SAML, создайте [SAML-приложение](../../../organization/concepts/applications/saml.md) в {{ org-full-name }} и настройте интеграцию на стороне {{ org-full-name }} и MWS.

{% include [saml-app-admin-role](../../../_includes/organization/saml-app-admin-role.md) %}

Чтобы настроить единый вход в MWS:

1. [Создайте аккаунт в MWS](#mws-account).
1. [Создайте SAML-приложение](#create-app).
1. [Настройте интеграцию](#setup-integration).
1. [Проверьте работу приложения](#validate).

## Создайте аккаунт в MWS {#mws-account}

Если у вас нет аккаунта в MWS, создайте его:

1. На [странице входа в консоль MWS](https://console.mws.ru/) нажмите кнопку **Войти через МТС ID**.
1. Создайте аккаунт МТС ID: введите номер телефона и код подтверждения из СМС. Номер будет привязан к аккаунту, и его нельзя будет заменить.
1. Создайте аккаунт MWS: введите адрес электронной почты, подтвердите регистрацию по ссылке из письма и примите условия пользовательского соглашения.

## Создайте SAML-приложение {#create-app}

1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
1. Нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:
    1. Выберите метод единого входа **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.saml-title_kyofk }}**.
    1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** задайте имя приложения, например `mws-saml-app`.
    1. При необходимости задайте описание и добавьте [метки](../../../resource-manager/concepts/labels.md).
    1. Нажмите **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.
1. Откройте созданное приложение. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** нажмите **{{ ui-key.yacloud_org.application.overview.idp_section_download_metadata_action }}**. Сохраните файл: он понадобится для настройки MWS.

## Настройте интеграцию {#setup-integration}

### Настройте федерацию в MWS {#setup-sp}

1. Войдите в [консоль организации MWS](https://org.mws.ru/) и выберите раздел **Федерации**.
1. Нажмите кнопку **Создать** и настройте федерацию:
    1. Задайте имя федерации.
    1. При необходимости выберите роли, которые будут назначены пользователям, аутентифицированным через федерацию. Подробнее о настройке ролей федеративных пользователей читайте в [документации MWS](https://mws.ru/docs/cloud-platform/org-rm/general/federation-create.html).
    1. Укажите время сессии, по истечении которого пользователю необходимо будет повторно пройти аутентификацию.
    1. При необходимости введите описание федерации.
1. Нажмите кнопку **Создать**.
1. В созданной федерации нажмите **Добавить IdP**.
1. На шаге **Основное** выберите протокол **SAML 2.0** и нажмите **Далее**.
1. На шаге **Конфигурация** при необходимости включите **Force Login** или **Force Logout**. В блоке **SAML-метаданные** нажмите **Вставить XML из файла** и загрузите файл метаданных SAML-приложения. Нажмите **Далее**.
1. На шаге **Атрибуты и условия** напротив атрибута `mws.subject` в поле **IdP** введите `login`. Нажмите **Далее**.
1. На шаге **Проверка** проверьте настройки и нажмите **Создать**.
1. На странице созданного IdP скопируйте значения **Issuer (EntityID)** и **Callback URL (ACS)**. Они понадобятся для настройки SAML-приложения.

### Настройте SAML-приложение {#setup-idp}

1. В [{{ org-full-name }}]({{ link-org-cloud-center }}) выберите созданное SAML-приложение.
1. Справа сверху нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:
    1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-entity-id_snAsX }}** вставьте значение **Issuer (EntityID)** из MWS.
    1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-acs-urls_eQcJr }}** вставьте значение **Callback URL (ACS)** из MWS.
    1. Нажмите **{{ ui-key.yacloud.common.save }}**.
1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.attributes_to71e }}**.
1. Нажмите ![plus](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.action_add_attribute }}** и в открывшемся окне:
    1. В поле **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** введите `login`.
    1. В поле **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_value_dgUAv }}** выберите `SubjectClaims.preferred_username`.
    1. Нажмите **{{ ui-key.yacloud.common.add }}**.

### Добавьте пользователей {#add-users}

Добавьте в SAML-приложение пользователей или [группы пользователей](../../../organization/concepts/groups.md), которым нужен доступ в MWS.

{% include [saml-manage-users](../../../_includes/organization/saml-manage-users.md) %}

1. В [{{ org-full-name }}]({{ link-org-cloud-center }}) выберите созданное приложение.
1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}**.
1. Нажмите ![person-plus](../../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
1. Выберите пользователей или группы и нажмите **{{ ui-key.yacloud.common.add }}**.

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

## Проверьте работу приложения {#validate}

Чтобы проверить интеграцию, выполните вход в MWS от имени пользователя, добавленного в приложение:

1. В [консоли организации MWS](https://org.mws.ru/) выберите раздел **Федерации**, затем выберите созданный IdP.
1. На вкладке **Основное** скопируйте значение **Sign In URL**.
1. Выйдите из аккаунта MWS и перейдите по скопированной ссылке.
1. На странице аутентификации {{ yandex-cloud }} войдите от имени пользователя, добавленного в приложение, или пользователя из добавленной группы.
1. Убедитесь, что вы вошли в MWS.
