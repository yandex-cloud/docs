# Создать SAML-приложение в {{ org-full-name }} для интеграции с SonarQube


[SonarQube](https://www.sonarsource.com/products/sonarqube/) — это платформа для автоматического анализа качества исходного кода, которая выявляет ошибки, уязвимости и оценивает покрытие тестами. SonarQube поддерживает SAML-аутентификацию для обеспечения безопасного единого входа пользователей организации.

Чтобы пользователи вашей [организации](../../../organization/concepts/organization.md) могли аутентифицироваться в SonarQube с помощью технологии единого входа по стандарту [SAML](https://ru.wikipedia.org/wiki/SAML), создайте [SAML-приложение](../../../organization/concepts/applications/saml.md) в {{ org-full-name }} и настройте его на стороне {{ org-full-name }} и на стороне SonarQube.

{% include [saml-app-admin-role](../../../_includes/organization/saml-app-admin-role.md) %}

Чтобы дать доступ пользователям вашей организации в SonarQube:

1. [Создайте приложение](#create-app).
1. [Настройте интеграцию](#setup-integration).
1. [Убедитесь в корректной работе приложения](#validate).

## Создайте приложение {#create-app}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
    1. Нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** и в открывшемся окне:
        1. Выберите метод единого входа **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.saml-title_kyofk }}**.
        1. В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** задайте имя создаваемого приложения: `sonarqube-app`.
        1. (Опционально) В поле **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-description_kzkNB }}** задайте описание приложения.
        1. (Опционально) Добавьте [метки](../../../resource-manager/concepts/labels.md):
            1. Нажмите **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
            1. Введите метку в формате `ключ: значение`.
            1. Нажмите **Enter**.
        1. Нажмите **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.

{% endlist %}

## Настройте интеграцию {#setup-integration}

{% note info %}

Настройка SAML-интеграции доступна для SonarQube Developer Edition и выше. 

{% endnote %}

Чтобы настроить интеграцию SonarQube с созданным SAML-приложением в {{ org-full-name }}, выполните настройки на стороне SonarQube и на стороне {{ org-full-name }}.

### Настройте SAML-приложение на стороне SonarQube {#setup-sp}

{% note info %}

Настройку SAML-приложения в SonarQube может проводить пользователь с глобальным разрешением **Administer System**. 

{% endnote %}

1. Чтобы настроить аутентификацию по стандарту SAML на стороне SonarQube, в верхней панели выберите раздел **Administration**, после чего через появившееся меню перейдите в **Configuration** → **General Settings**. В меню **General Settings** выберите раздел **Authentication** → **SAML**.
1. Нажмите кнопку **Create configuration**.

Далее следуйте шагам, описанным ниже:

#### Подключите SonarQube к IdP {#connect-idp}

Настройте связь между SonarQube и {{ org-full-name }}:

1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** скопируйте значения полей **{{ ui-key.yacloud_org.application.overview.saml_field_issuer }}** и **{{ ui-key.yacloud_org.application.overview.saml_field_login }}**.
1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.certificate_section_title }}** нажмите на кнопку **{{ ui-key.yacloud_org.application.overview.certificate_action_download_cert }}** и сохраните файл на своем устройстве.
1. Вернитесь в SonarQube, после чего в меню **Edit SAML configuration**:
    1. В поле **Application ID** оставьте значение по умолчанию — `sonarqube`.
    1. В поле **Provider Name** укажите название поставщика удостоверений, которое будет отображаться на странице входа SonarQube, например `{{ org-full-name }}`.
    1. Вставьте скопированные значения в поля **Provider ID** и **SAML login url**.
    1. Откройте сохраненный файл сертификата в любом текстовом редакторе, скопируйте его содержимое и вставьте в поле **Identity provider certificate**.

#### Сопоставьте атрибуты пользователей {#user-mapping}

Настройте соответствие между полями объектов пользователей в SonarQube и {{ org-full-name }}:

1. В поле **SAML user login attribute** укажите `login`.
1. В поле **SAML user name attribute** укажите `fullname`.
1. (Опционально) В поле **SAML user email attribute** укажите `emailaddress`.
1. Если необходимо, чтобы пользователи в SonarQube при входе добавлялись в одну из групп, добавьте атрибут групп пользователей. Для этого в поле **SAML group attribute** укажите `groups`.
1. Сохраните настройки, нажав кнопку **Save configuration**.
1. (Опционально) Нажмите кнопку **Test configuration** и в открывшейся вкладке проверьте, что интеграция с поставщиком удостоверений работает корректно, атрибуты пользователя передаются и нет ошибок.
1. Нажмите кнопку **Enable configuration**.

#### Установите публичный URL {#set-domain}

В меню **General Settings** перейдите из раздела **Authentication** в раздел **General**. В блоке **General** введите в поле **Server base URL** адрес `https://<your-domain>`.

#### Сопоставьте группы пользователей {#group-mapping}

{% note info %}

Если не настроить сопоставление групп, все пользователи будут при входе добавлены в группу по умолчанию — `sonar-users`.

{% endnote %}

Вы можете настроить, в какую группу будут добавлены пользователи при входе, для этого необходимо создать группы на стороне SonarQube:

