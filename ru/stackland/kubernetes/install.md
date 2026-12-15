---
alternate:
  - href: ru/stackland/kubernetes/install.md
    type: text/markdown
    title: Markdown version
---
# Установить {{ stackland-name }} в режиме namespaced

Это основной вариант установки {{ iam-short-name }}, Lockbox и консоли в выбранных пространствах имен. Для дополнительных компонентов или интеграции Kubernetes с IAM используйте [отдельную инструкцию режима cluster](install-cluster.md).

Перед началом [подготовьте кластер](requirements.md) и [выберите способ лицензирования](licensing.md). Все команды выполняйте с административным kubeconfig целевого кластера.

## Подготовьте параметры {#values}

Создайте файл `stackland-values.yaml`:

```yaml
scope:
  namespaced:
    enabled: true
    namespaces:
      - application
  cluster:
    enabled: false

baseDomain: <base-domain>

registry:
  url: <registry-prefix>
  pullSecret: '{"auths": {}}'

volume:
  storageClass: <storage-class>

ingress:
  controller: <nginx-or-contour>
  className: <ingress-class>
  additionalAnnotations: {}

certManager:
  issuer: <cluster-issuer>
  rootCertificate: ""
  additionalCertificates: []
```

Замените значения:

* `baseDomain` — базовый домен из [проверки DNS](requirements.md#network), без схемы и `*.`.
* `registry.url` — префикс образов из поставки.
* `volume.storageClass` — проверенный класс хранения.
* `ingress.controller` — `nginx` либо `contour`; `className` — имя соответствующего IngressClass.
* `certManager.issuer` — имя готового ClusterIssuer, например `stackland-ca`.

Публичный CA и Docker config будут переданы из файлов флагами `--set-file`. Если дополнительные CA необходимы для соединений компонентов, укажите их PEM-сертификаты в списке `certManager.additionalCertificates`.

Замените `application` своим пользовательским namespace. Для namespaced с лицензионным ключом добавьте настройки [внешней PostgreSQL](licensing.md#external-database). Альтернатива — внешний License Server. Без одного из этих вариантов установка в namespaced не завершится.

## Создайте пространства имен {#namespaces}

До запуска Helm создайте **каждое** пользовательское пространство имен из `scope.namespaced.namespaces`: чарт сразу создает в них RoleBinding, но не сами namespace. Создайте также `stackland-install`:

```bash
kubectl create namespace application --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace stackland-install --dry-run=client -o yaml | kubectl apply -f -
```

Если планируете [SCIM](configure-scim.md), добавьте `stackland-scim` в `scope.namespaced.namespaces`, сохранив остальные элементы, и **до установки платформы** выполните:

```bash
kubectl create namespace stackland-scim --dry-run=client -o yaml | kubectl apply -f -
```

Сам SCIM-адаптер устанавливается отдельно после готовности IAM. Служебные пространства имен компонентов создает платформа.

{% include [installation](../_includes/kubernetes/installation.md) %}
