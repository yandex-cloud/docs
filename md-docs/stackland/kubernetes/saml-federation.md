[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Подключить SAML-федерацию

# Подключить SAML-федерацию

SAML-федерация позволяет пользователям входить в систему с помощью учетных записей из внешнего провайдера идентификации (IdP).

{% note info %}

Для настройки SAML-федерации необходимы права администратора кластера.

{% endnote %}

## Перед началом работы {#before-you-begin}

Подготовьте следующую информацию о вашем провайдере идентификации:

* URL для единого входа (SSO URL).
* Идентификатор издателя (Issuer).
* Сертификат в формате PEM для проверки подписи SAML-ответов.

## Создать SAML-федерацию {#create-federation}

{% list tabs group=instructions %}

- CLI {#cli}

  1. Создайте файл с описанием SAML-федерации `saml-federation.yaml`:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: SAMLFederation
      metadata:
        name: my-federation
      spec:
        description: "SAML Federation for corporate users"
        cookieMaxAge: "43200s"  # 12 hours
        issuer: "https://idp.example.com/realms/my-realm"
        ssoBinding: POST
        ssoUrl: "https://idp.example.com/realms/my-realm/protocol/saml"
        autoCreateAccountOnLogin: true
        caseInsensitiveNameIds: false
        securitySettings:
          encryptedAssertions: false
          forceAuthn: true
        certificates:
          - name: "idp-certificate"
            description: "IdP signing certificate"
            data: |
              -----BEGIN CERTIFICATE-----
              <содержимое сертификата>
              -----END CERTIFICATE-----
      ```

      Где:

      * `name` — имя федерации.
      * `description` — описание федерации.
      * `cookieMaxAge` — время жизни cookie сессии.
      * `issuer` — идентификатор издателя из настроек IdP.
      * `ssoUrl` — URL для единого входа из настроек IdP.
      * `autoCreateAccountOnLogin` — автоматически создавать пользователя при первом входе.
      * `forceAuthn` — требовать повторную аутентификацию при каждом входе.
      * `certificates` — список сертификатов для проверки подписи SAML-ответов.

  1. Примените конфигурацию:

      ```bash
      kubectl apply -f saml-federation.yaml
      ```

  1. Проверьте статус федерации:

      ```bash
      kubectl get samlfederation my-federation -o yaml
      ```

{% endlist %}

## Настроить маппинг групп {#group-mapping}

Маппинг групп позволяет автоматически добавлять пользователей из федерации в локальные группы на основе их членства в группах IdP.

{% list tabs group=instructions %}

- CLI {#cli}

  1. Создайте локальные группы в Identity and Access Management через консоль управления или дождитесь их создания.

  1. Добавьте настройки маппинга групп в спецификацию федерации:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: SAMLFederation
      metadata:
        name: my-federation
      spec:
        # ... other settings ...
        groupMapping:
          enabled: true
          mapping:
            - externalId: idp-admins
              internalName: stackland-cluster-admins
            - externalId: idp-developers
              internalName: developers
      ```

      Где:

      * `externalId` — имя группы в IdP.
      * `internalName` — имя локальной группы в Identity and Access Management.

  1. Примените изменения:

      ```bash
      kubectl apply -f saml-federation.yaml
      ```

  1. Проверьте статус синхронизации групп:

      ```bash
      kubectl get samlfederation my-federation -o jsonpath='{.status.groupMapping}'
      ```

{% endlist %}

## Настроить IdP {#configure-idp}

После создания федерации в Stackland настройте ваш провайдер идентификации:

1. Дождитесь готовности федерации и получите полный адрес для приема SAML-ответов (ACS URL). Этот же адрес служит идентификатором поставщика услуг (SP Entity ID):

    ```bash
    kubectl wait samlfederation/my-federation --for=condition=Ready --timeout=5m
    kubectl get samlfederation my-federation --allow-missing-template-keys=false \
      -o jsonpath='https://{.status.federation.acsDomain}/federations/{.status.federation.id}{"\n"}'
    ```

1. В настройках IdP укажите полученный адрес в полях ACS URL и SP Entity ID / Audience. В Keycloak полю SP Entity ID соответствует **Client ID**. Поле `acsDomain` содержит только домен, без схемы и пути; использовать его отдельно нельзя.
1. Передавайте логин пользователя в `NameID`: из него Identity and Access Management заполняет `preferred_username`. При `caseInsensitiveNameIds: true` логин приводится к нижнему регистру. Отдельный SAML-атрибут `preferred_username` Identity and Access Management игнорирует.
1. При необходимости передавайте отображаемое имя и электронную почту:

    | Атрибут профиля | Поддерживаемые SAML-атрибуты |
    | --- | --- |
    | Имя | `name`, `displayName`, `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name` |
    | Электронная почта | `email`, `emailAddress`, `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` |

1. Для сопоставления групп передавайте группы в одном из атрибутов: `member`, `http://schemas.xmlsoap.org/claims/group` или `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`. Регистр имени атрибута не учитывается. У `SAMLFederation` нет настраиваемого поля `groupsClaim`.

## Проверить работу федерации {#test-federation}

1. Откройте консоль управления Stackland.
1. На странице входа выберите вход через федерацию.
1. Выполните вход с учетными данными из вашего IdP.
1. После успешного входа проверьте, что пользователь появился в списке пользователей Identity and Access Management.

## Обновить сертификат {#update-certificate}

Для обновления сертификата без простоя:

1. Добавьте новый сертификат в список `certificates` с другим именем.
1. Примените изменения.
1. После успешной синхронизации удалите старый сертификат из списка.
1. Примените изменения повторно.

## Что дальше {#what-is-next}


* [Создайте группы пользователей](../operations/iam/create-group.md)
* [Назначьте права доступа](../operations/iam/assign-role.md)
* [Отключите встроенных пользователей](../operations/iam/disable-local-users.md)