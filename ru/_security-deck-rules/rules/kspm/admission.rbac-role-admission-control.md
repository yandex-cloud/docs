### Ресурсам RoleBindings и ClusterRoleBindings запрещено предоставлять права на изменение политик admission и вебхуков {#rbac-role-admission-control}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-admission-control ||
|#

#### Описание

Правило обнаруживает ресурсы `RoleBindings` и `ClusterRoleBindings` с правами на создание, изменение или удаление валидирующих (validating admission policies) и мутирующих (mutating admission policies) политик, привязок политик admission (admission policy bindings) и конфигураций вебхуков, в том числе через использование шаблонов-масок (wildcard).

[Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases) — это механизм, который проверяет и изменяет объекты, поступающие в API Kubernetes.

Если субъект имеет права на изменение или удаление существующих конфигураций, он может удалить конфигурации вебхуков или привязок политик, ослабить правила валидации или изменить механизм ограничения прав доступа (selectors) так, чтобы его запросы вообще перестали проверяться. В сочетании с правами на создание рабочих нагрузок это позволяет запускать привилегированные поды или поды с доступом к каталогам узла — то, что проверки допуска должны были бы отклонить.

При этом риск зависит от набора прав: одного права `create` недостаточно для изменения существующих проверок. Права на изменение (мутирование) объектов с помощью mutating webhooks и на мутирующие политики опаснее вдвойне, поскольку они позволяют не только отключить проверки, но и изменять сами поступающие объекты. Дополнительный риск — некорректная конфигурация может заблокировать легитимные запросы к API.

#### Инструкции и решения по выполнению

Отзовите у ресурсов `RoleBindings` и `ClusterRoleBindings` права на создание, изменение и удаление политик admission, привязок политик admission (admission policy bindings) и конфигураций вебхуков, если такой доступ не требуется.

Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Если управление этими ресурсами необходимо, [создайте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) для соответствующего `Role` или `ClusterRole`.
