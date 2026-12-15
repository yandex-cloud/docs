[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Устранение неполадок

# Устранение неполадок установки

Диагностику выполняйте с административным kubeconfig целевого кластера. Начните со статуса лицензии и компонентов:

```bash
helm -n stackland status stackland-lite
kubectl get platformconfigs.stackland.yandex.cloud main -o yaml
kubectl get componentinstallations.stackland.yandex.cloud
kubectl -n stackland logs deployment/component-manager --tail=200
```

## Компоненты не появились {#no-components}

Если `LicenseGatePassed` имеет значение `False`, сначала устраните причину [ошибки лицензирования](licensing.md#verify). Отсутствие `ComponentInstallation` до успешной проверки лицензии ожидаемо.

Если отсутствует сам `PlatformConfig` или его CRD, проверьте запуск component-manager:

```bash
kubectl -n stackland get deployment,pods
kubectl -n stackland describe deployment component-manager
kubectl -n stackland get events --sort-by='.lastTimestamp'
```

Проверьте доступность образа, корректность values и сообщения контейнера. В первые секунды установки отсутствие CRD допустимо; если ситуация сохраняется, изучите события и логи.

## Helm завершился по timeout {#helm-timeout}

После timeout Helm установка компонентов может продолжаться. Проверьте текущие состояния, найдите ошибку и устраните ее. После этого можно повторить [команду установки](install.md#install) с тем же чартом и полным набором параметров.

Для изменения общей конфигурации — например, реестра, CA или путей metadata-server — исправьте values и повторите команду. Для настройки уже созданного компонента изменяйте его ресурс конфигурации; начальные значения `components.*` из Helm не перезаписывают существующие ресурсы.

## Компонент не переходит в Ready {#component}

```bash
kubectl get componentinstallation <component-name> -o yaml
kubectl get events -A --sort-by='.lastTimestamp'
kubectl -n <namespace> get pods
kubectl -n <namespace> describe pod <pod-name>
kubectl -n <namespace> logs <pod-name> --all-containers --tail=200
```

Сначала прочитайте `status.message` компонента и события пода.

| Симптом | Что проверить |
| --- | --- |
| `ImagePullBackOff` | Адрес реестра, наличие нужного образа и тега, `registry.pullSecret`, сетевой доступ с узлов |
| `Pending` | Свободные requests CPU и памяти, taints узлов, PVC и StorageClass |
| `CrashLoopBackOff` | Логи текущего и предыдущего запуска: `kubectl logs ... --previous` |
| Certificate не готов | Выбранный ClusterIssuer, цепочку CA и ресурсы cert-manager |
| License Server не готов | `LicenseServerConfig/main`, доступ к PostgreSQL, наличие базы, учетные данные и сертификат |

Для проблем с хранилищем:

```bash
kubectl get pvc -A
kubectl -n <namespace> describe pvc <pvc-name>
kubectl get storageclass <storage-class> -o yaml
```

Для сертификатов:

```bash
kubectl get clusterissuer <cluster-issuer>
kubectl get certificate,certificaterequest -A
kubectl -n cert-manager logs deployment/cert-manager --tail=200
```

Подставьте фактический namespace cert-manager.

## IAM ожидает metadata-server {#metadata}

```bash
kubectl get componentinstallation iam
kubectl -n stackland-iam get daemonset stackland-metadata-server
kubectl -n stackland-iam get pods
kubectl -n stackland-iam describe pod <metadata-server-pod>
```

Количество готовых экземпляров DaemonSet должно совпасть с требуемым. При `ContainerCreating` с ошибкой `hostPath type check failed` проверьте пути на рабочих узлах. При `CrashLoopBackOff` и `failed to dial` проверьте доступность CRI socket работающего container runtime.

Уточните у администратора узлов путь к CRI socket и значение kubelet `--root-dir`. Для нестандартных путей добавьте в values:

```yaml
metadata:
  runtimeSocket: <cri-socket-path>
  token:
    hostpath:
      enabled: true
      podsDir: <kubelet-root-dir>/pods
    request:
      enabled: false
```

Примените полный values-файл повторным запуском [команды установки](install.md#install). Пути должны быть корректными на каждом рабочем узле. Доступ к CRI socket дает доступ к API container runtime; монтирование только для чтения не ограничивает его операции. Ограничьте доступ к namespace и учетным записям metadata-server.

Если DaemonSet готов, но не может прочитать токен приложения, проверьте, что у пода не задано `automountServiceAccountToken: false` и токен смонтирован в `/var/run/secrets/kubernetes.io/serviceaccount`.

Когда чтение токена через hostPath невозможно, можно использовать TokenRequest с учетными данными kubelet:

```yaml
metadata:
  token:
    hostpath:
      enabled: false
    request:
      enabled: true
      kubeconfigPath: /etc/kubernetes/kubelet.conf
      certDir: /var/lib/kubelet/pki
```

Замените пути фактическими: `kubeconfigPath` соответствует kubelet `--kubeconfig`, `certDir` содержит файлы `client-certificate` и `client-key` из этого kubeconfig. Администратор должен подтвердить использование `Node` authorizer и admission plugin `NodeRestriction`. Хотя бы один источник токенов должен быть включен.

## Консоль не открывается {#console}

```bash
kubectl -n stackland-console get ingress console -o wide
kubectl -n stackland-console describe ingress console
kubectl -n stackland-console get certificate
dig +short console.<base-domain>
```

Проверьте DNS, доступность ingress controller, соответствие `ingress.controller` и `ingress.className`, готовность сертификата и доверие к CA на клиенте. Не используйте отключение проверки TLS как исправление.

Если отсутствует Secret `stackland/admin-password`, проверьте готовность IAM и логи component-manager. Не создавайте Secret с произвольным паролем: это не создает учетную запись и не меняет ее пароль.

Ошибки доступа консоли к Kubernetes API после успешного входа проверяйте по [инструкции интеграции с IAM](kubernetes-access.md#verify). Для недоступной IdP используйте [процедуру восстановления доступа](local-users.md#recovery).

## Соберите диагностику {#diagnostics}

Если в поставку включена утилита `sl-lite-diag`, запустите бинарник для своей ОС и архитектуры. Пример для Linux x86_64:

```bash
./sl-lite-diag-linux-amd64 \
  --kubeconfig <admin-kubeconfig> \
  --addns <application-namespace> \
  --output ./stackland-diagnostics.tar.gz
```

По умолчанию собираются ресурсы уровня кластера, ресурсы и логи из `stackland` и `stackland-*`. Добавьте нужные пользовательские и инфраструктурные namespaces через `--addns`, например namespace ingress controller.

Проверьте журнал `cluster/diagnostics.log` внутри архива на ошибки чтения. Значения Secret скрываются, но ConfigMap, custom resources и логи сохраняются без такого скрытия. Перед передачей архива поддержке проверьте его содержимое по правилам вашей организации.