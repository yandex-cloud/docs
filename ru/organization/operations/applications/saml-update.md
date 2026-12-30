---
title: Как изменить SAML-приложение в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете изменить SAML-приложение в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/saml-update.md
    type: text/markdown
    title: Markdown version
---

# Изменить SAML-приложение в {{ org-full-name }}


{% include [saml-app-admin-role](../../../_includes/organization/saml-app-admin-role.md) %}

## Измените базовые настройки приложения {#update-basic-settings}

Чтобы изменить базовые настройки [SAML-приложения](../../concepts/applications/saml.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-name_d22aF }}** измените имя приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) {{ yandex-cloud }}). Имя должно быть уникальным в пределах организации и соответствовать требованиям:

          {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-description_cjpok }}** измените описание приложения.
      1. {% include [app-update-change-icon-console](../../../_includes/organization/app-update-change-icon-console.md) %}
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-labels_uT2D2 }}** добавьте новые [метки](../../../resource-manager/concepts/labels.md) с помощью кнопки **{{ ui-key.yacloud.component.label-set.button_add-label }}**. Чтобы удалить существующую метку, используйте значок ![xmark](../../../_assets/console-icons/xmark.svg).

  1. В блоке **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.section-service-provider_83p1J }}**:

      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-entity-id_snAsX }}** укажите уникальный идентификатор поставщика услуг (Service Provider). Значение должно совпадать на стороне поставщика услуг и на стороне {{ org-full-name }}.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-acs-urls_eQcJr }}** укажите URL-адрес, на который {{ org-full-name }} будет отправлять SAML-ответ. Чтобы указать несколько адресов, нажмите **{{ ui-key.yacloud_org.organization.apps.SamlAppAcsUrlsField.add-acs-url_eMunC }}**. ACS URL должен соответствовать схеме `https`. Использовать протокол без шифрования допускается только в целях тестирования на локальном хосте (значения `http://127.0.0.1` и `http://localhost`).
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-logout-url_sLuRl }}** укажите адрес, по которому поставщик удостоверений отправляет SAML-ответ после успешного выхода пользователя из системы.
      1. В поле **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-signature-mode_ipXQ7 }}** укажите элементы SAML-ответа, которые будут подписываться электронной подписью:

          * `{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.signature-mode-assertions_thJgN }}` — только передаваемые атрибуты пользователя;
          * `{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.signature-mode-response_x7SKD }}` — весь SAML-ответ целиком;
          * `{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.signature-mode-response-and-assertions_u2j6T }}` — целиком весь SAML-ответ и (отдельно) передаваемые атрибуты.
      1. {% include [app-update-turn-visibility-onoff-console](../../../_includes/organization/app-update-turn-visibility-onoff-console.md) %}

          Если видимость приложения включена:

          1. В поле **Sign On URL** задайте или измените точку входа в приложение, которая будет открываться у пользователей при переходе по ссылке из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на портале [Мой аккаунт](../../concepts/my-account.md).

              {% include [app-no-sign-on-url](../../../_includes/organization/app-no-sign-on-url.md) %}

          1. В поле **Отображаемое название** задайте или измените название, которое будет отображаться для приложения у пользователей на портале [Мой аккаунт](../../concepts/my-account.md).

              {% include [app-no-display-name](../../../_includes/organization/app-no-display-name.md) %}

  1. (Опционально) Активируйте опцию **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.RequestSigningSection.field-request-signing }}**, чтобы принимать только запросы, подписанные одним из добавленных сертификатов. Добавьте сертификаты:

      1. Нажмите **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.add-cert-action }}**.
      1. В открывшемся окне выберите способ добавления и прикрепите файл или укажите текст вашего сертификата.
      1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.

      Для работы функциональности требуется загрузить сертификат с открытым ключом, полученный у поставщика услуг, который будет использоваться для проверки подписи.

  1. (Опционально) Активируйте опцию **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.field-encrypt-response }}**, чтобы SAML-ответ шифровался с помощью выбранного сертификата:

      1. Выберите **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.field-encode-data-algo }}** и **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.field-encode-key-algo }}**.
      1. Добавьте сертификат:

          1. Нажмите **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.add-cert-action }}**.
          1. В открывшемся окне выберите способ добавления и прикрепите файл или укажите текст вашего сертификата.
          1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.

      Для работы функциональности требуется загрузить сертификат с открытым ключом, полученный у поставщика услуг, который будет использоваться для шифрования.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для изменения SAML-приложения:

     ```bash
     yc organization-manager idp application saml application update --help
     ```
  
  1. Выполните команду:

     ```bash
     yc organization-manager idp application saml application update \
       --id <идентификатор_приложения> \
       --new-name <имя_приложения> \
       --description <описание_приложения> \
       --visible-in-my-apps=true \
       --display-name "<название_приложения>" \
       --labels <ключ>=<значение>[,<ключ>=<значение>]
     ```

     Где:

     * `--id` — идентификатор SAML-приложения. Обязательный параметр.
     * `--new-name` — новое имя SAML-приложения. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `--description` — новое описание SAML-приложения.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках поставщика услуг](#update-sp). Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.
     * `--labels` — новый список [меток](../../../resource-manager/concepts/labels.md). Можно указать одну или несколько меток через запятую в формате `<ключ1>=<значение1>,<ключ2>=<значение2>`.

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

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле новые параметры SAML-приложения:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
       organization_id = "<идентификатор_организации>"
       name            = "<новое_имя_приложения>"
       description     = "<новое_описание_приложения>"
       visible_in_my_apps = true
       display_name       = "<название_приложения>"
       labels          = {
         "<ключ>" = "<значение>"
       }
     }
     ```

     Где:

     * `name` — новое имя SAML-приложения. Имя должно быть уникальным в пределах организации и соответствовать требованиям:

       {% include [group-name-format](../../../_includes/organization/group-name-format.md) %}

     * `description` — новое описание SAML-приложения.
     * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md). Чтобы показать приложение добавленным пользователям, укажите `true` и [задайте адрес входа в настройках поставщика услуг](#update-sp). Чтобы скрыть приложение, укажите `false`.
     * `display_name` — название приложения на портале. Необязательный параметр.
     * `labels` — новые [метки](../../../resource-manager/concepts/labels.md).

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_saml_application` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application).

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

