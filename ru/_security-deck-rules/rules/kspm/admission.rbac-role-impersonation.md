### Ресурсам Roles и ClusterRoles запрещено предоставлять права на legacy unconstrained impersonation {#rbac-role-impersonation}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-impersonation ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles`, где разрешается выполнять запросы от имени сервисных аккаунтов через устаревшее неограниченное олицетворение (legacy unconstrained impersonation). Для `ClusterRoles` также проверяется имперсонация пользователей, групп, UIDs и user extras.

Учитываются права, предоставленные через шаблоны-маски (wildcards); ограничение целевых идентичностей (identities) через `resourceNames` не исключает срабатывание. Права на ограниченную имперсонацию (constrained impersonation) не проверяются.

[Имперсонация](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#constrained-impersonation) позволяет выполнять запросы со всеми правами выбранной идентичности. Если её права шире прав субъекта, он получает доступ к ранее недоступным ресурсам и может повысить свои привилегии.

#### Инструкции и решения по выполнению

Удалите `impersonate` из действий в правилах `Role` или `ClusterRole`, если имперсонация не требуется. Если ненужные права `impersonate` предоставлены через `*` в действиях, замените его списком необходимых действий без `impersonate`.

Если имперсонация необходима и кластер поддерживает [ограниченную имперсонацию](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#configuring-constrained-impersonation-with-rbac), используйте её, чтобы ограничить идентичности, доступные ресурсы и действия. Этот механизм доступен начиная с Kubernetes 1.36 при включённом `ConstrainedImpersonation`.

Удалите правила, предоставляющие прежние права на `impersonate`, либо уберите эти права из существующих правил: их сохранение [позволяет](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#working-with-impersonate-verb) обойти ограничения, действующие для ограниченной имперсонации.

Если перейти на ограниченную имперсонацию нельзя, ограничьте идентичности через `resourceNames` и проверьте их права в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

[Добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `Role` или `ClusterRole`. Добавление `resourceNames` само по себе не устраняет срабатывание правила.
