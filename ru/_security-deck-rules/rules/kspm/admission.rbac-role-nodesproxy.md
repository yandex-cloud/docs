### Ресурсам ClusterRoles запрещено содержать правила для nodes/proxy {#rbac-role-nodesproxy}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-nodesproxy ||
|#

#### Описание

Правило обнаруживает ресурсы `ClusterRoles` с правилами для `nodes/proxy` — подресурса для доступа к Kubelet API, в том числе через wildcard. Правило не определяет, позволяют ли указанные действия фактически получить такой доступ.

[Доступ к `nodes/proxy`](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#access-to-proxy-subresource-of-nodes) позволяет выполнять команды в любом поде на доступных узлах через Kubelet API, даже без прав на `pods/exec`. Эти действия обходят проверки admission и аудитные логи API-сервера. Злоумышленник может получить учётные и другие данные приложений, включая системные workloads, и использовать их для дальнейшей компрометации кластера. Даже `get` даёт возможность выполнять команды.

#### Инструкции и решения по выполнению

Удалите `nodes/proxy` из `rules[].resources`, если Kubelet API не нужен. Если `nodes/proxy` включён через `*` или `*/proxy` в ресурсах, замените шаблон списком необходимых ресурсов без `nodes/proxy`. Для отдельных задач используйте соответствующие ресурсы Kubernetes API, например `pods/log`. Замена `verbs` на `get` [не устраняет](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#access-to-proxy-subresource-of-nodes) риск выполнения команд.

Проверьте, какие права фактически предоставляет ресурс `ClusterRole`.

Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Если прямой доступ к Kubelet API необходим, [добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `ClusterRole`.
