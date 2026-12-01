### Ресурсам RoleBindings и ClusterRoleBindings запрещено предоставлять права группе всех сервисных аккаунтов кластера {#rbac-binding-all-serviceaccounts}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-binding-all-serviceaccounts ||
|#

#### Описание

Правило обнаруживает ресурсы `RoleBindings` и `ClusterRoleBindings`, в которых предоставляются права всем сервисным аккаунтам кластера через группу `system:serviceaccounts`.

{% note warning %}

Выдача прав всем сервисным аккаунтам одного пространства имён через группу `system:serviceaccounts:<namespace>` не вызывает срабатывание этой проверки.

{% endnote %}

Выдача прав `system:serviceaccounts` [открывает доступ] (https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-subjects) всем сервисным аккаунтам кластера.

Компрометация одного приложения может открыть ресурсы, доступ к которым предназначался другому workload.

#### Инструкции и решения по выполнению

Замените `system:serviceaccounts` в `subjects` на конкретные сервисные аккаунты, которым действительно нужен доступ.

Если доступ нужен всем сервисным аккаунтам конкретного пространства имён, используйте группу `system:serviceaccounts:<namespace>`.

Если доступ нужен всем сервисным аккаунтам кластера, оставьте только необходимые права в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege) и [создайте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) для соответствующего `RoleBinding` или `ClusterRoleBinding`.
