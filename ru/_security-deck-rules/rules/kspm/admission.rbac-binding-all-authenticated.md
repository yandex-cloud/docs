### Ресурсам RoleBindings и ClusterRoleBindings запрещено предоставлять права группе system:authenticated {#rbac-binding-all-authenticated}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-binding-all-authenticated ||
|#

#### Описание

Правило обнаруживает ресурсы `RoleBindings` и `ClusterRoleBindings`, в которых предоставляются права всем аутентифицированным субъектам через группу `system:authenticated`. Эта группа включает всех [аутентифицированных клиентов](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-subjects), включая сервисные аккаунты и будущие учётные записи.

Выдача прав этой группе открывает доступ независимо от задач субъектов и увеличивает последствия компрометации любой такой учётной записи.

#### Инструкции и решения по выполнению

Замените `system:authenticated` в `subjects` на пользователей, группы или сервисные аккаунты, которым действительно нужен доступ.

Следуйте [принципу наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege): предоставляйте доступ только тем субъектам, которым он действительно нужен для выполнения задач.

Если доступ нужен всем аутентифицированным субъектам, оставьте только необходимые права и [добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `RoleBinding` или `ClusterRoleBinding`.
