### Ресурсам Roles и ClusterRoles запрещено предоставлять права на добавление эфемерных контейнеров {#rbac-role-pod-ephemeralcontainers}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-pod-ephemeralcontainers ||
|#

#### Описание

Правило обнаруживает ресурсы `Roles` и `ClusterRoles` с правами на добавление эфемерных контейнеров (ephemeral containers) в существующие поды через `pods/ephemeralcontainers`, в том числе через шаблоны-маски (wildcards).

Эфемерный контейнер использует сеть подов и может [монтировать](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#EphemeralContainer) его существующие тома (volumes). Это позволяет получить доступ к данным приложения и изменить его состояние без пересборки образа контейнера или перезапуска пода.

#### Инструкции и решения по выполнению

Если добавление эфемерного контейнера не требуется, удалите `pods/ephemeralcontainers` из ресурсов, либо удалите `update` и `patch` из действий в соответствующих правилах.

Если ненужные права на добавление эфемерных контейнеров предоставлены через шаблон в ресурсах или действиях, замените эти шаблоны явными списками, которые не предоставляют такие права.

Ограничьте права необходимыми в соответствии с [принципом наименьших привилегий](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Если добавление эфемерных контейнеров необходимо, [добавьте исключение](https://yandex.cloud/ru/docs/security-deck/operations/kspm/manage-exceptions#create-exception) из проверки для соответствующего `Role` или `ClusterRole`.
