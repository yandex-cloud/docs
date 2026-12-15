[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Установить и настроить SCIM

# Настроить синхронизацию пользователей по SCIM

Чтобы синхронизировать пользователей и группы с IAM, установите [SCIM-адаптер](../concepts/scim.md) и подключите к нему Keycloak или [собственный клиент](#api). Адаптер устанавливается как отдельный релиз Helm и хранит данные в PostgreSQL.

## Перед началом {#prerequisites}

* Получите чарт `stackland-scim` и совместимый с ним образ адаптера из поставки Stackland. Убедитесь, что узлы Kubernetes могут загрузить образ.
* Установите Helm и `kubectl`. Настройте доступ к кластеру с правами администратора.
* Убедитесь, что IAM работает и поддерживает SCIM и OIDC-федерации. Уточните у поставщика, совместима ли версия IAM с чартом и образом адаптера.
* Проверьте, что в кластере установлен cert-manager и готов к работе ресурс `ClusterIssuer` `stackland-default`.
* Обеспечьте доступ к API IAM и сервису метаданных из подов адаптера.
* [Подготовьте пространство имен `stackland-scim`](#namespace). Оно должно быть связано с каталогом IAM и содержать объект `ConfigMap` с именем `tls.stackland.yandex.cloud` и ключом `ca.crt`.
* Выберите доменное имя для адаптера и создайте запись DNS. Настройте доступ поставщика удостоверений (IdP) к адаптеру по HTTPS и доверие к TLS-сертификату адаптера.

Не устанавливайте адаптер в пространстве имен `stackland-iam`. При удалении компонента IAM это пространство имен удаляется вместе со всеми ресурсами.


### Подготовить пространство имен {#namespace}


Создайте пространство имен `stackland-scim` в системном проекте `stackland`. Префикс `stackland-` зарезервирован за этим проектом. Прав группы `stackland-cluster-admins` недостаточно, чтобы создать такое пространство имен командой `kubectl create namespace`.

Выберите один из способов.

* В [консоли управления](../operations/projects/manage-namespaces.md#create-namespace) выберите **Проекты** → `stackland` → **Пространства имен**. Нажмите **+ Создать пространство имен**. В поле **Имя** укажите `scim` и нажмите **Создать**. Префикс `stackland-` добавится автоматически.
* С помощью `kubectl` создайте ресурс `ProjectNamespace` в пространстве имен `project-stackland`.

  ```bash
  kubectl apply -f - <<'EOF'
  apiVersion: stackland.yandex.cloud/v1alpha1
  kind: ProjectNamespace
  metadata:
    namespace: project-stackland
    name: stackland-scim
  EOF
  ```

Stackland создаст пространство имен, свяжет его с каталогом IAM и скопирует в него сертификаты удостоверяющих центров (УЦ). Дождитесь, пока условия `Ready` и `FolderReady` ресурса `ProjectNamespace` примут значение `True`.

```bash
kubectl -n project-stackland wait projectnamespace/stackland-scim \
  --for=condition=Ready --timeout=5m
kubectl -n project-stackland wait projectnamespace/stackland-scim \
  --for=condition=FolderReady --timeout=5m
```

Проверьте, что в аннотации `iam.stackland.yandex.cloud/folder-id` указан идентификатор каталога IAM.

```bash
kubectl get namespace stackland-scim \
  -o jsonpath='{.metadata.annotations.iam\.stackland\.yandex\.cloud/folder-id}{"\n"}'
```


Убедитесь, что ключ `ca.crt` в `ConfigMap` содержит сертификаты УЦ.

```bash
kubectl -n stackland-scim get configmap tls.stackland.yandex.cloud \
  -o jsonpath='{.data.ca\.crt}'
```

Адаптер считывает сертификаты при запуске. После обновления сертификатов в `ConfigMap` [перезапустите адаптер](#restart).

## Подготовить федерацию {#federation}

Создайте отдельную [OIDC-федерацию](../tutorials/connect-oidc-federation.md#create-federation) для пользователей, которыми будет управлять SCIM. Для Keycloak используйте confidential-клиент со стандартным flow. В отличие от примера в руководстве OIDC, пропустите настройку передачи групп и при создании `OIDCFederation`:

* задайте `spec.autoCreateAccountOnLogin: false`;
* не задавайте `spec.groupsClaim` и `spec.groupMapping`: состав групп ведет адаптер;
* используйте `openid`, `email`, `profile` в `spec.scopes`;
* не изменяйте claim `sub` в Keycloak: он должен содержать UUID пользователя;
* храните Secret с client secret в `stackland-iam`;
* задайте `spec.claimsMapping`, чтобы заполнять в профиле IAM атрибуты `name`, `preferred_username` и `email` при входе. Сам SCIM создает учетную запись с `federation_id` и `external_id`; атрибуты профиля поступают из OIDC при входе пользователя.

Для Keycloak с `subjectAttribute: externalId`, когда SCIM `externalId` и OIDC `sub` содержат один и тот же UUID пользователя, добавьте в `spec` федерации:

```yaml
claimsMapping:
  name: preferred_username
  preferred_username: preferred_username
  email: email
```

Для IdP, в котором SCIM `userName` совпадает с OIDC `preferred_username`, а `sub` содержит другой идентификатор, выберите в подключении `subjectAttribute: userName` и переназначьте claim для поиска аккаунта:

```yaml
claimsMapping:
  name: preferred_username
  preferred_username: preferred_username
  email: email
  sub: preferred_username
```

Имена справа должны соответствовать claims вашего IdP; например, если почта передается в `mail`, укажите `email: mail`. Без явного сопоставления `preferred_username` и `email` в профиле IAM остаются пустыми: это мешает назначению ролей по имени пользователя и использованию `preferred_username` для аутентификации Kubernetes.

Дождитесь готовности федерации и получите ее ID:

```bash
kubectl wait oidcfederation keycloak-scim --for=condition=Ready --timeout=5m
kubectl get oidcfederation keycloak-scim -o jsonpath='{.status.federation.id}{"\n"}'
```

Замените `keycloak-scim` именем своего ресурса. В настройках клиента Keycloak задайте redirect URI `https://<auth-хост>/federations/<ID_федерации>`.

## Настроить адаптер {#configure}

Сохраните настройки в `scim-values.yaml`:

```yaml
enabled: true
image:
  repository: registry.example.org/stackland/scim-adapter
  tag: "release-tag"
imagePullSecrets: []
iam:
  endpoint: api.stackland-iam.svc.cluster.local:4292
  caConfigMap: tls.stackland.yandex.cloud
metadata:
  endpoint: http://169.254.169.254
tls:
  clusterIssuer: <cluster-issuer>
ingress:
  enabled: true
  host: scim.example.org
  ingressClassName: <ingress-class>
  annotations:
    cert-manager.io/cluster-issuer: <cluster-issuer>
    acme.cert-manager.io/http01-ingress-class: <ingress-class>
    # Uncomment for ingress-nginx: the adapter accepts HTTPS upstream traffic only.
    # nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
iamBindings:
  userDelete:
    enabled: false
connections:
  - id: keycloak
    organizationID: stackland
    federationID: keycloak-scim
    subjectAttribute: externalId
    tokenSecret: stackland-scim-token-keycloak
postgres:
  mode: managed
  storage:
    storageClass: <storage-class>
```

Замените адрес образа, тег, хост адаптера и `federationID` на значения вашей установки. Последнее поле содержит ID из `status.federation.id`, а не имя realm Keycloak. Для Keycloak оставьте `subjectAttribute: externalId`: плагин передает в нем UUID, используемый в OIDC `sub`.


Замените `<cluster-issuer>`, `<ingress-class>` и `<storage-class>` именами ресурсов вашей установки. Для стандартного ingress controller Stackland используются ClusterIssuer `stackland-default` и IngressClass `stackland-system`. Для приватного реестра создайте pull secret в `stackland-scim` и добавьте его имя в `imagePullSecrets`.


Адаптер принимает SCIM-запросы только по TLS на порту `8443`. Для ingress-nginx раскомментируйте `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"`, иначе контроллер отправит HTTP на TLS-порт. Для Contour чарт уже задает Service-аннотацию `projectcontour.io/upstream-protocol.tls: scim`; nginx-аннотация не нужна.

Имя ClusterIssuer необходимо указать и в `tls`, и в аннотации Ingress. Добавьте требуемые вашим ingress controller аннотации, включая принудительный переход на HTTPS. Создайте DNS-запись хоста SCIM на адрес ingress controller и настройте доверие CA на стороне IdP.

В `connections` можно задать до 32 подключений с уникальными `id`, `federationID` и `tokenSecret`. Идентификатор подключения содержит до 21 символа: строчные латинские буквы, цифры и дефисы, начинается и заканчивается буквой или цифрой.

Пока у подключения есть пользователи, группы или незавершенные изменения, нельзя удалять его из конфигурации или менять организацию, федерацию и subject-атрибут. Для другой федерации создайте новое подключение. После удаления пользователей и групп дождитесь завершения синхронизации: пустые ответы `/Users` и `/Groups` еще не означают, что подключение можно удалить. Если адаптер отклоняет изменение конфигурации, сохраните прежние настройки и проверьте причину в его логах.

Чарт назначает сервисному аккаунту адаптера роли IAM для управления пользователями федерации и группами. Адаптер может менять состав групп, блокировать и разблокировать пользователей.

По умолчанию в чарте включено удаление пользователей (`iamBindings.userDelete.enabled: true`). Сервисный аккаунт адаптера получает роль `iam.subject-cleaner.agent`, которая действует во всей установке IAM. Перед удалением адаптер проверяет, что пользователь относится к подключению, для которого выдан токен.

Чтобы при отключении пользователя в IdP сохранить его учетную запись в IAM, оставьте `iamBindings.userDelete.enabled: false`, как в примере. В Keycloak выберите `deactivate` для параметра `deprovisionAction`. Если работаете через SCIM API, [задайте пользователю `active: false`](#api-deprovision).

{% note warning %}

Если удаление отключено, не отправляйте запрос `DELETE /Users/<id>`. Адаптер вернет код `204`, исключит пользователя из синхронизируемых групп IAM и уберет его из списка пользователей SCIM. Учетная запись в IAM сохранится.

В пределах подключения адаптер определяет пользователя по атрибуту, указанному в `subjectAttribute`. В примере это `externalId`. Если создать пользователя заново с тем же значением атрибута, адаптер не синхронизирует новую запись с IAM. Изменения состава групп и блокировка пользователя также не применятся.

Чтобы возобновить синхронизацию, задайте `iamBindings.userDelete.enabled: true`, примените настройки чарта и дождитесь удаления прежней учетной записи в IAM.

{% endnote %}

### Выбрать базу данных PostgreSQL {#postgres}

В примере выбран режим `postgres.mode: managed`. Для него нужен компонент Managed Service for PostgreSQL с API `postgresql.stackland.yandex.cloud/v1alpha1`. Чарт создает кластер, роль и базу данных. По умолчанию в кластере три экземпляра PostgreSQL 17 с дисками по 10 ГиБ.

После установки проверьте, что резервные копии создаются. Если API `storage.stackland.yandex.cloud/v1alpha1/Bucket` недоступен, чарт не создаст расписание резервного копирования.


#### Подключить внешнюю базу данных {#external-postgresql}

Создайте базу данных PostgreSQL и роль для адаптера. Разрешите роли читать и записывать данные, а также изменять схему базы данных при миграции. Подключайтесь к PostgreSQL напрямую или через пулер в режиме `session`. Резервное копирование настраивает владелец базы данных.

1. Сохраните сертификат УЦ, выдавшего сертификат сервера PostgreSQL, в файле `postgresql-ca.pem` в формате PEM. Запишите пароль роли в файл `postgresql-password` без перевода строки в конце. Ограничьте доступ к файлу с паролем.
1. В пространстве имен `stackland-scim` создайте секрет `scim-external-db`. В команде укажите адрес сервера, порт, имя базы данных, имя роли и пути к файлам с паролем и сертификатом УЦ.

   ```bash
   kubectl -n stackland-scim create secret generic scim-external-db \
     --from-literal=host=postgresql.example.org \
     --from-literal=port=5432 \
     --from-literal=database=scim \
     --from-literal=username=scim \
     --from-file=password=./postgresql-password \
     --from-file=ca.crt=./postgresql-ca.pem \
     --dry-run=client -o yaml | kubectl apply -f -
   ```

   Адаптер проверяет TLS-сертификат сервера в режиме `verify-full`. Имя хоста из поля `host` должно быть указано в сертификате.

1. В файле `scim-values.yaml` замените блок `postgres`.

   ```yaml
   postgres:
     mode: external
     external:
       existingSecret: scim-external-db
   ```

### Ограничить сетевой доступ подов адаптера {#network-policy}

Этот шаг необязателен. По умолчанию чарт не создает сетевую политику (`networkPolicy.enabled: false`). Это значение подходит и для внешней базы данных.

Убедитесь, что сетевой плагин (CNI) вашего кластера применяет политики `NetworkPolicy`. Проверьте параметры `network` в файле `values.yaml` чарта. Если значения по умолчанию не подходят для вашего кластера, переопределите их в файле `scim-values.yaml`. Чтобы включить сетевую политику, задайте `networkPolicy.enabled: true`.

| Параметр | Какой доступ разрешить |
| --- | --- |
| `network.ingressController` | От подов Ingress-контроллера к адаптеру по TCP на порт `8443`. Для Contour укажите селекторы подов Envoy. |
| `network.scimClients` | От других клиентов SCIM внутри кластера к адаптеру по TCP на порт `8443`. |
| `network.metricsClients` | От Prometheus к адаптеру по TCP на порт `9090` для сбора метрик. |
| `network.dns` | От адаптера к DNS-серверу по TCP и UDP на порт `53`. |
| `network.iam` | От адаптера к API IAM. По умолчанию используется TCP-порт `4292`. |
| `network.metadata` | От адаптера к сервису метаданных. По умолчанию используется адрес `169.254.169.254/32` и TCP-порт `80`. |
| `network.api` | От адаптера к API Kubernetes. Укажите адрес и порт после преобразования сетевым плагином. По умолчанию разрешен доступ на TCP-порт `6443`. |


Для внешней базы данных при включенной сетевой политике обязательны два параметра.

* `postgres.external.egressCIDR` — IPv4-подсеть сервера с длиной префикса от `/1` до `/32`.
* `postgres.external.egressPort` — TCP-порт сервера.

В файле `scim-values.yaml` дополните блок `postgres` и добавьте блок `networkPolicy`. Вместо `192.0.2.10/32` и `5432` укажите подсеть и порт вашей базы данных.

```yaml
postgres:
  mode: external
  external:
    existingSecret: scim-external-db
    egressCIDR: 192.0.2.10/32
    egressPort: 5432
networkPolicy:
  enabled: true
```

Если внешняя база данных PostgreSQL работает в подах того же кластера Kubernetes, их IP-адреса могут измениться. В пространстве имен `stackland-scim` создайте для подов адаптера дополнительную сетевую политику `NetworkPolicy` с типом `Egress`. Разрешите доступ к TCP-порту базы данных. В одном элементе `egress.to` укажите `namespaceSelector` для пространства имен базы данных и `podSelector` для подов PostgreSQL. Параметр `egressCIDR` по-прежнему обязателен.

### Установить релиз {#install}

Выберите целевой kubeconfig и проверьте кластер:

```bash
kubectl config current-context
kubectl cluster-info
```

Установите чарт из поставки:

```bash
helm upgrade --install stackland-scim <путь_к_чарту> \
  --namespace stackland-scim -f scim-values.yaml --wait --timeout 15m
kubectl -n stackland-scim rollout status deployment/stackland-scim
```

После запуска подов проверьте метрику `scim_iam_identity_resolved` на каждой реплике: ожидается значение `1`. Если значение равно `0`, проверьте доступность IAM и metadata endpoint. Затем [проверьте синхронизацию тестового пользователя](#verify): готовность подов сама по себе не подтверждает, что изменения применяются в IAM.

### Проверить мониторинг {#monitoring}

Для автоматического сбора метрик нужен Prometheus Operator с CRD `ServiceMonitor`, а для алертов — также CRD `PrometheusRule`. Оставьте `serviceMonitor.enabled: true` и `prometheusRule.enabled: true` в values. Без этих API чарт не создает соответствующие ресурсы, даже если настройки включены.

Проверьте созданные ресурсы:

```bash
kubectl -n stackland-scim get servicemonitor stackland-scim
kubectl -n stackland-scim get prometheusrule stackland-scim
```

Убедитесь, что настройки Prometheus позволяют выбирать эти ресурсы в `stackland-scim`, а в списке targets обе реплики адаптера имеют состояние `UP`. При включенной NetworkPolicy разрешите сборщику доступ через `network.metricsClients`. В Prometheus должны появиться `scim_iam_identity_resolved`, `scim_dirty_oldest_age_seconds`, `scim_parked_resources` и `scim_connection_token_expiry_seconds`. Проверьте также доставку [алертов об истечении токена](../operations/iam/rotate-scim-token.md#monitoring). Без настроенного мониторинга контролируйте срок токенов отдельно.

### Перезапустить адаптер после смены сертификатов или пароля {#restart}

Перезапустите адаптер после обновления сертификатов УЦ в `ConfigMap` `tls.stackland.yandex.cloud` или изменения параметров подключения к внешней базе данных. Если вы изменили пароль роли в PostgreSQL, перед перезапуском обновите его в секрете `scim-external-db`.

```bash
kubectl -n stackland-scim rollout restart deployment/stackland-scim
kubectl -n stackland-scim rollout status deployment/stackland-scim --timeout=15m
```

Дождитесь готовности всех реплик и [выполните тестовый запрос к SCIM API](#api-prepare). После замены токена SCIM перезапускать адаптер не нужно.

## Подключить Keycloak {#keycloak}

Пример рассчитан на плагин [keycloak-scim-outbound](https://github.com/TerminSolutions/keycloak-scim-outbound) версии 1.2.0.

1. Установите JAR плагина в `/opt/keycloak/providers/`, выполните сборку Keycloak с провайдером и перезапустите Keycloak согласно инструкции плагина.
2. В **User federation** добавьте провайдер **keycloak-scim-outbound**:

   | Настройка | Значение |
   | --- | --- |
   | SCIM Base URL (`baseUrl`) | `https://<хост_адаптера>/scim/v2/connections/keycloak` |
   | SCIM Token (`token`) | Значение ключа `token` из Secret `stackland-scim-token-keycloak` в `stackland-scim` |
   | userName Strategy (`userNameStrategy`) | `username` |
   | Deprovision Action (`deprovisionAction`) | `deactivate` |
   | Sync Groups (`syncGroups`) | `true` |
   | `enabled` | `true` |

   При первой установке чарт создает секрет с Bearer-токеном. Передайте токен в Keycloak по защищенному каналу. Не сохраняйте токен в репозитории и не записывайте его в логи. По умолчанию токен действует 8760 часов. При обновлении релиза Helm срок действия токена не продлевается. Настройте [ротацию токена](../operations/iam/rotate-scim-token.md).

3. В **Realm settings → Events → Event listeners** добавьте **keycloak-scim-outbound**.
4. Если сертификат адаптера выдал ваш УЦ, добавьте сертификат УЦ в хранилище доверенных сертификатов Java. Плагин `keycloak-scim-outbound` версии 1.2.0 использует хранилище JVM по умолчанию. Одной настройки `KC_TRUSTSTORE_PATHS` в Keycloak недостаточно.

   1. Создайте копию системного хранилища `cacerts` и импортируйте в нее сертификат УЦ с помощью `keytool`.
   1. В переменную окружения `JAVA_OPTS_APPEND` добавьте параметр `-Djavax.net.ssl.trustStore=<путь_к_копии_cacerts>`. Укажите путь, доступный процессу Keycloak.
   1. Перезапустите Keycloak.

5. Проверьте доступ к адаптеру из Keycloak. Отправьте запрос `GET /scim/v2/connections/keycloak/Users?count=0` с токеном подключения и без него. Убедитесь, что с токеном адаптер возвращает код `200`, а без токена — `401`. Запрос к `/ServiceProviderConfig` доступен без авторизации и не позволяет проверить токен.

## Проверить синхронизацию {#verify}

1. Создайте в Keycloak тестового пользователя и укажите его адрес электронной почты. Дождитесь, пока учетная запись появится в нужной федерации IAM. Ее внешний идентификатор должен совпадать с UUID пользователя в Keycloak.
1. Создайте в Keycloak группу и добавьте в нее тестового пользователя.
1. Найдите группу в IAM. Адаптер не передает в IAM название группы из Keycloak. Для подключения `keycloak` имя группы в IAM имеет вид `scim-keycloak-<scimId>`, где `<scimId>` — UUID, который адаптер присвоил группе.

   Чтобы узнать `<scimId>`, [подготовьте запросы к SCIM API](#api-prepare) и выполните `GET /Groups` с фильтром по названию группы. В примере группа называется `developers`.

   ```bash
   scim_request --get "$SCIM_URL/Groups" \
     --data-urlencode 'filter=displayName eq "developers"' |
     jq '.Resources[] | {id, displayName, externalId}'
   ```

   Если нашлось несколько групп, повторите запрос с фильтром `externalId eq "<UUID_группы_в_Keycloak>"`. В ответе поле `externalId` содержит UUID группы в Keycloak. Вместо `<scimId>` подставьте значение `Resources[].id` для нужной группы.

1. Убедитесь, что в группу IAM входит тестовый пользователь. От имени администратора [назначьте группе роли IAM](../operations/iam/assign-role.md#assign-to-group).

   Для доступа к ресурсам Kubernetes создайте `RoleBinding` или `ClusterRoleBinding` для группы `scim-keycloak-<scimId>`.

1. Войдите от имени тестового пользователя через федерацию и проверьте доступ к нужным каталогам и ресурсам. Если вы получили код `412`, дождитесь появления учетной записи в IAM и повторите вход.
1. Деактивируйте и снова активируйте пользователя в Keycloak. Проверьте блокировку и разблокировку в IAM с учетом [задержки применения](../concepts/scim.md#consistency).

При включении плагина версии 1.2.0 существующие пользователи и группы не переносятся автоматически. [Выполните начальную синхронизацию](#resync). После сбоя в работе адаптера, базы данных или IdP [сверьте пользователей и состав групп](#resync), повторно отправьте пропущенные изменения и проверьте результат в IAM.

## Управлять пользователями и группами через API {#api}

Чтобы работать с SCIM API, установите `curl` версии 7.76.0 или новее и `jq`. Выполняйте команды по очереди в одном сеансе Bash. При ошибке остановитесь и проверьте ответ. Не выполняйте следующие команды с пустым идентификатором. В примерах используется подключение с `subjectAttribute: externalId`.

### Подготовить запросы {#api-prepare}

Укажите адрес адаптера, идентификатор подключения и имя секрета с токеном. Для работы с тестовым пользователем укажите в `SCIM_SUBJECT` значение атрибута `sub` из его ID-токена. Для поиска группы переменная `SCIM_SUBJECT` не нужна.

Команда считывает токен из секрета и передает его в `curl` через стандартный ввод. Чтобы токен не попал в логи, не включайте трассировку команд и подробный вывод `curl`.

```bash
set +x
set -o pipefail
SCIM_URL='https://scim.example.org/scim/v2/connections/keycloak'
SCIM_SUBJECT='00000000-0000-4000-8000-000000000001'
SCIM_TOKEN="$(kubectl -n stackland-scim get secret stackland-scim-token-keycloak \
  -o jsonpath='{.data.token}' | base64 -d)"

scim_request() {
  printf 'header = "Authorization: Bearer %s"\n' "$SCIM_TOKEN" |
    curl --config - --silent --show-error --fail-with-body \
      --header 'Content-Type: application/scim+json' "$@"
}
```

Если сертификат адаптера выдал ваш УЦ, добавьте в команду `curl` параметр `--cacert` с путем к файлу сертификата УЦ. Проверьте доступ к API.

```bash
scim_request "$SCIM_URL/Users?count=0" | jq '{totalResults}'
```

Успешный ответ — `200`. Для операций с ресурсами достаточно bearer-токена своего Connection; IAM-роли сервисного аккаунта настраиваются [при установке адаптера](#configure), а права создаваемых пользователей назначаются отдельно.

### Создать пользователя и группу {#api-create}

Создайте пользователя и сохраните выданный адаптером SCIM ID:

```bash
SCIM_USER_BODY="$(jq -nc --arg subject "$SCIM_SUBJECT" '{
  schemas: ["urn:ietf:params:scim:schemas:core:2.0:User"],
  userName: "scim-example-user",
  externalId: $subject,
  active: true
}')"
SCIM_USER_ID="$(scim_request --request POST "$SCIM_URL/Users" \
  --data "$SCIM_USER_BODY" | jq -er '.id')"
```

Создайте пустую группу. Для собственного клиента задавайте стабильный `externalId`, чтобы находить ресурс после повторного запуска. Если вы дополняете синхронизацию Keycloak, используйте UUID существующей группы Keycloak вместо `scim-example-group`.

```bash
SCIM_GROUP_ID="$(scim_request --request POST "$SCIM_URL/Groups" --data '{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:Group"],
  "externalId": "scim-example-group",
  "displayName": "scim-example-group",
  "members": []
}' | jq -er '.id')"
```

Оба запроса возвращают `201`. Значения `SCIM_USER_ID` и `SCIM_GROUP_ID` — идентификаторы адаптера, а не IdP или IAM. Если ресурс уже существует или ответ потерян, используйте [поиск](#api-retry), а не новый `externalId`.

### Изменить членство в группе {#api-membership}

Добавьте пользователя в группу:

```bash
SCIM_PATCH="$(jq -nc --arg id "$SCIM_USER_ID" '{
  schemas: ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  Operations: [{op: "add", path: "members", value: [{value: $id}]}]
}')"
scim_request --request PATCH "$SCIM_URL/Groups/$SCIM_GROUP_ID" \
  --data "$SCIM_PATCH" | jq '{id, members}'
```

Ответ `200` содержит желаемый состав группы. Дождитесь применения членства в IAM и [назначьте группе роли IAM](../operations/iam/assign-role.md#assign-to-group). Ее имя в IAM — `scim-<connection>-<SCIM_GROUP_ID>`. Для доступа к Kubernetes-ресурсам отдельно назначьте Kubernetes RBAC этому имени группы.

Чтобы убрать этого пользователя, используйте селектор по SCIM ID:

```bash
SCIM_PATCH="$(jq -nc --arg id "$SCIM_USER_ID" '{
  schemas: ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  Operations: [{op: "remove", path: ("members[value eq \"" + $id + "\"]")}]
}')"
scim_request --request PATCH "$SCIM_URL/Groups/$SCIM_GROUP_ID" \
  --data "$SCIM_PATCH" | jq '{id, members}'
```

Не меняйте `Users.groups`: адаптер игнорирует это поле в запросах записи. Для полной замены состава через `PUT /Groups/<id>` передайте все требуемые `members`: пропущенные участники будут удалены из группы.

### Заблокировать или удалить пользователя {#api-deprovision}

Заблокируйте пользователя:

```bash
scim_request --request PATCH "$SCIM_URL/Users/$SCIM_USER_ID" --data '{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [{"op": "replace", "path": "active", "value": false}]
}' | jq '{id, active}'
```

Для разблокировки замените `false` на `true`. Ответ `200` подтверждает запись состояния в SCIM; проверьте блокировку или разблокировку в IAM отдельно. Уже выданные JWT действуют до `exp`.

Для удаления тестовой группы выполните:

```bash
scim_request --request DELETE "$SCIM_URL/Groups/$SCIM_GROUP_ID"
```

Чтобы удалить учетную запись пользователя из IAM, убедитесь, что в файле `scim-values.yaml` задано `iamBindings.userDelete.enabled: true` и вы применили настройки чарта. В [примере настройки адаптера](#configure) удаление отключено. Если удаление включено, выполните команду.

```bash
scim_request --request DELETE "$SCIM_URL/Users/$SCIM_USER_ID"
```

Успешный `DELETE` возвращает `204` без тела. Исчезновение ресурса из SCIM API еще не означает завершения удаления в IAM.

### Найти ресурс и обработать повторный запрос {#api-retry}

После тайм-аута или обрыва соединения изменение могло сохраниться. Прежде чем повторять `POST`, найдите пользователя по прежнему `externalId`:

```bash
scim_request --get "$SCIM_URL/Users" \
  --data-urlencode "filter=externalId eq \"$SCIM_SUBJECT\"" \
  --data-urlencode 'startIndex=1' --data-urlencode 'count=100' |
  jq '{totalResults, Resources: [.Resources[] | {id, externalId, userName, active}]}'
```

Если пользователь найден, сохраните его `id`, сверьте атрибуты и меняйте его через `PATCH`. Если поиск успешно вернул `totalResults: 0`, повторите создание с тем же `externalId`. При `409` проверьте также конфликт `userName`: нельзя брать под управление другую учетную запись только из-за совпадения имени. Для группы используйте `/Groups` с фильтром по ее `externalId`.

После неясного результата `PATCH` прочитайте ресурс по ID и повторите только недостающие изменения. При `503` учитывайте `Retry-After` и увеличивайте интервал повторов. Ответ `2xx` и последующий `GET` подтверждают состояние в адаптере; применение в IAM проверяется отдельно.

### Выполнить начальную загрузку или пересинхронизацию {#resync}

1. Получите из IdP согласованный список пользователей, групп и членства. Согласуйте окно синхронизации, чтобы параллельные события не перезаписывали восстанавливаемое состояние.
2. Найдите пользователей по стабильному `externalId`; создайте отсутствующих, обновите профиль и явно передайте нужный `active` для существующих. Сохраните соответствие ID из IdP и SCIM ID. Не меняйте subject-атрибут существующей записи.
3. Найдите или создайте группы по их `externalId`. После загрузки пользователей восстановите членство через `Groups.members`, используя SCIM ID. Если применяете `PUT`, передайте весь требуемый состав и сохраняемые атрибуты группы.
4. Сверьте ресурсы адаптера с полным списком IdP, прочитав все страницы `/Users` и `/Groups` по `startIndex`, `itemsPerPage` и `totalResults`. Деактивируйте отсутствующих пользователей только после подтверждения полноты выгрузки; удаление используйте, если оно предусмотрено вашей политикой и разрешено адаптеру.
5. Проверьте результат в IAM, метрики задержки и отсутствие остановленных обработок. Возобновите обычную отправку событий и повторно сверьте изменения, возникшие за время загрузки.

После завершения работы удалите токен из переменной сессии:

```bash
unset SCIM_TOKEN
```

## Диагностика и сохранность данных {#troubleshooting}

* **`401` от адаптера** — проверьте URL подключения, токен и его срок действия.
* **`503`** — проверьте PostgreSQL и доступ к Secret токена, учитывайте `Retry-After`.
* **`2xx` в SCIM, но изменений в IAM нет** — проверьте `scim_iam_identity_resolved`, `scim_dirty_oldest_age_seconds`, `scim_parked_resources` и логи адаптера. Проверьте IAM-права и доступность IAM.
* **Поды не запускаются после изменения values** — проверьте, не изменены ли неизменяемые параметры существующего Connection.
* **Пользователь уже есть, но вход возвращает `412`** — сопоставьте claim, выбранный через `spec.claimsMapping.sub` (по умолчанию OIDC `sub`), subject-атрибут SCIM и федерацию; не включайте автоматическое создание аккаунтов для обхода ошибки.

При отключении адаптера сохраняются его БД, токены и сервисный аккаунт. Они нужны для возобновления синхронизации существующих пользователей и групп. Подготовьте резервные копии этих данных. Аннотация Helm `keep` не защищает от удаления всего пространства имен.

`postgres.mode` меняет способ подключения, но не переносит данные. Для смены БД нужен согласованный перенос при остановленных записях и репликах адаптера. `helm rollback` не откатывает БД. Эта инструкция описывает новую установку; для переноса существующей установки согласуйте отдельный план.