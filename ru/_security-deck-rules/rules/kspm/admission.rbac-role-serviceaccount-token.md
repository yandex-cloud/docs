### Ресурсам Roles и ClusterRoles запрещено предоставлять права на выпуск токенов сервисных аккаунтов {#rbac-role-serviceaccount-token}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-serviceaccount-token ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles` с правами на выпуск токенов для сервисных аккаунтов через `serviceaccounts/token`, в том числе через шаблоны-маски (wildcards).

[Выпуск токена](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#token-request) для существующего сервисного аккаунта даёт возможность использовать его права. Доступ к выпуску токенов более привилегированных сервисных аккаунтов создаёт путь к повышению привилегий.

#### Инструкции и решения по выполнению

Удалите `create` из действий в правилах `Role` или `ClusterRole`, охватывающих `serviceaccounts/token`, если выпуск токенов не требуется.

Если ненужные права на выпуск токенов сервисных аккаунтов предоставлены через шаблоны в ресурсах или действиях, замените эти шаблоны явными списками, которые не предоставляют такие права.

Проверьте, для каких сервисных аккаунтов эти права позволяют выпускать токены через [TokenRequest](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#token-request), и какие права есть у этих сервисных аккаунтов. Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Если выпуск токенов необходим, [добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `Role` или `ClusterRole`.
