---
alternate:
  - href: ru/stackland/kubernetes/install-cluster.md
    type: text/markdown
    title: Markdown version
---
# Установить {{ stackland-name }} в режиме cluster

Выберите этот вариант, если нужны Managed PostgreSQL, Managed ClickHouse, Managed Kafka, Managed OpenSearch, Object Storage или интеграция Kubernetes с IAM. Для установки только {{ iam-short-name }}, Lockbox и консоли в выбранных пространствах имен используйте [основную инструкцию namespaced](install.md).

Перед началом [подготовьте кластер](requirements.md) и [выберите способ лицензирования](licensing.md). Все команды выполняйте с административным kubeconfig целевого кластера.

## Подготовьте параметры {#values}

Создайте файл `stackland-values.yaml`:

```yaml
scope:
  namespaced:
    enabled: false
    namespaces: []
  cluster:
    enabled: true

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

В режиме cluster платформа обрабатывает ресурсы во всем кластере; список `scope.namespaced.namespaces` должен оставаться пустым. Для локального License Server без внешней базы компонент Managed PostgreSQL включается автоматически. Если используете внешнюю базу, добавьте [параметры подключения](licensing.md#external-database).

Заранее создайте `stackland-install`:

```bash
kubectl create namespace stackland-install --dry-run=client -o yaml | kubectl apply -f -
```

Остальные служебные пространства имен создает платформа. Пользовательские namespace создавайте перед размещением в них ресурсов.

{% include [installation](../_includes/kubernetes/installation.md) %}

После проверки базовой установки [включите необходимые дополнительные компоненты](components.md).
