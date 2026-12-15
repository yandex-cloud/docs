---
alternate:
  - href: ru/stackland/kubernetes/kubernetes-access.md
    type: text/markdown
    title: Markdown version
---
# Настроить доступ к Kubernetes через {{ iam-short-name }}

В режиме **cluster** можно настроить Kubernetes API на прием ID-токенов {{ iam-short-name }}. Это требуется для операций по kubeconfig, полученному через IAM, и для вкладки **ClusterAccessBindings** в консоли, которая выполняет запросы Kubernetes от имени пользователя. Для базовой установки, работы с Lockbox и существующего административного kubeconfig эта интеграция не требуется. В режиме **namespaced** интеграция не поддерживается; используйте доступ к Kubernetes, предоставленный администратором кластера.

Настройку выполняет администратор control plane после [завершения установки в режиме cluster](install-cluster.md#ready). Сохраните независимый от {{ iam-short-name }} административный kubeconfig. Если провайдер Kubernetes не позволяет менять настройки аутентификации API server, согласуйте с ним возможность такой интеграции.

## Настройте проверку ID-токенов {#authentication}

Подготовьте `authentication-config.yaml`:

```yaml
apiVersion: apiserver.config.k8s.io/v1beta1
kind: AuthenticationConfiguration
jwt:
  - issuer:
      url: https://auth.<base-domain>
      audiences:
        - stackland.console
      audienceMatchPolicy: MatchAny
      certificateAuthority: |-
        -----BEGIN CERTIFICATE-----
        <root-ca-certificate>
        -----END CERTIFICATE-----
    claimMappings:
      username:
        claim: preferred_username
        prefix: ""
      groups:
        claim: groups
        prefix: ""
```

Укажите домен установки и публичный CA, которому соответствует сертификат `auth.<base-domain>`. Для базовой конфигурации это содержимое `stackland-root-ca.crt`. Пример использует API `v1beta1`, доступный в Kubernetes 1.32. Для других версий сверьте поддерживаемый API с [документацией Kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#authentication-configuration-from-a-file).

Если `AuthenticationConfiguration` уже используется, добавьте issuer в существующий список `jwt`, сохранив остальных издателей. Пустые префиксы сохраняют имена и группы {{ iam-short-name }} без изменений; проверьте, что они не конфликтуют с уже существующими субъектами Kubernetes RBAC.

На каждом экземпляре kube-apiserver настройте аргумент:

```text
--authentication-config=/etc/kubernetes/stackland-auth/config.yaml
```

Разместите конфигурацию по этому пути. Если API server работает в контейнере, смонтируйте каталог с файлом только для чтения; путь должен быть доступен внутри контейнера. Способ применения и перезапуска control plane зависит от дистрибутива Kubernetes.

`--authentication-config` нельзя использовать одновременно с `--oidc-*`: перенесите существующие настройки OIDC в файл перед заменой аргументов. Первое добавление аргумента требует перезапуска API server, последующие изменения файла перечитываются автоматически.

Из среды каждого kube-apiserver проверьте доступность discovery:

```bash
curl --fail --show-error --silent \
  --cacert stackland-root-ca.crt \
  'https://auth.<base-domain>/.well-known/openid-configuration'
```

Поле `issuer` должно совпадать с настроенным URL. Адрес из `jwks_uri` также должен быть доступен API server с корректной проверкой TLS.

## Подготовьте права пользователя {#authorization}

Права IAM и Kubernetes RBAC проверяются отдельно. Ресурсы `ClusterAccessBinding` и `AccessBinding` назначают роли IAM; доступ к Kubernetes API задается через `ClusterRoleBinding` и `RoleBinding`.

При установке в режиме `cluster` системным группам назначаются права в обеих системах:

| Группа IAM | Роль IAM | Kubernetes ClusterRole |
| --- | --- | --- |
| `stackland-cluster-admins` | `admin` | `stackland:admin` |
| `stackland-cluster-editors` | `editor` | `stackland:editor` |
| `stackland-cluster-viewers` | `viewer` | `stackland:viewer` |

Имена `ClusterAccessBinding` и `ClusterRoleBinding` совпадают с именем соответствующей группы. Например, для группы из [руководства OIDC](oidc-federation.md#group-mapping) проверьте:

```bash
kubectl wait clusteraccessbinding/stackland-cluster-viewers \
  --for=condition=Ready --timeout=5m
kubectl get clusteraccessbinding stackland-cluster-viewers -o yaml
kubectl get clusterrolebinding stackland-cluster-viewers -o yaml
kubectl get clusterrole stackland:viewer -o yaml
```

У `ClusterAccessBinding` ожидаются `spec.roleID: viewer` и `spec.subject` с `kind: Group`, `name: stackland-cluster-viewers`. У `ClusterRoleBinding` — `roleRef.name: stackland:viewer` и субъект `Group` с тем же именем. Убедитесь, что правила роли разрешают нужные операции. В режиме `namespaced` платформенные Kubernetes-роли и привязки не создаются.

Для собственной группы сначала [назначьте нужные роли IAM](assign-role.md#assign-to-group), затем создайте отдельное назначение Kubernetes RBAC. Это относится и к группам `scim-<connection>-<scimId>`, которые создает SCIM-адаптер. Само создание группы или назначение роли IAM не дает ей прав Kubernetes.

Например, для доступа группы `developers` к просмотру Kubernetes-ресурсов в выбранном namespace используйте платформенную роль `stackland:viewer`. Замените `<namespace>` своим значением:

```bash
kubectl -n <namespace> create rolebinding stackland-developers-view \
  --clusterrole=stackland:viewer \
  --group=developers \
  --dry-run=client -o yaml | kubectl apply -f -
```

Такая привязка действует только в выбранном namespace. Доступ к кластерным ресурсам, если он необходим, назначается отдельно. При изменении префикса групп в `AuthenticationConfiguration` используйте в RBAC полные имена групп с этим префиксом.

## Проверьте аутентификацию и права {#verify}

1. Войдите в консоль проверяемым пользователем, например `admin@stackland`.
1. В том же браузере откройте `https://console.<base-domain>/api/auth/me`. В ответе должны быть `authenticated: true` и `user.tokens.id_token`.
1. Скопируйте именно `id_token`. Не публикуйте ответ: он содержит токены активной сессии.
1. Введите ID-токен в Bash без отображения:

   ```bash
   read -r -s -p 'ID-token: ' STACKLAND_ID_TOKEN
   printf '\n'
   export STACKLAND_ID_TOKEN
   STACKLAND_TOKEN_STATUS=$(
     jq -n '{apiVersion: "authentication.k8s.io/v1", kind: "TokenReview",
       spec: {token: env.STACKLAND_ID_TOKEN}}' |
       kubectl create --raw /apis/authentication.k8s.io/v1/tokenreviews -f - |
       jq '.status'
   )
   unset STACKLAND_ID_TOKEN
   printf '%s\n' "$STACKLAND_TOKEN_STATUS"
   ```

Проверка выполняется через административное подключение `kubectl`, которому разрешено создавать `TokenReview`. Ожидается `authenticated: true`, имя пользователя и его группы. Для `admin@stackland` среди групп должна быть `stackland-cluster-admins`.

Затем проверьте разрешение на просмотр подов в целевом namespace. Замените `<namespace>` своим значением:

```bash
printf '%s\n' "$STACKLAND_TOKEN_STATUS" |
  jq '{apiVersion: "authorization.k8s.io/v1", kind: "SubjectAccessReview",
    spec: {user: .user.username, groups: .user.groups,
      resourceAttributes: {namespace: "<namespace>", group: "",
        resource: "pods", verb: "list"}}}' |
  kubectl create --raw /apis/authorization.k8s.io/v1/subjectaccessreviews -f - |
  jq '.status'
unset STACKLAND_TOKEN_STATUS
```

Ожидается `allowed: true` для пользователя с соответствующими правами. Если токен принят, но получено `allowed: false`, проверьте [назначения Kubernetes RBAC](#authorization) для имени или групп пользователя. Эта проверка подтверждает разрешение Kubernetes API на просмотр подов; универсального просмотра Kubernetes-ресурсов в консоли этой поставки нет. В консоли отдельно проверьте доступные каталоги и раздел **Lockbox**. Отсутствие доступных каталогов проверяйте по ролям IAM.

Назначайте только необходимые права. Администратор, которому требуется полный доступ к Kubernetes, должен иметь отдельное соответствующее назначение Kubernetes RBAC; наличие административной роли в {{ iam-short-name }} само по себе не подтверждает этот доступ.
