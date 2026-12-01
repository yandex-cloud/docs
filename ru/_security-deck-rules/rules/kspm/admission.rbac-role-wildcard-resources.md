### Ресурсам Roles и ClusterRoles запрещено использовать wildcard для выдачи прав {#rbac-role-wildcard-resources}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-wildcard-resources ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles`, которые используют шаблоны-маски (wildcards) для выдачи прав на все ресурсы (`*`) или на одноимённые подресурсы у разных типов ресурсов (`*/…`).

Права с шаблонами могут [распространяться](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources) на новые ресурсы API и подресурсы без изменения `Role`. Субъект может получить доступ к данным и функциям, которые не требовались при выдаче прав.

#### Инструкции и решения по выполнению

Замените шаблоны явным списком необходимых ресурсов и подресурсов в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege). Если использование шаблонов в `resources` необходимо, ограничьте права необходимыми действиями.

Добавьте [исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `Role` или `ClusterRole`.
