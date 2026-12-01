### Ресурсам RoleBindings и ClusterRoleBindings запрещено назначать роль cluster-admin на весь кластер {#rbac-binding-clusteradmin}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-binding-clusteradmin ||
|#

#### Описание

Правило обнаруживает ресурсы `RoleBindings` и `ClusterRoleBindings`, в которых субъектам кластера назначается роль `cluster-admin`.

Роль [`cluster-admin`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles) предоставляет полный административный доступ: через объект `RoleBinding` в рамках пространства имён, через `ClusterRoleBinding` — во всём кластере.

Ошибка или компрометация субъекта с такими правами затрагивает все ресурсы соответствующей области.

#### Инструкции и решения по выполнению

Замените роль `cluster-admin` на объект `Role` или `ClusterRole` с правами, необходимыми для конкретной задачи, в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Выдавайте доступ через `RoleBinding` в нужном пространстве имён, если права на весь кластер не требуются. Для администрирования пространства имён можно [использовать](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles) роли `admin`, а для управления рабочими нагрузками роли с правами `edit`. Обе роли предоставляют широкие права: доступ к секретам и возможность запускать поды от имени сервисного аккаунта этого пространства имён могут привести к повышению привилегий.

Для приложения с ограниченными задачами предпочтительна собственная роль.

Если роль `cluster-admin` необходима, убедитесь, что она предоставлена только субъектам, которым нужны все её права, и [создайте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) для соответствующего `RoleBinding` или `ClusterRoleBinding`.