- API {#api}

    Воспользуйтесь методом REST API [update](../../idp/application/saml/api-ref/Application/update.md) для ресурса [Application](../../idp/application/saml/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/saml/api-ref/grpc/Application/update.md).

    Чтобы показать приложение добавленным пользователям на портале [Мой аккаунт](../../concepts/my-account.md), передайте `true` в поле `visibleInMyApps` и [задайте адрес входа в настройках поставщика услуг](#update-sp). Название приложения на портале укажите в поле `displayName`. В gRPC API используйте поля `visible_in_my_apps` и `display_name`. В поле `updateMask` (`update_mask` в gRPC API) перечислите только изменяемые поля.

{% endlist %}

## Измените конфигурацию поставщика услуг {#update-sp}

Чтобы изменить конфигурацию поставщика услуг в SAML-приложении:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. {% include [saml-app-update-sp-settings](../../../_includes/organization/saml-app-update-sp-settings.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для изменения конфигурации поставщика услуг:

     ```bash
     yc organization-manager idp application saml application update --help
     ```

  1. Выполните команду:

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

  1. В описании SAML-приложения измените параметры поставщика услуг. Сохраните остальные настройки приложения, в том числе `visible_in_my_apps` и `display_name`:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
       organization_id = "<идентификатор_организации>"
       name            = "<имя_приложения>"

       service_provider = {
         sign_on_url = "<адрес_входа>"
         entity_id = "<идентификатор_поставщика_услуг>"
         acs_urls = [
           {
             url = "URL"
           }
         ]
       }

       security_settings = {
         signature_mode = "RESPONSE_AND_ASSERTIONS"
         response_encryption = {
           require_response_encryption = true
           encryption_certificate_id  = "<идентификатор_сертификата>"
         }
       }
     }
     ```

     Где:

     * `entity_id` — новый уникальный идентификатор поставщика услуг (Service Provider). Значение должно совпадать на стороне поставщика услуг и на стороне {{ org-full-name }}.
     * `acs_urls` — новые URL-адреса, на которые {{ org-full-name }} будет отправлять SAML-ответ. ACS URL должен соответствовать схеме `https`. Использовать протокол без шифрования допускается только в целях тестирования на локальном хосте (значения `http://127.0.0.1` и `http://localhost`).
     * `sign_on_url` — адрес, по которому пользователь начинает вход в приложение с портала [Мой аккаунт](../../concepts/my-account.md). Без этого адреса приложение не отображается на портале.
     * `signature_mode` — новые элементы SAML-ответа, которые будут подписываться электронной подписью. Возможные значения:
       * `ASSERTIONS` — только передаваемые атрибуты пользователя;
       * `RESPONSE` — весь SAML-ответ целиком;
       * `RESPONSE_AND_ASSERTIONS` — целиком весь SAML-ответ и (отдельно) передаваемые атрибуты пользователя.
     * `response_encryption` — настройки [шифрования утверждений в SAML-ответах](../../concepts/applications/saml.md#saml-idp-setup). Для шифрования {{ org-full-name }} использует открытый ключ из сертификата поставщика услуг. Параметры шифрования:
       * `require_response_encryption` — включает шифрование SAML-ответов. По умолчанию шифрование отключено.
       * `encryption_certificate_id` — идентификатор сертификата поставщика услуг, загруженного для приложения с типом `ENCRYPT_RESPONSE`. Обязателен при включенном шифровании.
       * `data_encryption_algorithm` — алгоритм шифрования данных. Необязательный параметр, по умолчанию `AES_128_CBC`.
       * `key_encryption_algorithm` — алгоритм шифрования ключа шифрования данных. Необязательный параметр, по умолчанию `RSA_OAEP_SHA1`.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_saml_application` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application).

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

- API {#api}

    Воспользуйтесь методом REST API [update](../../idp/application/saml/api-ref/Application/update.md) для ресурса [Application](../../idp/application/saml/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/saml/api-ref/grpc/Application/update.md).

    В поле `serviceProvider.signOnUrl` (`service_provider.sign_on_url` в gRPC API) укажите адрес входа в приложение с портала [Мой аккаунт](../../concepts/my-account.md). В поле `updateMask` (`update_mask` в gRPC API) перечислите только изменяемые поля.

    Чтобы включить шифрование утверждений в SAML-ответах:

    1. Загрузите сертификат поставщика услуг с помощью метода REST API [upload](../../idp/application/saml/api-ref/SignatureCertificate/upload.md) для ресурса [SignatureCertificate](../../idp/application/saml/api-ref/SignatureCertificate/index.md) или вызова gRPC API [SignatureCertificateService/Upload](../../idp/application/saml/api-ref/grpc/SignatureCertificate/upload.md). Передайте идентификатор приложения в поле `applicationId` (`application_id` в gRPC API), содержимое файла сертификата в поле `content` и значение `ENCRYPT_RESPONSE` в поле `type`.
    1. После загрузки обновите приложение. В объекте `securitySettings.responseEncryption` укажите `requireResponseEncryption: true` и передайте идентификатор загруженного сертификата в поле `encryptionCertificateId`. В gRPC API используйте объект `security_settings.response_encryption` и поля `require_response_encryption` и `encryption_certificate_id`.

{% endlist %}

## Измените сертификат ключа проверки электронной подписи {#update-cert}

{% include [saml-app-cert-intro-phrase](../../../_includes/organization/saml-app-cert-intro-phrase.md) %}

В любой момент вы можете выпустить любое количество новых сертификатов ключа проверки электронной подписи для SAML-приложения. Для этого:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное SAML-приложение.
  1. На вкладке **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** в блоке **{{ ui-key.yacloud_org.application.overview.certificate_section_title }}** нажмите кнопку **{{ ui-key.yacloud_org.application.overview.certificate_action_manage_certs }}** и в открывшемся окне:

      1. Нажмите кнопку **{{ ui-key.yacloud_org.cloud-components.manage-cert-dialog.action-generate-new-certificate }}**. В результате будет создан новый сертификат, который отобразится в списке.
      1. Чтобы активировать новый сертификат, в строке с этим сертификатом включите опцию **{{ ui-key.yacloud_org.cloud-components.manage-cert-dialog.table.column-active }}**.

          {% include [saml-app-cert-update-warn](../../../_includes/organization/saml-app-cert-update-warn.md) %}

      1. Чтобы скачать новый сертификат, в строке с этим сертификатом нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrow-down-to-line](../../../_assets/console-icons/arrow-down-to-line.svg) **{{ ui-key.yacloud.common.download }}**.
      1. Чтобы удалить сертификат, в строке с этим сертификатом нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**, после чего подтвердите удаление. Удалить можно только неактивный сертификат.
      1. Нажмите кнопку **{{ ui-key.yacloud.common.close }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания нового сертификата:

     ```bash
     yc organization-manager idp application saml signature-certificate create --help
     ```

  1. Создайте новый сертификат:

     ```bash
     yc organization-manager idp application saml signature-certificate create \
       --application-id <идентификатор_приложения>
     ```

     Где:

     * `--application-id` — идентификатор SAML-приложения.

     Результат:

     ```text
     id: ajeq9jfrmc5t********
     application_id: ek0o663g4rs2********
     created_at: "2025-10-21T10:14:17.861652377Z"
     ```

     Сохраните идентификатор сертификата — он потребуется для активации сертификата.

  1. Посмотрите список сертификатов приложения:

     ```bash
     yc organization-manager idp application saml signature-certificate list \
       --application-id <идентификатор_приложения>
     ```

  1. Получите текущие настройки приложения и сохраните используемый режим подписи из поля `security_settings.signature_mode`:

     ```bash
     yc organization-manager idp application saml application get \
       --id <идентификатор_приложения>
     ```

  1. Выберите новый сертификат в настройках приложения, сохранив текущий режим подписи:

     ```bash
     yc organization-manager idp application saml application update \
       --id <идентификатор_приложения> \
       --signature-certificate-id <идентификатор_сертификата> \
       --signature-mode <текущий_режим_подписи>
     ```

     Где:

     * `--id` — идентификатор SAML-приложения.
     * `--signature-certificate-id` — идентификатор нового сертификата, полученный при создании.
     * `--signature-mode` — текущий режим подписи в формате CLI: `assertions`, `response` или `response-and-assertions` для значений `ASSERTIONS`, `RESPONSE` или `RESPONSE_AND_ASSERTIONS` соответственно.

     {% include [saml-app-cert-update-warn](../../../_includes/organization/saml-app-cert-update-warn.md) %}

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле ресурс для создания нового сертификата:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_signature_certificate" "cert" {
       application_id = "<идентификатор_приложения>"
       name           = "<имя_сертификата>"
     }
     ```

     Где:

     * `application_id` — идентификатор SAML-приложения.
     * `name` — имя сертификата.

     Подробнее о параметрах ресурса `yandex_organizationmanager_idp_application_saml_signature_certificate` читайте в [документации провайдера]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_signature_certificate).

  1. Создайте ресурс:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

  1. После создания нового сертификата укажите его идентификатор в параметре `security_settings.signature_certificate_id` существующего ресурса `yandex_organizationmanager_idp_application_saml_application`:

     ```hcl
     security_settings = {
       signature_certificate_id = yandex_organizationmanager_idp_application_saml_signature_certificate.cert.id
       signature_mode           = "<текущий_режим_подписи>"
     }
     ```

     Блок `security_settings` размещается на верхнем уровне ресурса приложения, а не внутри `service_provider`. Сохраните текущий `signature_mode` и остальные параметры ресурса.

     {% include [saml-app-cert-update-warn](../../../_includes/organization/saml-app-cert-update-warn.md) %}
  
  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить изменения ресурсов и их настройки можно в [интерфейсе {{ cloud-center }}]({{ link-org-cloud-center }}).

- API {#api}

  Воспользуйтесь методом REST API [SignatureCertificate.Create](../../idp/application/saml/api-ref/SignatureCertificate/create.md) для ресурса [SignatureCertificate](../../idp/application/saml/api-ref/SignatureCertificate/index.md) или вызовом gRPC API [SignatureCertificateService/Create](../../idp/application/saml/api-ref/grpc/SignatureCertificate/create.md).

{% endlist %}

## Измените атрибуты пользователей и групп {#update-attributes}

Чтобы изменить атрибуты, которые будут передаваться из {{ org-full-name }} поставщику услуг:

{% include [saml-app-update-assertions](../../../_includes/organization/saml-app-update-assertions.md) %}

## Измените список пользователей и групп приложения {#users-and-groups}

Измените список пользователей вашей [организации](../../concepts/organization.md), которые могут аутентифицироваться во внешнем приложении с помощью SAML-приложения:

{% include [saml-app-update-users-groups](../../../_includes/organization/saml-app-update-users-groups.md) %}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](./saml-create.md)
* [{#T}](./scim-create.md)
* [{#T}](./saml-deactivate-remove.md)
* [{#T}](../add-account.md)
* [{#T}](../../concepts/applications/saml.md)
* [{#T}](../manage-groups.md)
