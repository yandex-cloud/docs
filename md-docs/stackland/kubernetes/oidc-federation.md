[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Подключить OIDC-федерацию

# Аутентификация через OpenID Connect

Начиная с версии 26.4.0, Stackland поддерживает аутентификацию пользователей во внешнем провайдере идентификации (IdP) по протоколу OpenID Connect (OIDC). Для подключения IdP администратор создает ресурс `OIDCFederation`. После этого пользователи могут входить в консоль управления со своими корпоративными учетными записями.

В этом руководстве вы подключите существующий Keycloak к Stackland, настроите сопоставление групп и проверите вход пользователя. Для другого OIDC-провайдера порядок действий тот же, но адреса endpoint и настройки клиента нужно получить у администратора IdP.

Создание, изменение и удаление OIDC-федераций выполняются через Kubernetes API с помощью `kubectl`.

## Перед началом работы {#before-you-begin}

Убедитесь, что у вас есть:

* Кластер Stackland версии 26.4.0 или новее с включенным компонентом [Identity and Access Management](../concepts/components/iam.md).
* Доступ к Kubernetes API кластера через `kubectl` с правами администратора кластера.
* Доступ администратора к realm в Keycloak и учетная запись пользователя для проверки входа.
* HTTPS-адрес Keycloak, доступный из кластера и из браузеров пользователей. Из кластера должны быть доступны все endpoint, указанные в федерации.
* Сертификаты удостоверяющих центров (CA) в формате PEM, если TLS-сертификат IdP выдан собственным CA.


Подготовьте адрес страницы аутентификации Stackland. По умолчанию он имеет вид `https://auth.sys.<домен_кластера>`, а адрес консоли — `https://console.sys.<домен_кластера>`. Домен кластера можно получить командой:

```bash
kubectl get platformenvironments main -o jsonpath='{.status.clusterDomain}'
```


В примере используются realm `stackland`, клиент `stackland` и федерация `keycloak-oidc`. Замените `https://idp.example.com` на адрес вашего Keycloak, а `<домен_кластера>` — на домен вашей установки.

Если пользователями и группами будет управлять SCIM, используйте [отдельную федерацию и настройки для SCIM](../operations/iam/configure-scim.md#federation): автосоздание пользователей и сопоставление групп из примера ниже для нее не подходят.

## Настройте клиент в IdP {#configure-idp}

1. В административной консоли Keycloak выберите realm `stackland`.
1. В разделе **Clients** создайте клиент со следующими параметрами:

    | Параметр | Значение |
    | --- | --- |
    | **Client type** | `OpenID Connect` |
    | **Client ID** | `stackland` |
    | **Client authentication** | `On` |
    | **Standard flow** | Включен |
    | **Valid redirect URIs** | `https://auth.sys.<домен_кластера>/federations/keycloak-oidc` |

    Адрес возврата состоит из адреса страницы аутентификации, пути `/federations/` и имени будущего ресурса `OIDCFederation`. Укажите его полностью, без wildcard и параметров запроса. Если имя федерации или адрес страницы аутентификации отличаются от примера, измените адрес возврата соответственно.

1. Сохраните клиент. На вкладке **Credentials** скопируйте **Client Secret** — он понадобится для создания секрета в кластере.
1. Убедитесь, что клиенту доступны scopes `openid`, `email` и `profile`.

Подробнее о настройках клиента см. в [документации Keycloak](https://www.keycloak.org/docs/latest/server_admin/index.html#_oidc_clients).

Для подключения нужны адреса endpoint вашего IdP. Их можно найти в документе OpenID Connect Discovery. В Keycloak он доступен по адресу `https://idp.example.com/realms/stackland/.well-known/openid-configuration`.

| Поле `OIDCFederation` | Поле Discovery | Адрес для Keycloak из примера |
| --- | --- | --- |
| `authorizationEndpoint` | `authorization_endpoint` | `https://idp.example.com/realms/stackland/protocol/openid-connect/auth` |
| `tokenEndpoint` | `token_endpoint` | `https://idp.example.com/realms/stackland/protocol/openid-connect/token` |
| `userinfoEndpoint` | `userinfo_endpoint` | `https://idp.example.com/realms/stackland/protocol/openid-connect/userinfo` |

Все адреса должны использовать HTTPS. В `OIDCFederation` endpoint задаются явно: адрес Discovery или `issuer` не заменяет эти поля. Поле `userinfoEndpoint` необязательно, если необходимые сведения о пользователе передаются в ID token.

## Настройте передачу групп {#group-mapping}

Сопоставление групп позволяет выдавать пользователю права локальной группы Identity and Access Management на основании его членства в группе IdP. В примере группа Keycloak `stackland-viewers` сопоставляется с системной группой Stackland `stackland-cluster-viewers`, которой назначена роль IAM `viewer`. Группа создается при первоначальной настройке IAM.

1. В Keycloak создайте группу `stackland-viewers` и добавьте в нее пользователя, которым будете проверять вход.
1. Откройте **Clients** → **stackland** → **Client scopes** → **stackland-dedicated**. На вкладке **Mappers** добавьте mapper типа **Group Membership**. Задайте следующие параметры:

    | Параметр | Значение |
    | --- | --- |
    | **Name** | `groups` |
    | **Token Claim Name** | `groups` |
    | **Full group path** | `Off` |
    | **Add to ID token** | `On` |
    | **Add to userinfo** | `On` |

    При такой настройке Keycloak передает короткое имя группы `stackland-viewers` в claim `groups`.

1. В консоли Stackland под администратором откройте **Пользователи и группы** → **Группы** и убедитесь, что группа `stackland-cluster-viewers` существует. Проверьте привязку этой группы к роли `viewer` через административный kubeconfig:

    ```bash
    kubectl get clusteraccessbinding stackland-cluster-viewers -o yaml
    ```

    У привязки должны быть `spec.roleID: viewer`, `spec.subject.kind: Group`, `spec.subject.name: stackland-cluster-viewers` и условие `Ready=True`.

    Если вы хотите использовать собственную локальную группу, [создайте ее](../operations/iam/create-group.md) и [назначьте ей права](../operations/iam/assign-role.md#assign-to-group) до настройки сопоставления. Федерация не создает локальные группы автоматически.


В [манифесте федерации](#create-federation) параметр `groupsClaim: groups` указывает, откуда брать группы пользователя, а `groupMapping` задает соответствие внешних и локальных групп. Для переноса членства нужны обе настройки. Значение `externalId` должно точно совпадать со значением, которое передает IdP. Например, при включенном **Full group path** Keycloak передает `/stackland-viewers`, и в `externalId` нужно указать этот путь.

## Создайте секрет клиента {#create-secret}

1. Создайте файл `oidc-client-secret.yaml`:

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: keycloak-oidc-client
      namespace: stackland-iam
    type: Opaque
    stringData:
      client-secret: "<client_secret_из_IdP>"
    ```

1. Замените `<client_secret_из_IdP>` на секрет, полученный при [настройке клиента в IdP](#configure-idp), и примените манифест:

    ```bash
    kubectl apply -f oidc-client-secret.yaml
    ```

{% note warning %}

Secret с client secret должен находиться в пространстве имен `stackland-iam`. В `clientSecretRef` задаются только имя секрета и ключ внутри него.

Храните файл с секретом в защищенном месте и не добавляйте его в репозиторий. Право на управление `OIDCFederation` следует предоставлять только администраторам, которым уже разрешен доступ к секретам в `stackland-iam`.

{% endnote %}

## Создайте OIDC-федерацию {#create-federation}

1. Создайте файл `oidc-federation.yaml`:

    ```yaml
    apiVersion: iam.stackland.yandex.cloud/v1alpha1
    kind: OIDCFederation
    metadata:
      name: keycloak-oidc
    spec:
      description: "Keycloak OIDC federation"
      clientId: stackland
      clientSecretRef:
        name: keycloak-oidc-client
        key: client-secret
      clientAuthentication: client_secret_basic
      scopes:
        - openid
        - email
        - profile
      authorizationEndpoint: https://idp.example.com/realms/stackland/protocol/openid-connect/auth
      tokenEndpoint: https://idp.example.com/realms/stackland/protocol/openid-connect/token
      userinfoEndpoint: https://idp.example.com/realms/stackland/protocol/openid-connect/userinfo
      groupsClaim: groups
      claimsMapping:
        name: preferred_username
        preferred_username: preferred_username
        email: email
      autoCreateAccountOnLogin: true
      cookieMaxAge: 12h
      groupMapping:
        enabled: true
        mapping:
          - externalId: stackland-viewers
            internalName: stackland-cluster-viewers
    ```

    Где:

    * `metadata.name` — имя ресурса и идентификатор федерации в Identity and Access Management. Должно совпадать с именем в адресе возврата, указанном при [настройке клиента в IdP](#configure-idp). Допускается до 50 символов: строчные латинские буквы, цифры и дефисы; имя должно начинаться с буквы и заканчиваться буквой или цифрой. Ресурс действует на весь кластер, поэтому `metadata.namespace` не указывается.
    * `clientId` — идентификатор клиента в IdP.
    * `clientSecretRef` — ссылка на [созданный секрет клиента](#create-secret).
    * `clientAuthentication` — способ передачи учетных данных клиента при обращении к token endpoint. Поддерживаются `client_secret_basic` (по умолчанию) и `client_secret_post`. Выберите способ, поддерживаемый вашим IdP.
    * `scopes` — запрашиваемые scopes. По умолчанию используются `openid`, `email`, `profile`; можно указать от 1 до 10 значений.
    * `groupsClaim` — имя claim с группами пользователя в ID token или ответе userinfo.
    * `claimsMapping` — сопоставление имен атрибутов: слева — имя атрибута в Identity and Access Management, справа — имя claim в IdP. Без явного сопоставления атрибуты профиля, включая `name`, `preferred_username` и `email`, не переносятся. Ключ `sub` задает claim IdP, по которому Identity and Access Management ищет аккаунт при входе; по умолчанию используется `sub`. В примере `name` и `preferred_username` заполняются значением `preferred_username` из Keycloak.
    * `autoCreateAccountOnLogin` — разрешение создавать учетную запись при первом входе. По умолчанию `false`: войти могут только пользователи, уже добавленные в федерацию. В примере автосоздание включено.
    * `cookieMaxAge` — время жизни cookie сессии, от `10m` до `12h`. По умолчанию `12h`.
    * `groupMapping.enabled` — включение сопоставления групп. По умолчанию выключено.
    * `groupMapping.mapping` — правила сопоставления: `externalId` содержит имя группы, переданное IdP, а `internalName` — имя существующей группы Identity and Access Management.

1. Если IdP использует TLS-сертификат собственного CA, добавьте в `spec` блок `caCertificates` **до применения манифеста**:

    ```yaml
    caCertificates:
      - name: corporate-root-ca
        data: |
          -----BEGIN CERTIFICATE-----
          <PEM-encoded CA certificate>
          -----END CERTIFICATE-----
    ```

    Вставьте сертификат CA целиком вместо примера. Каждая запись должна содержать ровно один PEM-блок `CERTIFICATE`. Если нужно передать несколько сертификатов, добавьте их отдельными записями с уникальными именами. Имя должно соответствовать `^[a-z]([-a-z0-9]{0,61}[a-z0-9])?$`: от 1 до 63 символов, только строчные латинские буквы, цифры и дефисы; первый символ — буква, последний — буква или цифра. Например, `corporate-root-ca` допустимо, а `root-ca.crt` и `Corp_Root` — нет.

    Если в `caCertificates` указаны сертификаты, при обращениях к IdP Identity and Access Management доверяет только сертификатам из этого списка. Включите в него все CA, необходимые для проверки TLS-сертификатов endpoint федерации, в том числе если часть endpoint использует сертификаты общедоступных CA. Если список пуст или поле отсутствует, Identity and Access Management использует стандартное хранилище доверенных сертификатов.

    Добавление CA в федерацию не меняет доверие браузера: браузеры пользователей также должны доверять сертификатам IdP и Stackland.

1. Примените конфигурацию и дождитесь готовности:

    ```bash
    kubectl apply -f oidc-federation.yaml
    kubectl wait --for=condition=Ready oidcfederation/keycloak-oidc --timeout=120s
    ```

1. Проверьте статус федерации и сопоставления групп:

    ```bash
    kubectl get oidcfederation keycloak-oidc -o yaml
    ```

    В `status.federation.id` должно появиться имя `keycloak-oidc`, а условие `Ready` в `status.conditions` должно иметь значение `True`. В `status.groupMapping.mapping` у каждого правила должны быть заполнены `internalId` и `synced: true`.

{% note info %}

`Ready=True` подтверждает синхронизацию настроек и сетевую доступность endpoint IdP, но не проверяет учетные данные клиента и вход пользователя. Кроме того, если локальная группа не найдена, федерация может быть готова с причиной `GroupMappingPartial` у условия `GroupMappingSynced`. Поэтому проверьте `synced` у каждого правила и выполните пробный вход.

{% endnote %}

## Проверьте вход {#test-federation}

1. Откройте консоль Stackland в приватном окне браузера, чтобы не использовать существующую сессию администратора.
1. На странице аутентификации выберите вход через созданную федерацию `keycloak-oidc`.
1. Войдите в Keycloak под пользователем из группы `stackland-viewers`.
1. Убедитесь, что после входа вы вернулись в консоль Stackland и можете просматривать каталоги и ресурсы, на которые группе `stackland-cluster-viewers` выданы права. 
1. В отдельной сессии администратора откройте **Пользователи и группы** → **Пользователи** и проверьте, что учетная запись появилась в Identity and Access Management. На вкладке **Группы** проверьте ее членство в `stackland-cluster-viewers`.

Автосоздание учетной записи само по себе не выдает права на ресурсы. Права определяются членством в локальных группах и назначенными ролями.

## Изменение настроек и ротация секрета {#update-federation}

Чтобы изменить endpoint, scopes, сопоставление атрибутов или групп, отредактируйте `oidc-federation.yaml` и повторно выполните `kubectl apply -f oidc-federation.yaml`.

При ротации секрета клиента:

1. Получите новый client secret в IdP.
1. Обновите `stringData.client-secret` в файле `oidc-client-secret.yaml` и примените его:

    ```bash
    kubectl apply -f oidc-client-secret.yaml
    ```

1. Проверьте, что `status.appliedClientSecret.resourceVersion` федерации совпадает с `metadata.resourceVersion` секрета:

    ```bash
    kubectl get secret keycloak-oidc-client -n stackland-iam -o jsonpath='{.metadata.resourceVersion}{"\n"}'
    kubectl get oidcfederation keycloak-oidc -o jsonpath='{.status.appliedClientSecret.resourceVersion}{"\n"}'
    ```

1. Проверьте условия в `status.conditions` и повторите вход в приватном окне браузера. Если IdP поддерживает одновременное действие двух секретов, отзовите старый после успешной проверки.

Изменение значения секрета применяется автоматически. Пересоздавать федерацию не требуется. Вместо обновления существующего секрета можно создать новый в `stackland-iam` и изменить `clientSecretRef` в манифесте федерации.

## Удаление федерации {#delete-federation}

Перед удалением убедитесь, что у администраторов остается другой способ входа в кластер, например локальная учетная запись.

Чтобы удалить подключение к IdP, выполните:

```bash
kubectl delete oidcfederation keycloak-oidc --timeout=120s
```

После успешного завершения команды обновите страницу аутентификации и убедитесь, что кнопка входа через `keycloak-oidc` исчезла.

Если команда завершилась по тайм-ауту, удаление еще может продолжаться. Проверьте причину задержки в событиях командой `kubectl describe oidcfederation keycloak-oidc`.

Secret `keycloak-oidc-client` остается в `stackland-iam`. Удалите его отдельно, если он больше не используется другими федерациями. Клиент в Keycloak также удаляется отдельно на стороне IdP.

## Устранение неполадок {#troubleshooting}

Посмотрите условия, сообщения об ошибках и события ресурса:

```bash
kubectl describe oidcfederation keycloak-oidc
kubectl get oidcfederation keycloak-oidc -o yaml
```

| Симптом | Что проверить |
| --- | --- |
| Kubernetes не распознает `OIDCFederation` | Версию Stackland и наличие CRD `oidcfederations.iam.stackland.yandex.cloud`. |
| `Ready=False`, причина `SecretNotFound` | Секрет существует в `stackland-iam`, а его имя совпадает с `clientSecretRef.name`. |
| `Ready=False`, причина `SecretKeyMissing` | В секрете есть ключ из `clientSecretRef.key`. |
| `Ready=False`, причина `IdPUnreachable` | DNS, маршрутизацию, сетевые ограничения и TLS для всех endpoint из манифеста. При ошибке `x509: certificate signed by unknown authority` проверьте `caCertificates`. |
| `Ready=False`, причина `ReconcileError` | Сообщения условий `Ready` и `SyncFailed`: они содержат причину ошибки синхронизации с Identity and Access Management. |
| IdP отклоняет адрес возврата | Значение **Valid redirect URIs**: HTTPS-адрес страницы аутентификации, путь `/federations/` и имя из `metadata.name` должны совпадать с `redirect_uri` запроса. |
| Ошибка при обмене кода на токен | `clientId`, актуальность client secret, `clientAuthentication`, `tokenEndpoint` и сертификаты CA. Готовность федерации не проверяет корректность этих учетных данных. |
| Первый вход запрещен | Значение `autoCreateAccountOnLogin`. Для автоматического создания пользователя должно быть `true`. |
| Вход выполнен, но нужных прав нет | Членство пользователя в группе IdP, наличие claim из `groupsClaim`, точное совпадение с `externalId`, существование локальной группы и назначенные ей права. У каждого правила в `status.groupMapping.mapping` должно быть `synced: true`. |


Поле `status.lastSyncTime` содержит время последней успешной синхронизации с Identity and Access Management, а не время последнего успешного входа. При ошибках синхронизации оно сохраняет прежнее значение. Доступность IdP отражается отдельно в условии `IdPReachable`.

## См. также {#see-also}

* [Подключить SAML-федерацию](../operations/iam/connect-saml-federation.md)
* [Настроить SCIM](../operations/iam/configure-scim.md)
* [Управление доступом](../access-management.md)
* [Назначить права доступа](../operations/iam/assign-role.md)