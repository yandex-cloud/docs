### Ресурсам RoleBindings и ClusterRoleBindings запрещено предоставлять права на bind или escalate {#rbac-role-escalation-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-escalation-verbs ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles` с правами на обход встроенной защиты RBAC от повышения привилегий через действия `bind` или `escalate`, в том числе через шаблоны-маски (wildcards).

[Действия `bind` и `escalate`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping) обходят встроенную защиту от повышения привилегий. При наличии прав на создание или изменение ресурсов RBAC `bind` позволяет субъекту выдать себе или другим субъектам права роли, которых у него самого нет, а `escalate` — включить такие права в создаваемую или изменяемую роль.

#### Инструкции и решения по выполнению

Удалите `bind` и `escalate` из доступных действий в правилах `Role` или `ClusterRole`, если эти права не нужны. Если права `bind` и `escalate` предоставлены через `*` в `verbs`, замените его списком необходимых действий без `bind` и `escalate`.

Для необходимого делегирования [ограничьте](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#restrictions-on-role-binding-creation-or-update) целевые `Roles` и `ClusterRoles` через `resourceNames`. Наличие `resourceNames` само по себе не устраняет срабатывание правила.

Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege). Если эти права необходимы, [создайте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) для соответствующего `Role` или `ClusterRole`.
