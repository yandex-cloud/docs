### Ресурсам Roles и ClusterRoles запрещено предоставлять доступ к содержимому Secrets {#rbac-role-secret-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-secret-verbs ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles`, в которых предоставляется доступ к содержимому Secrets через чтение или право `patch`.

Чтение Secrets раскрывает пароли, токены и ключи. Право [`patch`](https://kubernetes.io/docs/reference/kubernetes-api/core/secret-v1/#patch-partially-update-the-specified-secret) также позволяет получить содержимое Secret в ответе API, даже без права `get`. Если Secret содержит [долгоживущий токен](https://kubernetes.io/docs/concepts/configuration/secret/#serviceaccount-token-secrets) сервисного аккаунта, злоумышленник может использовать его права, в том числе для повышения привилегий.

#### Инструкции и решения по выполнению

Удалите `get`, `list`, `watch` и `patch` из действий в правилах `Role` или `ClusterRole` для `secrets`, если эти права не нужны.

Если Secret нужен контейнеру как файл или переменная окружения, передайте его через Pod spec без доступа сервисного аккаунта к [Secrets API](https://kubernetes.io/docs/concepts/security/security-checklist/#secrets). Ограничьте прямой доступ через API нужными Secrets. Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Если прямой доступ к Secrets необходим, [добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `Role` или `ClusterRole`.
