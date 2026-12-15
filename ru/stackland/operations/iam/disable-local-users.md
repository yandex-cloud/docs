---
alternate:
  - href: ru/stackland/operations/iam/disable-local-users.md
    type: text/markdown
    title: Markdown version
---
# Отключить встроенных пользователей

Пользователи {{ stackland-name }} могут входить с помощью встроенных учетных записей {{ iam-short-name }} либо через федерацию с внешним провайдером идентификации (IdP). После настройки федерации можно отключить вход встроенных пользователей, включая администратора установки `admin@stackland`.

Настройка действует на встроенных пользователей во всех пулах организации. Учетные записи сохраняются в приостановленном состоянии. Федеративные пользователи продолжают входить через IdP, сервисные аккаунты продолжают работать.

## Подготовьте независимый доступ {#before-you-begin}

Сохраните и проверьте административный kubeconfig, который не зависит от {{ iam-short-name }} и корпоративной IdP. Он нужен для восстановления при недоступности федерации:

```bash
kubectl --kubeconfig <admin-kubeconfig> auth can-i '*' '*' --all-namespaces
```

Ожидается `yes`. Все дальнейшие команды изменения `IAMConfig` выполняйте с этим подключением.


## Подготовьте федеративного администратора {#federated-admin}

1. Настройте [SAML-федерацию](connect-saml-federation.md) или [OIDC-федерацию](../../tutorials/connect-oidc-federation.md) вашей организации. При автосоздании аккаунтов выполните первый вход, чтобы учетная запись появилась в {{ iam-short-name }}. Если пользователями управляет SCIM, сначала дождитесь синхронизации аккаунта, затем проверьте вход.
1. Убедитесь, что у соответствующего `SAMLFederation` или `OIDCFederation` условие `Ready=True` относится к текущей конфигурации. Получите ID федерации из статуса:

   ```bash
   kubectl --kubeconfig <admin-kubeconfig> get samlfederation <federation-name> -o yaml
   kubectl --kubeconfig <admin-kubeconfig> get samlfederation <federation-name> \
     -o jsonpath='{.status.federation.id}{"\n"}'
   ```

   Для OIDC используйте `oidcfederation`.

1. Назначьте федеративному пользователю роль администратора {{ iam-short-name }} через `ClusterAccessBinding`. Создайте `federated-admin.yaml`:

   ```yaml
   apiVersion: iam.stackland.yandex.cloud/v1alpha1
   kind: ClusterAccessBinding
   metadata:
     name: federated-admin
   spec:
     roleID: admin
     subject:
       kind: User
       name: <federated-username>
       federationId: <federation-id>
   ```

   Укажите полное значение `preferred_username` либо `email` из профиля пользователя IAM и ID федерации из предыдущего шага. Для OIDC эти атрибуты должны быть заполнены через `spec.claimsMapping` федерации после входа пользователя. Примените назначение и проверьте его готовность:

   ```bash
   kubectl --kubeconfig <admin-kubeconfig> apply -f federated-admin.yaml
   kubectl --kubeconfig <admin-kubeconfig> wait clusteraccessbinding/federated-admin \
     --for=condition=Ready --timeout=5m
   kubectl --kubeconfig <admin-kubeconfig> get clusteraccessbinding federated-admin -o yaml
   ```

   Проверка оператора требует готового `ClusterAccessBinding` с ролью `admin` для текущего поколения ресурса. Для `subject.kind: User` обязательны `subject.name` и `subject.federationId` готовой федерации. Привязка только по `subject.id` или без `federationId`, в том числе созданная через консоль, эту проверку не проходит, даже если пользователь уже имеет права администратора IAM.

   Альтернатива — привязка с `subject.kind: Group`, у которой `subject.name` совпадает с `internalName` в статусе готовой федерации: `status.groupMapping.enabled: true`, у соответствующей записи `status.groupMapping.mapping` — `synced: true`. Оператор проверяет сопоставление группы, но не ее фактический состав.

   Группа, созданная SCIM без `groupMapping` федерации, сама по себе проверку не проходит. Для такой установки используйте показанную выше привязку конкретному федеративному администратору с `name` и `federationId`; не включайте сопоставление групп поверх управления членством через SCIM.

