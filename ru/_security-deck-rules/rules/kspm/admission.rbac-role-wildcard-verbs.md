### Ресурсам Roles и ClusterRoles запрещено использовать wildcard в действиях {#rbac-role-wildcard-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-wildcard-verbs ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles`, в которых предоставляются все применимые права на указанные ресурсы через `*` в действиях.

Шаблон (wildcard) также [распространяется](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources) на будущие действия. Субъект может изменять или удалять данные, даже если ему требовалось только чтение.

#### Инструкции и решения по выполнению

Замените шаблон явным списком необходимых действий в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).