1. Вверху страницы из раздела **Configuration** перейдите в **Security** → **Groups**.
1. Нажмите кнопку **Create Group**.
1. В поле **Name** введите имя группы, например, `test-group`. Группу необходимо будет создать при настройке приложения на стороне {{ org-full-name }}.
1. Нажмите кнопку **Create**.
1. Чтобы настроить разрешения для группы:
    1. В меню **Security** перейдите из раздела **Groups** в раздел **Global Permissions**.
    1. Справа от группы `test-group` отметьте нужные разрешения.

### Настройте SAML-приложение на стороне {{ org-full-name }} {#setup-idp}

#### Настройте эндпоинты поставщика услуг {#sp-endpoints}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. В правом верхнем углу нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:  
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-entity-id_snAsX }}** укажите значение `sonarqube`.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-acs-urls_eQcJr }}** укажите адрес `https://<your-domain>/oauth2/callback/saml`.
      1. Нажмите **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

#### Настройте атрибуты пользователей {#user-attributes}

Настройте атрибуты пользователей для интеграции с SonarQube:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
    1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное приложение.
    1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.attributes_to71e }}**.
    1. Убедитесь, что атрибуты настроены следующим образом:

        Атрибут | Значение
        --- | ---
        `login` | `SubjectClaims.preferred_username`
        `fullname` | `SubjectClaims.name`
        `emailaddress` (опционально) | `SubjectClaims.email`

    1. Если какого-то атрибута нет, добавьте его. Для этого в правом верхнем углу страницы нажмите ![plus](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.action_add_attribute }}** и в открывшемся окне:
        1. В поле **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** укажите имя атрибута, например `login`.
        1. В поле **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_value_dgUAv }}** выберите значение атрибута из таблицы выше, например `SubjectClaims.preferred_username`.
        1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

Если вы настроили сопоставление групп пользователей на стороне SonarQube, добавьте атрибут группы пользователей. Для этого:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

    1. В правом верхнем углу страницы нажмите ![circles-3-plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAttributesPage.action_add_group_attribute_cGM1b }}** и в открывшемся окне:
       1. В поле **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** укажите `groups`.
       1. В поле **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_group_attribute_value_oxrpu }}** выберите `{{ ui-key.yacloud_org.organization.apps.field_group_assigned_amGdu }}`.
       1. В поле **Значение** укажите `GroupClaims.name`.
       1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

Подробнее о настройке атрибутов смотрите [Настройте атрибуты пользователей и групп](../../../organization/operations/applications/saml-create.md#setup-attributes).

### Добавьте пользователей {#add-users}

Чтобы пользователи вашей организации могли аутентифицироваться в SonarQube с помощью SAML-приложения {{ org-full-name }}, необходимо явно добавить в ваше SAML-приложение нужных пользователей и/или [группы пользователей](../../../organization/concepts/groups.md).

{% include [saml-manage-users](../../../_includes/organization/saml-manage-users.md) %}

1. Если вы настроили сопоставление групп пользователей на стороне SonarQube, [создайте](../../../organization/operations/create-group.md) необходимую [группу](../../../organization/concepts/groups.md):

    {% list tabs group=instructions %}

    - Интерфейс {{ cloud-center }} {#cloud-center}

        1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
        1. На панели слева выберите ![groups](../../../_assets/console-icons/persons.svg) **{{ ui-key.yacloud_org.pages.groups }}**.
        1. В правом верхнем углу страницы нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.entity.group.action_create }}**.
        1. Задайте название `test-group`.
        1. Нажмите **{{ ui-key.yacloud_org.groups.action_create-group }}**.
        1. Добавьте пользователей в группу:
            1. Перейдите на вкладку **{{ ui-key.yacloud_org.entity.group.title_tab-members }}**.  
            1. Нажмите **{{ ui-key.yacloud_org.entity.group.action_add-member }}**.
            1. В открывшемся окне выберите нужных пользователей.
            1. Нажмите **{{ ui-key.yacloud.common.save }}**.

    {% endlist %}

1. Добавьте пользователей в приложение:

    {% list tabs group=instructions %}

    - Интерфейс {{ cloud-center }} {#cloud-center}

        1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
        1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное приложение.
        1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}**.
        1. Нажмите ![person-plus](../../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
        1. В открывшемся окне выберите нужного пользователя или группу пользователей.
        1. Нажмите **{{ ui-key.yacloud.common.add }}**.

    {% endlist %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

## Убедитесь в корректной работе приложения {#validate}

Чтобы убедиться в корректной работе SAML-приложения и интеграции с SonarQube, выполните аутентификацию в SonarQube от имени одного из добавленных в приложение пользователей. Для этого:

1. В браузере перейдите по адресу вашего экземпляра SonarQube (например, `https://<your-domain>`).
1. Если вы были авторизованы в SonarQube, выйдите из профиля.
1. На странице аутентификации SonarQube нажмите **Log in with SAML**.
1. На странице аутентификации {{ yandex-cloud }} укажите адрес электронной почты и пароль пользователя. Пользователь должен быть добавлен в приложение или состоять в группе, добавленной в приложение.
1. Убедитесь, что вы аутентифицировались в SonarQube.
1. Если вы настроили сопоставление групп, перейдите в профиль пользователя в SonarQube и убедитесь, что в блоке **Groups** отображается соответствующая группа.