1. В отдельном сеансе браузера проверьте вход федеративного администратора и доступ к необходимым административным операциям. Для операций с Kubernetes API также проверьте Kubernetes RBAC.


## Отключите встроенные учетные записи {#disable}

Проверьте настройки {{ iam-short-name }}:

```bash
kubectl --kubeconfig <admin-kubeconfig> get iamconfig main -o yaml
```

Для `authentication.localUsers: Disabled` должны оставаться включенными `authUI.enabled`, `authIngress.enabled` и `kubeconfigGenerator.ingress.enabled`. Синхронизация `activeDirectorySync.enabled` должна быть выключена. Эти условия проверяет API при изменении `IAMConfig`; они не заменяют проверку работающей федерации.

Задайте режим:

```bash
kubectl --kubeconfig <admin-kubeconfig> patch iamconfig main --type=merge \
  -p '{"spec":{"settings":{"authentication":{"localUsers":"Disabled"}}}}'
```

Дождитесь применения:

```bash
kubectl --kubeconfig <admin-kubeconfig> wait iamconfig/main \
  --for=condition=LocalUsersDisabled=True --timeout=5m
kubectl --kubeconfig <admin-kubeconfig> get iamconfig main \
  -o jsonpath='{.status.conditions[?(@.type=="LocalUsersDisabled")]}{"\n"}'
```

Режим применен только при `status: "True"` и `reason: Applied`. Значение `Disabled` в `spec` само по себе этого не подтверждает.

| Причина в условии | Что проверить |
| --- | --- |
| `FederationNotReady` | Готовность федерации для текущей конфигурации |
| `NoFederatedAdmin` | Готовый `ClusterAccessBinding` с ролью `admin`: для пользователя — `name` и `federationId` готовой федерации; для группы — совпадение имени с `internalName` записи `synced: true` при включенном `status.groupMapping` готовой федерации. Привязка по `id` и SCIM-членство без такого сопоставления не подходят |
| `Applying` | Приостановка пользователей выполняется; дождитесь завершения |
| `SuspendFailed` | Поле `message`, события `IAMConfig` и логи iam-operator |
| `Applied` | Режим применен |

До прохождения проверок федерации и администратора учетные записи не приостанавливаются. После начала применения ошибки нужно устранить: часть пользователей уже может быть приостановлена.

После применения проверьте новый вход федеративного администратора и отказ нового входа встроенного пользователя. Проверяйте именно новую аутентификацию: эта настройка не является обещанием немедленного отзыва всех ранее выданных токенов.

Создание или повторная активация встроенного пользователя через IAM API могут завершиться успешно. В режиме `Disabled` такой пользователь будет автоматически приостановлен повторно, с задержкой; успешный ответ API не означает, что встроенный вход включен. Повторная приостановка отражается в событии `LocalUserReappeared`. Сброс пароля администратора в примененном режиме отклоняется с причиной `LocalUsersDisabled`.

После начала приостановки недоступность IdP не включает встроенных пользователей автоматически. Обновление кластера также не возвращает встроенный вход.

## Восстановите доступ при недоступности IdP {#recovery}

Используйте независимый административный kubeconfig для диагностики и исправления федерации. При необходимости временно включите встроенные учетные записи:

```bash
kubectl --kubeconfig <admin-kubeconfig> patch iamconfig main --type=merge \
  -p '{"spec":{"settings":{"authentication":{"localUsers":"Enabled"}}}}'
kubectl --kubeconfig <admin-kubeconfig> get iamconfig main \
  -o jsonpath='{.status.conditions[?(@.type=="LocalUsersDisabled")]}{"\n"}'
```

Дождитесь `status: "False"` и `reason: Reverted`. Автоматически активируется только `admin@stackland` в пуле `default`. Остальные встроенные пользователи сохраняют свое состояние и не активируются массово. Используйте действующий пароль администратора: начальный пароль из установочного Secret после смены пароля уже не подходит.

Если настройками управляет Helm или GitOps, сохраните выбранный режим и в источнике конфигурации.

После восстановления IdP снова проверьте федеративного администратора, задайте `Disabled` и дождитесь `Applied`.
