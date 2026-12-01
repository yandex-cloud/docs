### Ресурсам RoleBindings и ClusterRoleBindings запрещено предоставлять права неаутентифицированным субъектам {#rbac-binding-unauthenticated}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-binding-unauthenticated ||
|#

#### Описание

Правило обнаруживает ресурсы `RoleBindings` и `ClusterRoleBindings`, в которых предоставляются права неаутентифицированным субъектам через пользователя `system:anonymous` или группу `system:unauthenticated`.

Если включена [анонимная аутентификация](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-requests), эти права доступны без учётных данных. Любой, кто может обратиться к API сервера, сможет выполнять разрешённые действия, что создаёт риск несанкционированного чтения или изменения данных кластера.

#### Инструкции и решения по выполнению

Удалите пользователя `system:anonymous` и группу `system:unauthenticated` из `subjects`, если доступ без аутентификации не требуется.

Для намеренно публичного доступа оставьте только необходимые права в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege) и [создайте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) для соответствующего `RoleBinding` или `ClusterRoleBinding`.
